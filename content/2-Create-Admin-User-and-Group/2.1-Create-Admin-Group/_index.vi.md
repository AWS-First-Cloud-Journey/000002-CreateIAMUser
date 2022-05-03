+++
title = "Tạo Admin Group"
date = 2022
weight = 1
chapter = false
pre = "<b>2.1 </b>"
+++

#### Tạo Admin Group

1.	**Đăng nhập vào Bảng điều khiển** ở trang [AWS Web Service page](https://aws.amazon.com/)
2.	Nhấn vào tên tài khoản ở góc trên bên phải và chọn **My Security Credentials**

![Image](/images/1-account-setup/MySecurity.png?width=15pc)

{{%notice tip%}}
Trong trường hợp không thấy menu **My Security Credentials**, bạn có thể click vào biểu tượng tìm kiếm và điền **IAM**. \
Sau đó click vào dịch vụ IAM để truy cập vào giao diện quản lý dịch vụ IAM.
{{%/notice%}}

![Image](/images/1-account-setup/iam.png?width=90pc)

3.	Ở thanh bên trái, chọn **User Groups** sau đó chọn **Create Group**
4.	Dưới mục **Name the group**, nhập tên Group (Ví dụ: *AdminGroup*) và cuộn chuột xuống dưới

![Image](/images/1-account-setup/GroupName.png?width=90pc)

5.	Ở phần **Attach permissions policies**, gõ **AdministratorAccesss** vào thanh tìm kiếm và nhấn chọn nó. Cuối cùng, chọn **Create Group**.

![Image](/images/1-account-setup/GroupPolicy.png?width=90pc)

