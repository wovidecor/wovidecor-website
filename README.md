# Website Wovi Decor

Trang giới thiệu Wovi Decor – thiết kế và thi công nội thất tại Quy Nhơn. Đây là trang tĩnh (HTML + ảnh), chạy trên GitHub Pages.

## Cấu trúc
- `index.html`: toàn bộ trang.
- `brand/`: logo, slogan, ảnh chân dung.
- `img/`: ảnh đại diện từng công trình; `img/g/` ảnh chi tiết, `img/g/t/` ảnh nhỏ.

## Trỏ tên miền riêng khi đã mua (ví dụ wovidecor.vn)

1. Trên GitHub, mở kho này > **Settings** > **Pages**. Ở ô **Custom domain**, gõ `wovidecor.vn` rồi bấm **Save**. GitHub sẽ tự tạo file `CNAME` trong kho.
2. Vào trang quản lý tên miền (nơi mua, ví dụ Sapo / nhà đăng ký .vn), mục **Quản lý DNS**, thêm các bản ghi:

| Loại | Tên (Host) | Giá trị |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | wovidecor.github.io |

   Xoá các bản ghi A hoặc CNAME cũ trùng tên `@` và `www` nếu có.
3. Chờ DNS cập nhật (thường vài phút đến 24 giờ). Quay lại **Settings > Pages**, khi GitHub báo kiểm tra tên miền thành công thì tích **Enforce HTTPS**.
4. Kiểm tra trong `index.html`: thẻ `<link rel="canonical">` đang để `https://wovidecor.vn/`. Nếu mua tên miền khác, sửa lại cho đúng.

Nên xác minh tên miền với GitHub (Settings của tài khoản > **Pages** > **Add a domain**) để không ai khác dùng được tên miền này trên GitHub.
