---
title : "Đăng nhập Admin User"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 2.3 </b> "
---

#### Đăng nhập vào AdminUser

1. Trở về dịch vụ IAM, và chọn **Users** ở thanh bên trái.
2. Nhấn vào tên của IAM User mà bạn vừa chọn.
3. Trong mục **Summary**, chọn tab **Security credentials**. Nhìn vào dòng **Summary: Console sign-in link** và copy đường link bên cạnh nó. Đây là đường link bạn dùng để đăng nhập vào IAM User.

![AWS IAM](/images/3/0001.png?featherlight=false&width=90pc)


4. Mở một tab ẩn danh của trình duyệt bạn đang sử dụng và paste đường link ấy vào thanh tìm kiếm. Enter.

![AWS IAM](/images/3/0002.png?featherlight=false&width=90pc)

{{% notice info %}}
Việc đăng nhập bằng tab ẩn danh cho phép bạn đăng nhập vào AWS bằng IAM User mà không cần phải log out khỏi root user trong tab chính.
{{% /notice %}}

5. Nhập đúng tên IAM User và password mà bạn đã nhập ở phần **tạo IAM User** ở trên. Nhấn **sign in**.

- Sau đó thực hiện đổi mật khẩu.

![AWS IAM](/images/02/0002.png?featherlight=false&width=90pc)

- Đăng nhập thành công.

![AWS IAM](/images/3/0003.png?featherlight=false&width=90pc)


6. Chúc mừng, bạn đã truy cập thành công vào tài khoản của bạn dưới danh nghĩa của một IAM User **AdminUser**.


![AWS IAM](/images/3/0004.png?featherlight=false&width=90pc)


7. Bước tiếp theo, chúng ta sẽ chuyển sang sử dụng IAM Role để nâng cao tính bảo mật hơn cho account của bạn nhé.