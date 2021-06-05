+++
title = "Tạo IAM Role"
date = 2020
weight = 2
chapter = false
pre = "<b>2. </b>"
+++

IAM Role là tính năng giúp việc nâng cao tính bảo mật trên AWS. Một IAM Role có thể được gán tạm thời cho các IAM User và các tài nguyên AWS trong nội bộ (internal) hoặc bên ngoài (external) tài khoản của bạn. Giả sử, khi một IAM User tiếp nhận ( assume ) một IAM Role, IAM User đó sẽ tạm thời có được những quyền hạn của IAM Role đó. Bạn nên sử dụng IAM Role khi bạn muốn cung cấp quyền truy cập ngắn hạn cho một IAM User hoặc tài nguyên AWS.

Trong phần thực hành này, chúng ta sẽ tạo thêm 1 IAM User có tên là **OperatorUser**.

Sau đó chúng ta sẽ tạo một IAM Role **Admin** được gán IAM Policy **AdministratorAccess** và cho phép **OperatorUser** được sử dụng role này.


**Nội dung:**
- [Tạo OperatorUser](2.1-create-operator-user)
- [Tạo Admin Role](2.2-create-admin-role)


