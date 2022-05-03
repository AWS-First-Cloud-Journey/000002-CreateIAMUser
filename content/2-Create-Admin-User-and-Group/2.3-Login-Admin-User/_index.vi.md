+++
title = "Đăng nhập Admin User"
date = 2022
weight = 2
chapter = false
pre = "<b>2.3 </b>"
+++

#### Đăng nhập vào AdminUser

1. Trở về dịch vụ IAM, và chọn **Users** ở thanh bên trái.
2. Nhấn vào tên của IAM User mà bạn vừa chọn.
3. Trong mục **Summary**, chọn tab **Security credentials**. Nhìn vào dòng **Summary: Console sign-in link** và copy đường link bên cạnh nó. Đây là đường link bạn dùng để đăng nhập vào IAM User.
![Image](/images/1-account-setup/AccessLink.png?width=90pc)
4. Mở một tab ẩn danh của trình duyệt bạn đang sử dụng và paste đường link ấy vào thanh tìm kiếm.
![Image](/images/1-account-setup/SignInIAMUser.png?width=90pc)
{{% notice info %}}
Việc đăng nhập bằng tab ẩn danh cho phép bạn đăng nhập vào AWS bằng IAM User mà không cần phải log out khỏi root user trong tab chính.
{{% /notice %}}

5. Nhập đúng tên IAM User và password mà bạn đã nhập ở phần **tạo IAM User** ở trên. Nhấn **sign in**.
6. Chúc mừng, bạn đã truy cập thành công vào tài khoản của bạn dưới danh nghĩa của một IAM User **AdminUser**.
7. Bước tiếp theo, chúng ta sẽ chuyển sang sử dụng IAM Role để nâng cao tính bảo mật hơn cho account của bạn nhé.