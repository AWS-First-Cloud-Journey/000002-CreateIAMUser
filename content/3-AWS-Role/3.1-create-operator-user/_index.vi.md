---
title : "Tạo OperatorUser"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 3.1 </b> "
---

#### Tạo Operator User

1. Sử dụng tài khoản **AdminUser** bạn đã đăng nhập ở bước trước,  vào AWS Management Console và gõ IAM vào thanh tìm kiếm. Sau đó click vào kết quả tìm kiếm **IAM**.
{{% notice note %}}
Bạn có thể tìm kiếm bất kì dịch vụ AWS nào bằng cách gõ từ khóa vào thanh tìm kiếm
{{% /notice %}} 

![AWS IAM](/images/4/0001.png?featherlight=false&width=90pc)

1. Ở thanh điều hướng bên trái, chọn **Users** sau đó chọn **Add User**

![AWS IAM](/images/4/0002.png?featherlight=false&width=90pc)


2. Nhập tên User **Operator User**.

     + Click **AWS Management Console access**. 
     + Click **Custom password** rồi gõ một password tùy ý của bạn (lưu ý: bạn phải ghi nhớ mật khẩu này cho những lần đăng nhập trong tương lai). 
     + Bỏ chọn mục **User must create a new password...**.
     + Click **Next:Permissions**.

![AWS IAM](/images/4/0003.png?featherlight=false&width=90pc)

{{% notice info %}}
Bạn chuẩn bị tạo một user mà không có quyền gì cả, user này sẽ không thể thực hiện các tác vụ nào trên AWS account của bạn.
{{% /notice %}} 

3.	Click **Next:Tags**

![AWS IAM](/images/4/0004.png?featherlight=false&width=90pc)

4.	Click **Next:Review**.

![AWS IAM](/images/4/0005.png?featherlight=false&width=90pc)

5.	Kiểm tra thông tin chi tiết user sau đó chọn **Create User**.

![AWS IAM](/images/4/0006.png?featherlight=false&width=90pc)

6. Hoàn thành tạo Operation user.

![AWS IAM](/images/4/0007.png?featherlight=false&width=90pc)







