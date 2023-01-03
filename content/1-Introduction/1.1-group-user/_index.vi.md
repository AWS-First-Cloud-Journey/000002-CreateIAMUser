---
title : "IAM Group và IAM User"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 1.1</b> "
---
#### IAM Group

**IAM Group** là một tính năng hỗ trợ việc quản lý người dùng (*IAM User*). Một IAM Group có thể chứa nhiều IAM User. Các IAM User ở trong một IAM Group đều hưởng chung quyền mà IAM Group đó được gán.

#### IAM User

**IAM User** là một người dùng nằm trong AWS Account. Khi bạn đăng nhập vào AWS, bạn sẽ phải đăng nhập dưới danh nghĩa của một IAM User. Nếu bạn mới đăng nhập vào AWS lần đầu tiên, bạn sẽ đăng nhập dưới danh nghĩa của *root user* (tạm dịch là người dùng gốc). Ngoài root user ra, bạn có thể tạo ra nhiều IAM User khác để cho phép người khác truy cập vào tài nguyên AWS trong tài khoản AWS của bạn.

![AWS IAM](/images/10/0003.png?featherlight=false&width=60pc)