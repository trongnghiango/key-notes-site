# README

## 1. Tạo bài viết mới

Sử dụng lệnh Hugo để tạo bài viết mới:

```bash
hugo new posts/ten-bai-viet.md
```

Hoặc nếu bạn muốn tạo trong thư mục con:

```bash
hugo new posts/thu-muc/ten-bai-viet.md
```

## 2. Cấu trúc front matter mặc định

Khi tạo bài viết, Hugo sẽ tự động tạo front matter như sau:

```yaml
---
title: "Tên Bài Viết"
date: 2024-01-01T10:00:00+07:00
draft: true
---
```

## 3. Front matter đầy đủ (tuỳ chọn)

Bạn có thể thêm các trường khác vào front matter:

```yaml
---
title: "Tiêu đề bài viết"
date: 2024-01-01T10:00:00+07:00
lastmod: 2024-01-02T15:30:00+07:00
draft: false
author: "Tên tác giả"
description: "Mô tả ngắn về bài viết"
categories:
  - "Web Development"
  - "Hugo"
tags:
  - "hugo"
  - "blog"
  - "static-site"
keywords: ["hugo", "blog", "static site generator"]
slug: "ten-bai-viet-friendly"
image: "/images/featured-image.jpg"
---
```

## 4. Viết nội dung

Sau front matter, bạn viết nội dung bằng Markdown:

```markdown
# Đây là tiêu đề H1

## Đây là tiêu đề H2

Đoạn văn bản thông thường với **in đậm** và *in nghiêng*.

### Danh sách không thứ tự
- Mục 1
- Mục 2
- Mục 3

### Danh sách có thứ tự
1. Bước 1
2. Bước 2
3. Bước 3

### Code block
```python
def hello_world():
    print("Hello, World!")
```

### Link
[Google](https://google.com)

### Hình ảnh
![Mô tả ảnh](/images/example.jpg)
```

## 5. Xuất bản bài viết

Khi đã hoàn thành, đổi trạng thái `draft` thành `false`:

```yaml
draft: false
```

Hoặc xoá dòng draft nếu không cần thiết.

## 6. Xem trước bài viết

Chạy server development để xem trước:

```bash
hugo server -D
```

Tham số `-D` để hiển thị cả bài viết draft.

## 7. Build site

Khi đã sẵn sàng, build site:

```bash
hugo
```

## Ví dụ hoàn chỉnh

```markdown
---
title: "Hướng dẫn sử dụng Hugo"
date: 2024-01-01T10:00:00+07:00
draft: false
author: "Your Name"
categories: ["Tutorial"]
tags: ["hugo", "blog"]
description: "Bài viết hướng dẫn sử dụng Hugo để tạo blog cá nhân"
---

# Chào mừng đến với Hugo!

Hugo là một static site generator mạnh mẽ và nhanh chóng.

## Ưu điểm của Hugo

- Tốc độ build cực nhanh
- Cú pháp đơn giản
- Hỗ trợ Markdown
- Cộng đồng lớn

## Cài đặt Hugo

```bash
# Trên macOS
brew install hugo

# Trên Windows
choco install hugo
```

Bắt đầu với Hugo ngay hôm nay!
```

## 8. Deploy lên Cloudflare Pages (wrangler)

Site deploy thủ công bằng `wrangler pages deploy`, cần hai biến môi trường:

- `CLOUDFLARE_ACCOUNT_ID` — ID của account chứa project `notes-ciquan`.
- `CLOUDFLARE_API_TOKEN` — token xác thực, quyền tối thiểu `Account → Cloudflare Pages: Edit`.

### 8.1. Tạo API token

1. Mở https://dash.cloudflare.com/profile/api-tokens → **Create Token**.
2. Chọn template **Edit Cloudflare Workers** (đã gồm quyền Pages:Edit), hoặc custom token:
   - Permissions: `Account` → `Cloudflare Pages` → `Edit`.
   - Account Resources: chỉ chọn account chứa project `notes-ciquan`.
3. **Continue → Create Token**, copy giá trị ngay — token chỉ hiển thị một lần.
4. Account ID: mở dashboard Workers & Pages, xem cột thông tin bên phải; hoặc `npx wrangler whoami` sau khi đã login.

### 8.2. Lưu token vào `vars.env`

```bash
cp vars.env.example vars.env
chmod 600 vars.env
```

Điền giá trị thật vào `vars.env`:

```dotenv
CLOUDFLARE_ACCOUNT_ID=<account-id>
CLOUDFLARE_API_TOKEN=<token>
```

`vars.env` đã bị chặn bởi `.gitignore`; chỉ `vars.env.example` (không chứa giá trị thật) được commit.

### 8.3. Deploy

```bash
pnpm deploy:env
```

Script này source `vars.env` vào môi trường (`set -a; source ./vars.env; set +a`) rồi chạy `pnpm deploy`, tức `hugo --gc --minify && wrangler pages deploy public --project-name=notes-ciquan`.

Làm thủ công tương đương:

```bash
set -a; . ./vars.env; set +a
npx wrangler whoami      # phải thấy đúng account
pnpm deploy
```

### 8.4. Lưu ý bảo mật

- Không dán token vào chat, commit, log CI hay `wrangler.jsonc`.
- Token chỉ cấp quyền Pages:Edit, không cấp quyền quản lý Zone/DNS cho toàn account.
- Token lộ → revoke ngay trên dashboard, tạo token mới, cập nhật `vars.env`.
- Máy dùng chung: chạy `npx wrangler logout` sau khi deploy xong.
- Lỗi `Not logged in. Your auth token has expired` nghĩa là `vars.env` chưa được source hoặc token đã bị revoke.


