---
title : "Tạo IAM Group và IAM User"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 2. </b> "
---

#### Thiết lập Quyền Quản trị AWS với IAM

ℹ️ **Tổng quan**
Trong phần này, bạn sẽ học cách thiết lập và quản lý quyền quản trị viên (Administrator) trong AWS theo phương pháp thực hành tốt nhất. Quy trình này bao gồm việc tạo IAM Group để quản lý quyền tập trung và IAM User để thực hiện các tác vụ quản trị hàng ngày.

🔒 **Security Note**
- Tránh sử dụng tài khoản Root cho các hoạt động hàng ngày
- Áp dụng nguyên tắc đặc quyền tối thiểu khi cấp quyền
- Sử dụng IAM Groups để quản lý quyền tập trung
- Thực hiện kiểm tra định kỳ các quyền đã cấp

#### Các bước chính

1. Tạo IAM Admin Group
   - Thiết lập nhóm với quyền AdministratorAccess
   - Áp dụng các chính sách bảo mật phù hợp

2. Tạo IAM Admin User
   - Tạo user với thông tin xác thực an toàn
   - Thêm user vào Admin Group
   - Thiết lập các yêu cầu mật khẩu mạnh

3. Thiết lập bảo mật nâng cao
   - Kích hoạt xác thực đa yếu tố (MFA)
   - Cấu hình chính sách mật khẩu
   - Thiết lập giám sát hoạt động

⚠️ **Lưu ý quan trọng**
Hãy lưu trữ an toàn:
- URL đăng nhập IAM User
- Thông tin xác thực ban đầu
- Mã khôi phục MFA (nếu có)

💡 **Pro Tip**
- Sử dụng trình quản lý mật khẩu an toàn
- Tạo bookmark cho URL đăng nhập IAM
- Thiết lập cảnh báo cho các hoạt động quan trọng
- Định kỳ xem xét và cập nhật quyền truy cập

#### Nội dung chi tiết
- [Tạo Admin Group](2.1-create-admin-group/)
- [Tạo Admin User](2.2-create-admin-user/)
- [Đăng nhập vào AWS Console với AdminUser](2.3-login-admin-user/)
