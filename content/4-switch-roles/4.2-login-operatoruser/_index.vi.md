---
title : "Đăng nhập OperatorUser"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 4.2 </b> "
---

#### Đăng nhập AWS Management Console với OperatorUser

ℹ️ **Tổng quan**
Trong phần này, bạn sẽ đăng nhập vào AWS Management Console với tài khoản OperatorUser đã tạo. OperatorUser hiện chỉ có quyền assume IAM Role và chưa có quyền truy cập trực tiếp vào các dịch vụ AWS.

#### Các bước thực hiện

1. Truy cập URL đăng nhập IAM User:
   - Trong tab **Security credentials** của OperatorUser
   - Copy đường dẫn đăng nhập console dành riêng cho tài khoản AWS của bạn

💡 **Pro Tip**
Lưu URL đăng nhập vào bookmark để truy cập nhanh trong tương lai

![AWS IAM](/images/7/0001.png?featherlight=false&width=90pc)

2. Đăng nhập vào AWS Management Console:
   - Mở cửa sổ trình duyệt mới 
   - Dán URL đăng nhập vào thanh địa chỉ
   - Nhập thông tin đăng nhập:
     + IAM user name: **OperatorUser**
     + Password đã được cấp
   - Nhấn **Sign in**

⚠️ **Lưu ý**
Đảm bảo nhập chính xác thông tin đăng nhập để tránh bị khóa tài khoản

![AWS IAM](/images/7/0002.png?featherlight=false&width=90pc)

3. Xác nhận trạng thái quyền hạn:
   - Truy cập thử dịch vụ IAM
   - Bạn sẽ thấy thông báo không có quyền truy cập
   - Điều này xác nhận OperatorUser chưa có quyền trực tiếp với các dịch vụ AWS

🔒 **Security Note**
Việc giới hạn quyền trực tiếp và yêu cầu assume role là một phương pháp bảo mật tốt, tuân thủ nguyên tắc đặc quyền tối thiểu

![AWS IAM](/images/7/0003.png?featherlight=false&width=90pc)