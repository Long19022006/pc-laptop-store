# PCLAPSTORE

Website thương mại điện tử kinh doanh laptop, PC và phụ kiện công nghệ được xây dựng trên nền tảng **PrestaShop 8.0.5**.

## Thông tin dự án
- **Môn học:** Xây dựng hệ thống thương mại điện tử
- **Nền tảng:** PrestaShop 8.0.5 (PHP, MySQL/MariaDB, HTML, CSS, JavaScript)
- **Thành viên thực hiện:**
  - Nguyễn Thanh Bảo_c1240176
  - Lê Tuấn Kha_c1240150
  - Bùi Đăng Khoa_c1240151
  - Nguyễn Thành Long_c1240152

## Trải nghiệm trực tiếp (Demo Online)
- **Trang khách hàng (Front Office):** http://byethost7.com](http://pclapstore.byethost7.com/
- **Trang quản trị (Back Office):** http://byethost7.com](http://pclapstore.byethost7.com/adminn/
  - **Email:** longthanh032020@gmail.com
  - **Mật khẩu:** Nguyenthanhlong

## Thành phần lưu trữ
- **Mã nguồn website:** Toàn bộ thư mục mã nguồn PrestaShop được lưu trữ trong repository này (hoặc tải bản nén tại mục **Releases**).
- **Cơ sở dữ liệu:** File sao lưu database định dạng `.sql` đi kèm trong thư mục gốc.

## Chức năng chính
- **Khách hàng:** Xem danh sách sản phẩm theo danh mục, tìm kiếm sản phẩm, xem chi tiết cấu hình, quản lý giỏ hàng, đặt hàng, chọn phương thức thanh toán (Chuyển khoản ngân hàng, COD) và tra cứu đơn hàng.
- **Quản trị viên & Nhân viên:** Quản lý sản phẩm, danh mục, thương hiệu, xử lý đơn hàng, quản lý khách hàng, cấu hình thanh toán – vận chuyển và phân quyền nhân viên theo vai trò.

## Hướng dẫn cài đặt chạy thử trên Localhost (XAMPP)
1. Giải nén/sao chép toàn bộ mã nguồn vào thư mục `C:\xampp\htdocs\pclaptopstore\`.
2. Mở **phpMyAdmin**, tạo cơ sở dữ liệu mới (ví dụ: `pclaptopstore`) và **Import** file `.sql` đính kèm.
3. Cấu hình kết nối database trong file `app/config/parameters.php` (`database_name`, `database_user`, `database_password`).
4. Cập nhật lại tên miền chạy localhost bằng cách chạy câu lệnh SQL sau trong phpMyAdmin:
   ```sql
   UPDATE ps_shop_url SET domain = 'localhost', domain_ssl = 'localhost', physical_uri = '/pclaptopstore/';
   UPDATE ps_configuration SET value = 'localhost' WHERE name IN ('PS_SHOP_DOMAIN', 'PS_SHOP_DOMAIN_SSL');
   UPDATE ps_configuration SET value = '0' WHERE name IN ('PS_SSL_ENABLED', 'PS_SSL_ENABLED_EVERYWHERE');
   ```
