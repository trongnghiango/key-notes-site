---
title: "Cẩm Nang OpenRC: Quản Lý Dịch Vụ Kiểu Unix Trên Alpine Linux"
subtitle: "Kiến trúc, dependency engine, viết init script production và runbook xử lý sự cố"
date: 2026-11-29T22:30:00+07:00
modified: 2026-11-29T22:30:00+07:00
draft: false
toc: true
description: "Đi sâu vào OpenRC trên Alpine Linux: runlevel, need/use/want/provide, supervise-daemon, healthcheck, so sánh với systemd và quy trình debug khi service không chịu khởi động."
categories:
  - linux
  - devops
  - alpine
tags:
  - openrc
  - alpine
  - init
  - service-manager
  - sysadmin
---

Làm quen với Alpine Linux từ nền tảng Ubuntu/Debian thường sinh ra một cú sốc nhỏ: không có `systemctl`, không có `journalctl`, không có file `.service`. Thay vào đó là một thư mục `/etc/init.d` đầy shell script và bốn lệnh `rc-*`.

Bài này giải thích OpenRC hoạt động thế nào, cách viết một service script đủ chuẩn để chạy production (tự respawn khi crash, có healthcheck, tách log), và cách mò ra nguyên nhân khi một service từ chối khởi động.

---

## 1. OpenRC Là Gì — Và Không Là Gì

Hiểu lầm phổ biến: **OpenRC không phải là một init system hoàn chỉnh giống systemd.**

* **systemd** là một bộ phần mềm nguyên khối: PID 1, service manager, udev, resolver, journald, networkd, timer...
* **OpenRC** thuần túy là **service manager**. Nó thường chạy *bên trên* một PID 1 khác:
  * **Alpine Linux:** PID 1 là `/sbin/init` của BusyBox.
  * **Gentoo / Artix:** có thể dùng `openrc-init` (PID 1 tối giản) hoặc `sysvinit`.

```text
┌──────────────┐
│ Linux Kernel │
└──────┬───────┘
       │
       ▼
┌──────────────────────────────────────────┐
│ PID 1: busybox init (Alpine)             │
│        sysvinit / openrc-init (khác)     │
└──────┬───────────────────────────────────┘
       │ gọi /sbin/openrc
       ▼
┌──────────────────────────────────────────┐
│ /sbin/openrc — Service & Dependency Mgr  │
│                                          │
│  runlevel sysinit → boot → default       │
└──────┬───────┬────────┬────────┬─────────┘
       ▼       ▼        ▼        ▼
   networking  sshd   docker   crond
```

Ba trụ cột triết lý:

1. **Tách biệt (modularity):** OpenRC không ôm logging hay networking. Muốn log tập trung thì tự cài `syslog-ng`/`rsyslog`; muốn cron thì dùng `crond` của BusyBox hoặc `cronie`.
2. **Shell POSIX thuần:** init script là `/bin/sh` script, không cần Bash, không có "hộp đen nhị phân".
3. **Nhẹ:** sau khi boot xong, bản thân OpenRC gần như không còn tiến trình thường trực (trừ `supervise-daemon` cho các service được bật giám sát).

---

## 2. Bản Đồ Thư Mục & Bộ Lệnh

### 2.1. Cấu trúc chuẩn

| Đường dẫn | Vai trò |
| :--- | :--- |
| `/etc/init.d/` | Executable script điều khiển dịch vụ: `start`, `stop`, `status`... |
| `/etc/conf.d/` | Biến cấu hình và flags cho từng service. **Chỉ chứa biến, không chứa logic.** |
| `/etc/runlevels/` | Các thư mục con (`sysinit`, `boot`, `default`...), mỗi thư mục chứa symlink tới service thuộc runlevel đó. |
| `/run/openrc/` | State runtime trên tmpfs: `started`, `stopped`, `failed`, `deptree`, lock file. |
| `/etc/rc.conf` | Cấu hình toàn cục: parallel startup, cgroups, logging, hành vi mạng. |

Xem nhanh bằng lệnh:

```bash
ls -l /etc/runlevels/default/     # service nào tự chạy khi boot
ls /run/openrc/started           # service đang ở trạng thái started
```

### 2.2. Bốn lệnh phải thuộc

| Lệnh | Việc nó làm | Tương đương systemd |
| :--- | :--- | :--- |
| `rc-service` | Chạy vòng đời service (`start`, `stop`, `restart`, `status`, `zap`) | `systemctl start/stop/...` |
| `rc-update` | Thêm/bớt service khỏi runlevel | `systemctl enable/disable` |
| `rc-status` | Bảng trạng thái toàn bộ service theo runlevel | `systemctl list-units` |
| `openrc` | Chuyển runlevel hiện tại (`openrc single`, `openrc default`) | `systemctl isolate` |

```bash
# Liệt kê toàn bộ service có script
rc-service -l

# Xem service nào thuộc runlevel nào
rc-update show -v

# Trạng thái tổng thể, kèm dấu hiệu service crashed
rc-status
```

---

## 3. Runlevels: Thứ Tự Khởi Động

OpenRC dùng **runlevel có tên** thay cho các con số 0–6 kiểu System V.

```text
   kernel boot
        │
        ▼
   ┌─────────┐   mount /proc, /sys, thiết bị, cgroups
   │ sysinit │
   └────┬────┘
        ▼
   ┌─────────┐   fstab, swap, console, loopback
   │  boot   │
   └────┬────┘
        ▼
   ┌─────────┐   sshd, networking, docker, crond...
   │ default │
   └────┬────┘
        │  reboot / shutdown
        ▼
   dừng ngược thứ tự → unmount → tắt nguồn
```

| Runlevel | Nội dung |
| :--- | :--- |
| `sysinit` | Hạ tầng tối thiểu: `/proc`, `/sys`, thiết bị (`mdev`/`udev`), cgroups |
| `boot` | Mount theo `/etc/fstab`, swap, console, loopback network |
| `default` | Chế độ vận hành chính: `networking`, `sshd`, `docker`, `crond`... |
| `shutdown` / `reboot` | Dừng ngược thứ tự, unmount an toàn, tắt nguồn |

### 3.1. Tạo runlevel riêng

```bash
# 1. Tạo thư mục runlevel mới
install -d /etc/runlevels/production

# 2. Thêm service vào runlevel đó
rc-update add nginx production

# 3. Chuyển sang runlevel mới ngay (không cần reboot)
openrc production
```

### 3.2. Stacked runlevel: thừa kế service

Runlevel `production` thường cần mọi thứ của `default` cộng thêm vài service. Đừng copy tay — stack nó:

```bash
# Đưa runlevel default vào production => production thừa kế default
rc-update -s add default production

# Kiểm tra kết quả
rc-update show -v | grep -E 'production|default'
```

Cú pháp là `rc-update -s add <runlevel-nguồn> <runlevel-đích>`. Cờ `-s` (`--stack`) bắt buộc đối số phải là một runlevel khác, không phải service.

### 3.3. Khởi động song song

Trong `/etc/rc.conf`:

```ini
rc_parallel="YES"
```

OpenRC sẽ tính DAG phụ thuộc và khởi động song song mọi service không phụ thuộc nhau. Boot nhanh hơn đáng kể, nhưng nếu một service tự viết có dependency sai (thiếu `need`), thứ tự khởi động sẽ lộ vấn đề ngay — đó thực ra là điểm tốt để phát hiện script cẩu thả.

---

## 4. Động Cơ Phân Giải Phụ Thuộc

Sức mạnh thật sự nằm ở hàm `depend()` trong mỗi init script.

```text
                ┌────────────┐
                │ localmount │
                └─────┬──────┘
                      │ need
┌───────────┐   need  ▼        use   ┌────────┐
│ networking├──────► postgresql ◄────┤ syslog │
└───────────┘         │     │        └────────┘
                      │     │ after
                      ▼     ▼
                 ┌──────────────┐
                 │   firewall   │
                 └──────────────┘
```

| Từ khóa | Ngữ nghĩa | Hệ quả khi service đích lỗi |
| :--- | :--- | :--- |
| `need <svc>` | Phụ thuộc cứng, luôn kéo service vào | Service hiện tại **không được start** |
| `use <svc>` | Phụ thuộc mềm, chỉ start nếu đã ở trong runlevel | Vẫn chạy bình thường |
| `want <svc>` | Muốn có, kéo vào bất kể runlevel | Vẫn chạy bình thường |
| `after <svc>` | Chỉ ràng buộc thứ tự | Không ảnh hưởng |
| `before <svc>` | Chạy trước service kia | Không ảnh hưởng |
| `provide <virtual>` | Cung cấp tên dịch vụ ảo | Cho phép `need` theo tên ảo |

Ba điểm thực dụng:

* **Dịch vụ ảo:** `networking`, `dhcpcd`, `iwd` đều có thể `provide net`. Khi đó `need net` nghĩa là "cần bất kỳ thứ gì cung cấp `net`", không cần biết tên thật.
* **Phủ định dependency:** `rc_need="!net net.eth0"` trong `/etc/conf.d/<svc>` bỏ dependency mặc định `net` và thay bằng interface cụ thể.
* **`keyword`:** `keyword="!-shutdown"` để service không bị stop khi tắt máy (dùng cho networking), `keyword="!-timeout"` để service được phép chạy quá 60 giây.

Kiểm tra nhanh dependency của một service mà không start nó:

```bash
rc-service -D <svc> status    # -D: bỏ qua dependency
rc-service <svc> describe     # in mô tả + các command script hỗ trợ
```

---

## 5. Viết Init Script Chuẩn Production

Nguyên tắc tách rời: **script ở `/etc/init.d/`, biến ở `/etc/conf.d/`**.

### 5.1. File cấu hình `/etc/conf.d/my-app`

```sh
# /etc/conf.d/my-app
MYAPP_USER="appuser"
MYAPP_GROUP="appuser"
MYAPP_PORT="8080"
MYAPP_LOG="/var/log/my-app/app.log"
MYAPP_OPTS="--bind 0.0.0.0:${MYAPP_PORT} --workers 4"
```

### 5.2. Script `/etc/init.d/my-app`

```sh
#!/sbin/openrc-run
# /etc/init.d/my-app

name="my-app"
description="HTTP API server"

# Dùng supervisor tích hợp để tự restart khi crash
supervisor="supervise-daemon"

# Chính sách respawn: chờ 5s, tối đa 10 lần trong 60s
respawn_delay="5"
respawn_max="10"
respawn_period="60"

command="/usr/local/bin/my-app"
command_args="${MYAPP_OPTS}"
command_user="${MYAPP_USER}:${MYAPP_GROUP}"

output_log="${MYAPP_LOG}"
error_log="/var/log/my-app/error.log"

# Healthcheck chỉ chạy khi có healthcheck_timer
healthcheck_timer="30"
healthcheck_delay="10"

depend() {
    need net localmount
    use logger dns
    after firewall
}

start_pre() {
    checkpath -d -m 0755 -o "${MYAPP_USER}:${MYAPP_GROUP}" /var/log/my-app
    checkpath -d -m 0755 -o "${MYAPP_USER}:${MYAPP_GROUP}" /run/my-app
}

healthcheck() {
    nc -z 127.0.0.1 "${MYAPP_PORT}"
}

unhealthy() {
    ewarn "healthcheck that bai, se respawn ${RC_SVCNAME}"
}
```

Giải thích những chỗ dễ sai:

* **`supervise-daemon` yêu cầu tiến trình không fork.** Nếu daemon của bạn mặc định chạy nền, thêm `command_args_foreground` với đúng flag của nó (ví dụ `command_args_foreground="--foreground"`). Đây là lỗi phổ biến nhất khiến service "started" nhưng chết ngay.
* **`respawn_delay`, `respawn_max`, `respawn_period` là ba biến riêng**, không nhét vào `supervise_daemon_args`. Mặc định: delay 0, max 10, period 12s. Đừng đặt `period` quá nhỏ so với `delay × max` — tài liệu chính thức cảnh báo sẽ respawn vô hạn.
* **`healthcheck()` không tự chạy.** Không có `healthcheck_timer` (hoặc `-a` khi gọi `supervise-daemon`) thì hàm này không bao giờ được gọi. Khi sai, `unhealthy()` chạy.
* **`checkpath`** tạo thư mục với đúng owner/mode — thay cho việc `mkdir` + `chown` thủ công trong script.
* **Log tách riêng:** `output_log`/`error_log` do `supervise-daemon` quản lý, không cần `>` trong script và cũng không phụ thuộc syslog.

### 5.3. Kích hoạt và kiểm chứng

```bash
chmod +x /etc/init.d/my-app
rc-update add my-app default
rc-service my-app start
rc-service my-app status
rc-status
```

Kết quả mong đợi:

```text
 * Starting my-app ...                                              [ ok ]
 * status: started
```

Thử "bắn" process để kiểm tra cơ chế respawn:

```bash
pkill -f /usr/local/bin/my-app
sleep 8
rc-service my-app status
pidof my-app
```

---

## 6. Cheatsheet OpenRC ↔ systemd

| Thao tác | systemd | OpenRC |
| :--- | :--- | :--- |
| Khởi động | `systemctl start svc` | `rc-service svc start` |
| Dừng | `systemctl stop svc` | `rc-service svc stop` |
| Khởi động lại | `systemctl restart svc` | `rc-service svc restart` |
| Trạng thái | `systemctl status svc` | `rc-service svc status` |
| Bật autostart | `systemctl enable svc` | `rc-update add svc default` |
| Tắt autostart | `systemctl disable svc` | `rc-update del svc default` |
| Liệt kê service bật | `systemctl list-unit-files` | `rc-update show` |
| Toàn cảnh đang chạy | `systemctl list-units --state=running` | `rc-status` |
| Nạp lại unit | `systemctl daemon-reload` | **Không cần** — OpenRC đọc script mỗi lần gọi |
| Xem log service | `journalctl -u svc -f` | `tail -f /var/log/...` hoặc syslog (`logread`) |
| Chạy debug | `systemctl status` + journal | `rc-service -d svc start` (xtrace) |
| Reset state lỗi | `systemctl reset-failed svc` | `rc-service svc zap` |

---

## 7. Ưu Điểm & Hạn Chế (Nói Thật)

**Ưu điểm**

1. Nhẹ và nhanh: khởi động gần như tức thì.
2. Minh bạch: service không start thì đọc trực tiếp `/etc/init.d/<svc>` là ra vấn đề, không cần học cú pháp unit file.
3. Di động: chạy tốt trên glibc/musl, x86/ARM/RISC-V, kể cả trong container.
4. Sửa lỗi nhanh: `rc-service -d` cho xtrace ngay tại chỗ.

**Hạn chế**

1. Không có socket activation kiểu systemd — process phải chạy thường trực hoặc tự quản lý.
2. Cgroups ít "tiện" hơn: từ OpenRC 0.51 mặc định dùng cgroups v2 (unified), nhưng giới hạn tài nguyên per-service phải cấu hình tay trong `/etc/conf.d/<svc>` với các biến `rc_cgroup_*`, không có `MemoryMax=` một dòng.
3. Hệ sinh thái tài liệu nghiêng về systemd: phần mềm không có sẵn init script thì bạn phải tự viết (như mục 5).
4. Thiếu công cụ chẩn đoán tổng hợp: không có `journalctl` để lọc log đa service; phải tự dựng syslog.

---

## 8. Runbook: Khi Service Không Chịu Chạy

Thứ tự kiểm tra thực dụng, từ rẻ tới đắt:

**1. Xem trạng thái thật**

```bash
rc-service my-app status
rc-status
```

`crashed` nghĩa là state cũ còn sót, không phải service đang chạy dở.

**2. Reset state rồi start lại**

```bash
rc-service my-app zap
rc-service my-app start
```

`zap` xóa state đã lưu (tương đương `reset-failed`), cần thiết sau khi process chết bất thường.

**3. Bật debug để thấy lệnh thật sự được chạy**

```bash
rc-service -d my-app start
```

`-d` bật `set -x` trong shell — bạn thấy chính xác biến nào rỗng, đường dẫn nào sai.

**4. Kiểm tra dependency**

```bash
rc-service my-app start     # thông báo thiếu service nào sẽ in ra ngay
rc-service networking status
```

Lỗi kiểu `WARNING: my-app is already starting` thường do state kẹt:

```bash
rc-service my-app zap
rc-update --update      # rebuild cache deptree nếu file trong /etc mới hơn đồng hồ hệ thống
```

**5. Đọc log**

```bash
tail -n 100 /var/log/my-app/error.log
logread | tail -n 50        # nếu dùng busybox syslogd
```

**6. Kiểm tra file script trước khi đổ lỗi cho OpenRC**

```bash
sh -n /etc/init.d/my-app    # syntax check
rc-service my-app describe  # in ra các command script cung cấp
```

Nếu `describe` không liệt kê được command bạn vừa viết, nghĩa là script lỗi cú pháp hoặc thiếu shebang `#!/sbin/openrc-run`.

---

> OpenRC không phải bản systemd "nghèo nàn" — nó là một lựa chọn khác với cùng mục tiêu nhưng triết lý ngược lại: ít tính năng hơn, đổi lấy sự minh bạch. Khi mọi thứ là shell script, việc debug chỉ còn là đọc code.
