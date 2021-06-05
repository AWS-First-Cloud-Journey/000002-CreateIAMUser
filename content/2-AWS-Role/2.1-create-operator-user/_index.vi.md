+++
title = "Tạo OperatorUser"
date = 2021
weight = 1
chapter = false
pre = "<b>2.1 </b>"
+++

#### Tạo Operator User

1. Sử dụng tài khoản **AdminUser** bạn đã đăng nhập ở bước trước,  vào AWS Management Console và gõ IAM vào thanh tìm kiếm. Sau đó click vào kết quả tìm kiếm **IAM**.
{{% notice note %}}
Bạn có thể tìm kiếm bất kì dịch vụ AWS nào bằng cách gõ từ khóa vào thanh tìm kiếm
{{% /notice %}} 

![Search Service](/images/2/search.png?width=90pc)

2. Ở thanh điều hướng bên trái, chọn **Users** sau đó chọn **Add User**
  + Nhập tên User **Operator User**.
  + Click **AWS Management Console access**. 
  + Click **Custom password** rồi gõ một password tùy ý của bạn (lưu ý: bạn phải ghi nhớ mật khẩu này cho những lần đăng nhập trong tương lai). 
  + Bỏ chọn mục **User must create a new password...**.
  + Click **Next:Permissions**.
{{% notice info %}}
Bạn chuẩn bị tạo một user mà không có quyền gì cả, user này sẽ không thể thực hiện các tác vụ nào trên AWS account của bạn.
{{% /notice %}} 
3.	Click **Next:Tags**
4.	Click **Next:Review**.
5.	Kiểm tra thông tin chi tiết user sau đó chọn **Create User**.
