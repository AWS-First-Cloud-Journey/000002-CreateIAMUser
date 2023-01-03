---
title : "Tạo IAM Role và IAM User"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 3. </b> "
---

IAM Role là tính năng giúp việc nâng cao tính bảo mật trên AWS. Một IAM Role có thể được gán tạm thời cho các IAM User và các tài nguyên AWS trong nội bộ (internal) hoặc bên ngoài (external) tài khoản của bạn. Giả sử, khi một IAM User tiếp nhận (assume) một IAM Role, IAM User đó sẽ tạm thời có được những quyền hạn của IAM Role đó. 

Bạn nên sử dụng IAM Role khi bạn muốn cung cấp quyền truy cập ngắn hạn cho một IAM User hoặc tài nguyên AWS.

Trong phần thực hành này, chúng ta sẽ:
- Tạo một IAM Role **Admin** được gán IAM Policy **AdministratorAccess**;
- Tạo thêm 1 IAM User có tên là **OperatorUser**;
- và cho phép **OperatorUser** được sử dụng role này.

#### Nội dung

- [Tạo Admin Role](3.1-create-admin-role)
- [Tạo OperatorUser](3.2-create-operator-user)

<!---
Trùng lắp
--->

