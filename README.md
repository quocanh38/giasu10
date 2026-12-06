# Trung tâm gia sư Điểm Mười (`giasu10`)

Website tĩnh giới thiệu **Trung tâm gia sư Điểm Mười — Cô Thư** (Hóa học, Khoa học tự nhiên lớp 6–12 & Luyện thi Đại học tại An Phú Đông, TP.HCM và Online), triển khai trên Netlify.

- **Website**: https://giasu10.netlify.app/
- **Triển khai**: Static HTML/CSS thuần (zero JS, tải nhanh, tương thích Netlify Forms).

## Cấu trúc thư mục

- `index.html` — Trang chủ (đã tích hợp Open Graph, Twitter Card, Schema `LocalBusiness` + `FAQPage`, mobile menu thuần CSS).
- `thank-you.html` — Trang xác nhận sau khi gửi form Netlify (`noindex, nofollow`).
- `robots.txt` & `sitemap.xml` — Cấu hình crawl và lập chỉ mục cho Google.
- `netlify.toml` — Cấu hình publish, security headers và cache tĩnh.
- `favicon.svg` — Biểu tượng thương hiệu `10`.
- `images/` — Hình ảnh giao diện.

## Kết nối Netlify Continuous Deployment

1. Vào Netlify Dashboard → chọn site `giasu10` → **Site configuration → Build & deploy → Link repository**.
2. Chọn GitHub repo `quocanh38/giasu10`, nhánh `main`, publish directory `.` (tự nhận từ `netlify.toml`).
3. Xác minh domain trên **Google Search Console** và gửi sitemap `https://giasu10.netlify.app/sitemap.xml`.
