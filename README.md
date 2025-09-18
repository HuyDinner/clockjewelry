# Clock Jewelry (Website bán trang sức)

Một ứng dụng web đơn giản sử dụng PHP và MySQL để bán trang sức.

## 🎯 Tính năng
- Client: 
  + Xem sản phẩm, sản phẩm chi tiết, danh mục, giới thiệu, bài viết, hỏi đáp
  + Chức năng mua hàng, thanh toán, giỏ hàng
  + Chức năng tìm kiếm sản phẩm
  + Chức năng đăng ký / đăng nhập (Ghi nhớ tài khoản)
  + Giao diện responsive với Bootstrap
  
- Admin:
  + CRUD sản phẩm / danh mục 
  + Quản lý khách hàng, bình luận, đơn hàng
  + Giao diện responsive với Bootstrap

## ⚙️ Công nghệ sử dụng
- PHP thuần
- MySQL
- Bootstrap v4.0.0
- XAMPP (local server)

## 🚀 Cách cài đặt (chạy local)
1. Clone repo này về máy
2. Mở XAMPP và bật Apache + MySQL
3. Copy folder vào `htdocs`
4. Import file `db/clockjewelry_db.sql` vào phpMyAdmin

## Cách chạy phía Client
5. Truy cập `http://localhost/clockjewelry` để chạy
6. Trực tiếp dẫn đến `http://localhost/clockjewelry/site/trang-chinh/`

## Cách chạy phía Admin
7. Ở Client, đăng nhập vào tài khoản admin

  Tài khoản test chức năng admin
      Tên đăng nhập: admin
      Mật khẩu: 123456

8. Sau khi đăng nhập, sẽ vẫn ở client, chuyển đường dẫn thành `http://localhost/clockjewelry/admin/`
   sẽ trực tiếp vào trang admin


## 📸 Screenshot
![Giao diện client + Giao diện admin](client_and_admin_ui.png)

## 📁 Cấu trúc thư mục
