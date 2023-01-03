---
title : "Tạo OperatorUser"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 3.2 </b> "
---

#### Tạo Operator User

1. Sử dụng tài khoản **AdminUser** bạn đã đăng nhập ở bước trước. 
   
   Vào AWS Management Console và gõ IAM vào thanh tìm kiếm. 
   
   Sau đó click vào kết quả tìm kiếm **IAM**.
{{% notice note %}}
Bạn có thể tìm kiếm bất kì dịch vụ AWS nào bằng cách gõ từ khóa vào thanh tìm kiếm
{{% /notice %}} 

![AWS IAM](/images/4/0001.png?featherlight=false&width=90pc)

2. Ở thanh điều hướng bên trái, chọn **Users** sau đó chọn **Add Users**

![AWS IAM](/images/4/0002.png?featherlight=false&width=90pc)


3. Nhập tên User `OperatorUser`.

     + Chọn **Access key - Programmatic access**
     + Chọn **Password - AWS Management Console access**. 
     + Click **Custom password** rồi gõ một mật khẩu mạnh, tùy ý của bạn (lưu ý: bạn phải ghi nhớ mật khẩu này cho những lần đăng nhập trong tương lai). 
     + Bỏ chọn mục **User must create a new password...**.
     + Click **Next: Permissions**.

![AWS IAM](/images/4/0003.png?featherlight=false&width=90pc)

{{% notice info %}}
Bạn chuẩn bị tạo một user mà không có quyền gì cả.  User này sẽ không thể thực hiện các tác vụ nào trên AWS account của bạn.
{{% /notice %}} 

4.	Click **Next: Tags**

![AWS IAM](/images/4/0004.png?featherlight=false&width=90pc)

5.	Click **Next: Review**.

![AWS IAM](/images/4/0005.png?featherlight=false&width=90pc)

6.	Kiểm tra thông tin chi tiết user. Sau đó chọn **Create User**.

![AWS IAM](/images/4/0006.png?featherlight=false&width=90pc)

7. Hoàn thành tạo OperatorUser.

![AWS IAM](/images/4/0007.png?featherlight=false&width=90pc)







