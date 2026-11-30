# Đô Thị Xanh Tương Lai — `miyupptx.pages.dev`

Dự án web tĩnh trình chiếu tương tác 12 slide, sẵn sàng triển khai lên **Cloudflare Pages** tại địa chỉ `https://miyupptx.pages.dev`.

## Cấu trúc thư mục

Thư mục dự án: `C:\Users\Shiina Miyu\OneDrive\Documents\miyupptx.pages.dev`

- `index.html`: Trang trình chiếu HTML5 đầy đủ (UTF-8, responsive, dùng CDN HTTPS cho Tailwind CSS, Google Fonts, Font Awesome 6.5.1).
- `wrangler.toml`: Cấu hình Cloudflare Pages (`name = "miyupptx"`, `pages_build_output_dir = "."`).
- `.gitignore`: Loại trừ file hệ thống và thư mục tạm (`.DS_Store`, `Thumbs.db`, `.wrangler/`, `node_modules/`).
- `README.md`: Hướng dẫn triển khai và cập nhật tự động.

---

## Cách 1: Tích hợp GitHub + Cloudflare Pages (Khuyên dùng — tự động deploy khi push)

Sau khi kết nối một lần, mọi chỉnh sửa chỉ cần `git push` lên GitHub là Cloudflare Pages sẽ tự động cập nhật `https://miyupptx.pages.dev`.

### Bước 1: Đẩy mã nguồn lên GitHub

Mở PowerShell tại thư mục `C:\Users\Shiina Miyu\OneDrive\Documents\miyupptx.pages.dev`:

- **Nếu dùng GitHub CLI (`gh`):**
  ```powershell
  gh auth login
  gh repo create miyupptx.pages.dev --public --source=. --remote=origin --push
  ```
  *(Thay `--public` bằng `--private` nếu muốn repository riêng tư.)*

- **Nếu tạo repository thủ công trên GitHub.com:**
  ```powershell
  git remote add origin https://github.com/<ten-tai-khoan>/miyupptx.pages.dev.git
  git push -u origin main
  ```

### Bước 2: Kết nối GitHub với Cloudflare Pages

1. Đăng nhập [Cloudflare Dashboard](https://dash.cloudflare.com/) -> chọn **Workers & Pages** -> **Create** -> chuyển sang tab **Pages** -> chọn **Import an existing Git repository**.
2. Kết nối tài khoản GitHub và chọn repository `miyupptx.pages.dev`.
3. Thiết lập thông số build:
   - **Project name**: `miyupptx` *(tạo tên miền `miyupptx.pages.dev`)*
   - **Production branch**: `main`
   - **Framework preset**: `None`
   - **Build command**: *(để trống)*
   - **Build output directory**: `/`
4. Nhấn **Save and Deploy**.

### Bước 3: Cập nhật nội dung sau này

```powershell
git add .
git commit -m "Cap nhat noi dung slide"
git push
```

---

## Cách 2: Deploy qua Wrangler CLI

Chạy trong thư mục `C:\Users\Shiina Miyu\OneDrive\Documents\miyupptx.pages.dev`:

```powershell
# 1. Đăng nhập tài khoản Cloudflare (mở trình duyệt xác thực)
npx wrangler login

# 2. Tạo project Cloudflare Pages (chỉ cần chạy lần đầu)
npx wrangler pages project create miyupptx --production-branch main

# 3. Deploy thư mục hiện tại lên Cloudflare Pages
npx wrangler pages deploy . --project-name=miyupptx
```

---

## Cách 3: Cloudflare Dashboard Direct Upload (Kéo thả thủ công)

1. Mở [Cloudflare Dashboard](https://dash.cloudflare.com/) -> **Workers & Pages** -> **Create** -> tab **Pages** -> **Drag and drop your files** (Direct Upload).
2. Nhập **Project name** là `miyupptx`.
3. Kéo thả hoặc chọn thư mục `C:\Users\Shiina Miyu\OneDrive\Documents\miyupptx.pages.dev` (hoặc file `index.html`).
4. Nhấn **Deploy site** để xuất bản lên `https://miyupptx.pages.dev`.

---

## Xem trước cục bộ (Local Preview)

```powershell
python -m http.server 8080
```

Sau đó mở trình duyệt tại `http://127.0.0.1:8080/`.
