---
title : "Tạo IAM Role"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 3. </b> "
---

IAM Role là tính năng giúp việc nâng cao tính bảo mật trên AWS. Một IAM Role có thể được gán tạm thời cho các IAM User và các tài nguyên AWS trong nội bộ (internal) hoặc bên ngoài (external) tài khoản của bạn. Giả sử, khi một IAM User tiếp nhận ( assume ) một IAM Role, IAM User đó sẽ tạm thời có được những quyền hạn của IAM Role đó. Bạn nên sử dụng IAM Role khi bạn muốn cung cấp quyền truy cập ngắn hạn cho một IAM User hoặc tài nguyên AWS.

Trong phần thực hành này, chúng ta sẽ tạo thêm 1 IAM User có tên là **OperatorUser**.

Sau đó chúng ta sẽ tạo một IAM Role **Admin** được gán IAM Policy **AdministratorAccess** và cho phép **OperatorUser** được sử dụng role này.

#### Nội dung
- [Tạo OperatorUser](3.1-create-operator-user)
- [Tạo Admin Role](3.2-create-admin-role)

IAM Role is a feature that helps improve security on AWS. An IAM Role can be temporarily assigned to IAM Users and AWS resources either internally or externally to your account. Suppose, when an IAM User assumes an IAM Role, that IAM User will temporarily acquire the rights of that IAM Role. You should use the IAM Role when you want to provide short-term access to an IAM User or AWS resource.

In this practice, we will create one more IAM User named **OperatorUser**.

We will then create an IAM Role **Admin** assigned IAM Policy **AdministratorAccess** and allow **OperatorUser** to use this role.

#### Content
- [Create OperatorUser](3.1-create-operator-user)
- [Create Admin Role](3.2-create-admin-role)

