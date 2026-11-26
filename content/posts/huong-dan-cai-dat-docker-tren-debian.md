---
title: "Hướng dẫn cài đặt Docker Engine trên Debian cho môi trường production"
date: 2026-11-26T08:50:00+07:00
modified: 2026-11-26T08:50:00+07:00
draft: false
toc: true
categories:
  - devops
  - linux
tags:
  - docker
  - debian
  - production
---

Bài hướng dẫn gốc được viết cho Ubuntu (`linux/ubuntu`, chuỗi phiên bản `jammy`), nên không thể copy nguyên sang Debian: repo phải đổi sang `linux/debian`, chuỗi phiên bản phải khớp codename (`bookworm`, `trixie`), và vài bước cài đặt gói cũng khác. Phần triết lý thì giữ nguyên: **không cài bản `latest`, ghim phiên bản đã test, khóa gói để `apt upgrade` không tự nhảy bản, và chặn log container làm đầy ổ**.

Docker hiện chỉ hỗ trợ Debian 13 (trixie) và Debian 12 (bookworm). Debian 11 bullseye đã hết chu kỳ hỗ trợ, repo chính thức của Docker không còn phát hành gói mới cho codename này.

---

## PHẦN 1: QUY TRÌNH CÀI ĐẶT TỪNG BƯỚC

### Bước 0: Kiểm tra hệ thống trước khi cài

```bash
. /etc/os-release && echo "$PRETTY_NAME ($VERSION_CODENAME)"
dpkg --print-architecture
docker version 2>/dev/null || echo "Docker chưa được cài"
```

*   **Tại sao kiểm tra codename?** Mọi chuỗi phiên bản của Docker đều gắn với codename (`~debian.12~bookworm`). Sai codename là `apt-get` báo `Version '...' for 'docker-ce' was not found` ngay ở Bước 3.
*   **Kiến trúc hỗ trợ:** `amd64`, `arm64`, `armhf`, `ppc64le`. Cài sai kiến trúc thì tải được gói nhưng container không chạy.

### Bước 1: Dọn dẹp môi trường (Clean Slate)

```bash
sudo apt-get remove -y docker.io docker-compose docker-doc docker-buildx podman-docker containerd runc
sudo apt-get autoremove -y
```

*   **Tại sao phải gỡ?** `docker.io` và `docker-compose` trong repo Debian là bản do distro backport, không phải bản chính chủ, và xung đột trực tiếp với gói `docker-ce`. Riêng `containerd.io` của Docker đã đóng gói sẵn cả `containerd` lẫn `runc`, nên bản `containerd`/`runc` cài rời phải gỡ trước.
*   **Lưu ý:** lệnh này **không** xóa dữ liệu trong `/var/lib/docker` (image, container, volume). Muốn xóa sạch thì phải chủ động làm, và mất dữ liệu thật.

### Bước 2: Thiết lập Repository chính chủ của Docker

```bash
# Gói nền tảng để apt làm việc qua HTTPS
sudo apt-get update
sudo apt-get install -y ca-certificates curl

# Tạo thư mục chứa key và tải GPG key của Docker
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Thêm repository theo định dạng deb822 (.sources)
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

# Cập nhật lại index của apt
sudo apt-get update
```

*   **Khác biệt so với bản Ubuntu:** đường dẫn key là `linux/debian/gpg`, tên file key nên là `docker.asc` (key ASCII armored) — nhiều bài cũ vẫn dùng `docker.gpg` sinh ra từ `gpg --dearmor`, cả hai đều chạy nhưng `docker.asc` không cần thêm bước giải mã.
*   **Định dạng `.sources` (deb822):** Debian 12 dùng `apt` 2.6, hỗ trợ đầy đủ; đây là định dạng Docker khuyến nghị thay cho dòng `deb [...] ... stable` một hàng.
*   **Tại sao không xài `docker.io` của Debian dù không muốn update liên tục?**
    *   *Bảo mật:* repo chính chủ có GPG key, đảm bảo chuỗi cung ứng; gói tải về đúng là gói Docker ký.
    *   *Lịch sử phiên bản:* repo Debian chỉ giữ 1–2 phiên bản, repo Docker giữ **toàn bộ lịch sử các bản stable** — điều kiện bắt buộc để ghim phiên bản ở Bước 3 và để hạ cấp khi cần.
*   **Debian testing / derivative (Kali...):** `VERSION_CODENAME` có thể không phải `bookworm`/`trixie`; khi đó thay bằng codename Debian tương ứng, nếu không `apt-get update` sẽ báo `does not have a Release file`.

### Bước 3: Ghim phiên bản (Version Pinning) và Cài đặt

```bash
# 1. Liệt kê các phiên bản có sẵn (thời điểm viết: mới nhất là 29.9.3)
apt-cache madison docker-ce

# 2. Cài đặt CHÍNH XÁC phiên bản đã chọn
sudo apt-get install -y \
    docker-ce=5:29.9.3-1~debian.13~trixie \
    docker-ce-cli=5:29.9.3-1~debian.13~trixie \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin
```

*   **Tại sao phải dùng `apt-cache madison` và cài kèm `=<version>`?** Gõ `apt-get install docker-ce` trần sẽ kéo bản mới nhất. Chỉ định rõ chuỗi phiên bản là ép hệ thống cài đúng bản đã test trên Staging, tránh cảnh "vừa cài xong server đã chạy bản chưa ai kiểm chứng".
*   **Chuỗi phiên bản phải khớp codename.** Trên Debian 12 dùng `5:29.9.3-1~debian.12~bookworm`; trộn chuỗi trixie vào bookworm sẽ lỗi ngay.
*   **Nên ghim cả `containerd.io`:** đây là thành phần có lịch sử CVE riêng (runc/containerd). Xem phiên bản bằng `apt-cache madison containerd.io` rồi thêm `containerd.io=<version>` vào lệnh trên nếu muốn khóa cứng cả runtime.

### Bước 4: Khóa gói (Package Holding) — Chốt chặn ổn định

```bash
sudo apt-mark hold docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
apt-mark showhold
```

*   **Tại sao bắt buộc?** Biến server thành "Debian stable" thay vì "Arch rolling". Khi bạn hoặc cronjob nào đó chạy `apt-get upgrade`, `apt-get dist-upgrade`, hệ thống sẽ **bỏ qua** toàn bộ nhóm gói Docker. Docker chỉ đổi phiên bản khi bạn chủ động mở khóa ở Phần 3.
*   **Kiểm tra:** `apt-mark showhold` phải liệt kê đủ 5 gói.

### Bước 5: Cấu hình daemon chống sập nguồn do tràn ổ cứng

```bash
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json >/dev/null <<'EOF'
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
EOF

sudo systemctl enable --now docker
sudo systemctl restart docker
systemctl status docker --no-pager
docker run --rm hello-world
```

*   **Tại sao phải cấu hình `daemon.json`?** Mặc định Docker ghi log container ra `/var/lib/docker/containers/*/*-json.log` và **không tự xóa**. Một container web/DB có thể sinh hàng chục GB log mỗi ngày → ổ đầy 100% → server sập, database corrupt, không SSH được để sửa.
*   **Cấu hình trên** ép Docker xoay vòng log, tối đa 3 file × 10MB cho mỗi container.
*   **Lưu ý:** `daemon.json` sai cú pháp thì `docker` **không khởi động**. Kiểm tra bằng `journalctl -u docker -n 30` nếu `systemctl status` báo failed.

### Bước 6: Phân quyền cho user (nguyên tắc đặc quyền tối thiểu)

```bash
sudo usermod -aG docker "$USER"
newgrp docker          # hoặc logout rồi login lại
docker run --rm hello-world
```

*   **Tại sao?** Bỏ được `sudo` trước mọi lệnh Docker, giảm nguy cơ gõ nhầm lệnh bằng quyền root.
*   **Cảnh báo:** group `docker` thực chất **tương đương root** (leo thang đặc quyền qua mount `/` vào container). Chỉ thêm user quản trị tin cậy; máy nhiều người dùng nên cân nhắc rootless mode thay vì thêm vào group này.

---

## PHẦN 2: `apt-get` HAY `apt`?

Trên Debian, kết luận giống hệt bản Ubuntu: **`apt-get` cho script và tài liệu SOP, `apt` cho người ngồi gõ tay.**

1.  **Output ổn định:** `apt` sinh ra cho người dùng tương tác — có progress bar, màu, định dạng có thể đổi giữa các bản. `apt-get` sinh ra cho máy — output chuẩn hóa, cam kết không đổi theo phiên bản. Dùng `apt` trong Ansible/CI/CD có thể làm script vỡ khi Debian đổi định dạng.
2.  **Non-interactive:** trong Dockerfile, CI pipeline, SSH script không có TTY, `apt` đôi khi treo vì progress bar/prompt; `apt-get` chạy êm (dù cả hai đều nhận `-y`).
3.  **Tương thích ngược:** `apt-get` có từ thời đầu Debian, mọi bản Debian/Ubuntu đều có. `apt` chỉ là frontend gộp `apt-get`, `apt-cache`, `apt-config` từ Ubuntu 16.04.

Tóm lại: gõ tay trước màn hình thì `apt` cho dễ nhìn; viết script, viết SOP, cấu hình production thì `apt-get`.

---

## PHẦN 3: NÂNG CẤP CÓ KIỂM SOÁT

Có bản vá bảo mật nghiêm trọng (Critical CVE) và bạn **chủ động** muốn lên bản mới — không chạy `apt-get upgrade`, cũng không `apt-get install --only-upgrade`. Làm đúng thứ tự:

```bash
# 1. Mở khóa các gói Docker
sudo apt-mark unhold docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 2. Xem phiên bản mới có sẵn
apt-cache madison docker-ce

# 3. Cài đúng phiên bản mới CỤ THỂ (ví dụ lên 29.9.3)
sudo apt-get install -y \
    docker-ce=5:29.9.3-1~debian.13~trixie \
    docker-ce-cli=5:29.9.3-1~debian.13~trixie

# 4. Khóa lại NGAY LẬP TỨC
sudo apt-mark hold docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 5. Xác minh sau nâng cấp
docker version
docker ps --format '{{.Names}}\t{{.Image}}\t{{.Status}}'
```

*   **Trước khi nâng:** đọc release notes của Docker Engine (v29) và backup `/var/lib/docker` nếu có dữ liệu quan trọng (volume, image build tại chỗ).
*   **Nếu container chết sau nâng cấp:** hạ cấp bằng cách lặp lại đúng 4 bước trên với chuỗi phiên bản cũ — không dùng `apt-get install` không kèm version, và không để gói ở trạng thái unhold quá lâu.

---

## PHẦN 4: VÀI ĐIỂM RIÊNG CỦA DEBIAN CẦN BIẾT

*   **Firewall:** Docker chỉ tương thích `iptables-nft` và `iptables-legacy`. Rule tạo bằng `nft` sẽ không được Docker tôn trọng. Quan trọng hơn: port publish qua Docker **đi vòng qua** rule `ufw`/`firewalld`, nên đừng tin `ufw status` là đủ. Muốn chặn thì thêm rule vào chain `DOCKER-USER`.
*   **Không dùng script tiện lợi `get.docker.com | sh`** trên production: script tự chọn phiên bản mới nhất, bỏ qua bước ghim và khóa gói — đúng thứ bài này muốn tránh. Script đó chỉ dành cho máy dev.
*   **Máy ảo LXC/Proxmox:** cần bật tính năng nesting cho container OS, nếu không `docker` cài xong nhưng không chạy được container.
*   **Kiểm tra sau cài đặt:**

    ```bash
    docker version
    docker compose version
    docker info | grep -E 'Server Version|Storage Driver|Logging Driver'
    ```

Toàn bộ lệnh trong bài chạy được trên Debian 12 (bookworm) và Debian 13 (trixie); chỉ cần đổi codename trong chuỗi phiên bản cho khớp máy thật.
