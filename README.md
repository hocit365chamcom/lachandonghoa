# Lá chắn số Đông Hoà — Công an phường Đông Hoà

Bản xuất mã nguồn từ website Lá chắn số Đông Hoà, phiên bản 1. Trang web tĩnh, không cần máy chủ ứng dụng, cơ sở dữ liệu hay cài đặt thư viện.
- index.html: giao diện
- style.css: định dạng và hiển thị màn hình
- data.js: 24 tình huống, 4 chủ đề, hướng dẫn
- game.js: logic trò chơi, điểm, lá chắn, tiến độ
- .nojekyll: phục vụ triển khai GitHub Pages không cần Jekyll

Giải nén và mở ngay index.html trên trình duyệt. Khi đưa lên GitHub, các tệp phải nằm trực tiếp ở thư mục gốc của repository, không đặt trong một thư mục con hoặc tải nguyên ZIP.

## GitHub Pages
1. Tạo repository public tên lachandonghoa, nhánh main.
2. Upload các tệp trong ZIP; commit vào main.
3. Settings → Pages → Deploy from a branch → main → /(root) → Save.
4. Xác nhận quyền sở hữu lachandonghoa.site bằng TXT ở Settings tài khoản → Pages (dùng giá trị GitHub cấp).
5. Settings repository → Pages → Custom domain: lachandonghoa.site (không nhập https://), Save.
6. Tại nhà cung cấp DNS, tạo 4 bản ghi A tên @: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153. Có thể thêm CNAME www → TEN_TAI_KHOAN.github.io (thay bằng username thật, không thêm tên repository).
7. Chờ DNS Check successful, bật Enforce HTTPS khi có thể, kiểm tra https://lachandonghoa.site.
Không đưa wildcard DNS vào cấu hình; giữ các bản ghi thư điện tử và TXT khác không xung đột. Tên miền phải được mua/đăng ký và có quyền quản lý DNS; hosting GitHub Pages hỗ trợ repository công khai miễn phí.

Tài liệu: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

## Sử dụng
Bản này không thu thập thông tin cá nhân, không có bảng xếp hạng chung. Điểm được lưu trên từng trình duyệt, không tự chuyển sang tên miền mới. Đây là mô phỏng giáo dục, không phải hệ thống báo cáo tội phạm trực tiếp.
