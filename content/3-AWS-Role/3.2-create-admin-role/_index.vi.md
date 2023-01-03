+++
title = "Tạo Admin Role"
date = 2022
weight = 2
chapter = false
pre = "<b>3.2 </b>"
+++

#### Tạo Admin Role

1. Truy cập vào giao diện quản lý của dịch vụ IAM.

2. Ở thanh bên trái, chọn **Roles** và sau đó chọn **Create role**.

![AWS IAM](/images/5/0001.png?featherlight=false&width=90pc)

3. Click **Another AWS account** để tạo role được sử dụng trong account hiện tại của bạn hoặc 1 account AWS bất kỳ.

![AWS IAM](/images/5/0002.png?featherlight=false&width=90pc)

4. Với **Account ID**, nhập AWS account ID của tài khoản hiện tại bạn đang sử dụng
    - Để xem account ID, bạn nhấp vào tên tài khoản của mình ở góc trên bên phải

5. Chọn **Next: Permission**.

6. Gõ **AdministratorAccess** vào thanh tìm kiếm và đánh dấu **AdministratorAccess**. Như vậy, bạn đã cho phép IAM Role này có quyền truy cập Admin tới tài nguyên AWS của account chính của bạn.

![AWS IAM](/images/5/0003.png?featherlight=false&width=90pc)

7. Chọn **Name, review and create**. Với **Role name**, Nhập tên cho role **AdminRole**.

![AWS IAM](/images/5/0004.png?featherlight=false&width=90pc)

{{% notice info %}}
Tên của role phải là duy nhất với tài khoản của bạn. Tên không được phân biệt theo chữ in hoa hay in thường.\
Ví dụ role name ADMINUSER cũ và tạo 1 role name mới adminuser sẽ không được.
{{% /notice %}}

8.  Chọn **Create role**. 

![AWS IAM](/images/5/0005.png?featherlight=false&width=90pc)

9. Hoàn thành tạo role.

![AWS IAM](/images/5/0006.png?featherlight=false&width=90pc)

10. Xem thông tin chi tiết cảu role.

![AWS IAM](/images/5/0007.png?featherlight=false&width=90pc)
