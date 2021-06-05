+++
title = "Tạo Admin Role"
date = 2021
weight = 2
chapter = false
pre = "<b>2.2 </b>"
+++

#### Tạo Admin Role
1. Truy cập vào giao diện quản lý của dịch vụ IAM.
2. Ở thanh bên trái, chọn **Roles** và sau đó chọn **Create role**.

![Thêm Role](/images/2/createrole.png?width=90pc)
3. Click **Another AWS account** để tạo role được sử dụng trong account hiện tại của bạn hoặc 1 account AWS bất kỳ.
4. Với **Account ID**, nhập AWS account ID của tài khoản hiện tại bạn đang sử dụng
    - Để xem account ID, bạn nhấp vào tên tài khoản của mình ở góc trên bên phải
    ![Xem Account ID](/images/1-account-setup/AccountID.png?width=90pc)

![Thêm Role](/images/2/createrole2.png?width=90pc)

5. Chọn **Next: Permission**.

6. Gõ **AdministratorAccess** vào thanh tìm kiếm và đánh dấu **AdministratorAccess**. Như vậy, bạn đã cho phép IAM Role này có quyền truy cập Admin tới tài nguyên AWS của account chính của bạn.

![Thêm Role](/images/2/createrole3.png?width=90pc)

7. Chọn **Next: Tags**.
8. Chọn **Next: Review**.
9. Với **Role name**, Nhập tên cho role **AdminRole**.
{{% notice info %}}
Tên của role phải là duy nhất với tài khoản của bạn. Tên không được phân biệt theo chữ in hoa hay in thường.\
Ví dụ role name ADMINUSER cũ và tạo 1 role name mới adminuser sẽ không được.
{{% /notice %}}

![Kiểm tra thông tin Role](/images/2/createrole4.png?width=90pc)

10. Xem lại role và sau đó chọn **Create role**