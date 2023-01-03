---
title : "Tạo Admin Group"
date :  "`r Sys.Date()`" 
weight : 1
chapter : false
pre : " <b> 2.1 </b> "
---

#### Tạo Admin Group

1.	**Đăng nhập vào Bảng điều khiển** ở trang [AWS Web Service page](https://aws.amazon.com/)

2.	Nhấn vào tên tài khoản ở góc trên bên phải và chọn **Security Credentials**

![AWS IAM](/images/1/0001.png?featherlight=false&width=90pc)

{{%notice tip%}}
Trong trường hợp không thấy menu **Security Credentials**, bạn có thể click vào biểu tượng tìm kiếm và điền **IAM**. \
Sau đó click vào dịch vụ IAM để truy cập vào giao diện quản lý dịch vụ IAM.
{{%/notice%}}

![AWS IAM](/images/1/0002.png?featherlight=false&width=90pc)

3.	Ở thanh bên trái, chọn **User Groups** sau đó chọn **Create Group**

![AWS IAM](/images/1/0003.png?featherlight=false&width=90pc)

4.	Dưới mục **Name the group**, nhập tên Group (Ví dụ: *AdminGroup*) và cuộn chuột xuống dưới

![AWS IAM](/images/1/0004.png?featherlight=false&width=90pc)

5.	Ở phần **Attach permissions policies**, gõ `AdministratorAccesss` vào thanh tìm kiếm và nhấn enter. Từ danh sách hiện ra, bạn chọn **AdministratorAccesss**. Cuối cùng, chọn **Create Group**.

![AWS IAM](/images/1/0005.png?featherlight=false&width=90pc)

6. Hoàn thành tạo admin group.

![AWS IAM](/images/1/0006.png?featherlight=false&width=90pc)
