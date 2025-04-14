---
title : "Đăng nhập Admin User"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 2.3 </b> "
---

#### Đăng nhập vào AWS Management Console với IAM User

ℹ️ **Tổng quan**
Trong phần này, bạn sẽ học cách đăng nhập vào AWS Management Console bằng IAM User có quyền Administrator đã tạo trước đó. Việc sử dụng IAM User riêng biệt thay vì tài khoản Root là một phương pháp thực hành bảo mật tốt nhất trong AWS.

🔒 **Security Note**
- Không nên sử dụng tài khoản Root cho các hoạt động hàng ngày
- Luôn đăng nhập với IAM User có quyền hạn phù hợp
- Kích hoạt MFA cho tài khoản IAM User ngay sau khi đăng nhập lần đầu
- Thường xuyên thay đổi mật khẩu theo chính sách bảo mật

#### Các bước thực hiện

1. Truy cập URL đăng nhập IAM User
   - Mở URL đăng nhập đã lưu từ bước tạo user
   - Hoặc truy cập IAM Dashboard để lấy URL đăng nhập

![AWS IAM](/images/3/0001.png?featherlight=false&width=90pc)

2. Mở cửa sổ trình duyệt ẩn danh (Incognito/Private)

![AWS IAM](/images/3/0002.png?featherlight=false&width=90pc)

💡 **Pro Tip**
Sử dụng cửa sổ ẩn danh giúp:
- Tránh xung đột phiên đăng nhập giữa các tài khoản AWS
- Dễ dàng quản lý nhiều phiên đăng nhập cùng lúc
- Đảm bảo đăng xuất hoàn toàn khi đóng cửa sổ

3. Đăng nhập lần đầu:
   - Nhập Account ID hoặc alias (nếu có)
   - Nhập IAM Username
   - Nhập mật khẩu tạm thời từ file .csv
   - Làm theo hướng dẫn để đổi mật khẩu

![AWS IAM](/images/02/0002.png?featherlight=false&width=90pc)

⚠️ **Lưu ý**
Mật khẩu mới phải đáp ứng các yêu cầu sau:
- Tối thiểu 8 ký tự
- Ít nhất một chữ hoa
- Ít nhất một chữ thường
- Ít nhất một số
- Ít nhất một ký tự đặc biệt

4. Xác nhận đăng nhập thành công

![AWS IAM](/images/3/0003.png?featherlight=false&width=90pc)

5. Kiểm tra quyền Administrator

![AWS IAM](/images/3/0004.png?featherlight=false&width=90pc)

💡 **Pro Tip**
Sau khi đăng nhập thành công:
- Thiết lập MFA ngay lập tức
- Tạo bookmark cho URL đăng nhập
- Kiểm tra và ghi nhớ Region đang làm việc
- Làm quen với giao diện AWS Management Console

#### Bước tiếp theo

Trong các phần sau, chúng ta sẽ tìm hiểu về:
- AWS IAM Roles và Use Cases
- Các phương pháp xác thực nâng cao
- Quản lý quyền truy cập theo nguyên tắc tối thiểu