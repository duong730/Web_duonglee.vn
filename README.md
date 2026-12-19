# duonglee.vn

Trang cá nhân của Duong Le: giới thiệu các app, game và chính sách quyền riêng tư của từng app.
Thay cho trang cũ duonglehoai.wordpress.com, giữ nguyên đường dẫn các trang chính sách cũ.

- `scripts/build.py` dựng toàn bộ trang vào `site/` (Python 3, Pillow, beautifulsoup4).
- `src/` giao diện (`styles.css`, `site.js`), phông chữ tự lưu, trang tiếng Việt viết tay (`src/pages/`).
- `import/` nội dung và ảnh lấy từ WordPress cũ và App Store (chạy một lần, không sửa tay).
- `media/` ảnh mới (Đỉnh Bò).
- Trang chạy trên Cloudflare Pages (project `web-duonglee-vn`): mỗi lần đẩy code lên `main`, Cloudflare tự dựng và đăng. Không dùng GitHub Pages nữa.
- `src/static/_headers` header bảo mật (CSP, HSTS…) cho Cloudflare Pages. Thêm tài nguyên từ trang khác thì phải sửa CSP ở đây.

Cloudflare Pages: build command `python3 scripts/build.py`, output `site`, biến môi trường `SITE_EMAIL` và `PYTHON_VERSION=3.12`. Cloudflare tự cài `requirements.txt`.

Email hỗ trợ đọc từ biến môi trường `SITE_EMAIL` (Cloudflare › Workers & Pages › web-duonglee-vn › Settings › Variables).

Xem thử trên máy: `SITE_EMAIL=... python3 scripts/build.py && python3 -m http.server -d site`
