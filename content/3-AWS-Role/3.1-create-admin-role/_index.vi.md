+++
title = "Tạo Admin Role"
date = 2022
weight = 2
chapter = false
pre = "<b>3.1 </b>"
+++

#### Tạo Admin Role

1. Truy cập vào giao diện quản lý của dịch vụ IAM.

2. Ở thanh bên trái, chọn **Roles** và sau đó chọn **Create role**.

![AWS IAM](/images/5/0001.png?featherlight=false&width=90pc)

3. Click **AWS account** để tạo role được sử dụng trong account hiện tại của bạn hoặc một account AWS bất kỳ.

![AWS IAM](/images/5/0002.png?featherlight=false&width=90pc)

4. Click **Another AWS account** 
- Với **Account ID**, nhập AWS account ID của tài khoản hiện tại bạn đang sử dụng
  (Để xem account ID, bạn nhấp vào tên tài khoản của mình ở góc trên bên phải)
  Chọn **Next**.

5. Gõ `AdministratorAccess` vào thanh tìm kiếm, enter và đánh dấu **AdministratorAccess**. 
   
   Như vậy, bạn đã cho phép IAM Role này có quyền truy cập Admin tới tài nguyên AWS của account chính của bạn.
   
  Chọn **Next**.

![AWS IAM](/images/5/0003.png?featherlight=false&width=90pc)

6. Với **Role name**, nhập tên cho role, ví dụ `AdminRole`. 

![AWS IAM](/images/5/0004.png?featherlight=false&width=90pc)

{{% notice info %}}
Tên của role phải là duy nhất với tài khoản của bạn. Tên không được phân biệt theo chữ in hoa hay in thường.\
Ví dụ role name ADMINUSER cũ và tạo 1 role name mới adminuser sẽ không được.
{{% /notice %}}

7.  Chọn **Create role**. 

![AWS IAM](/images/5/0005.png?featherlight=false&width=90pc)

8. Hoàn thành tạo role.

![AWS IAM](/images/5/0006.png?featherlight=false&width=90pc)

9. Xem thông tin chi tiết của role.

![AWS IAM](/images/5/0007.png?featherlight=false&width=90pc)
