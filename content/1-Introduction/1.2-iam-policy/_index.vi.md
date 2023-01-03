---
title : "IAM Policy"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 1.2 </b> "
---

#### IAM Policy

**IAM Policy** cấp cho bạn quyền truy cập những tài nguyên trong tài khoản AWS của bạn. IAM Policy có thể được chỉ định cho IAM Group, IAM User, và IAM Role.

Ví dụ trong hình bên dưới, chúng ta sẽ gán IAM Policy cho IAM Group hay IAM User. Những IAM User được chỉ định với IAM Policy sẽ có thể truy cập và thực hiện những hành động được ủy quyền bởi IAM Policy đối với tài nguyên AWS như máy chủ ảo EC2 hoặc Amazon S3 buckets.

![AWS IAM](/images/10/0004.png?featherlight=false&width=60pc)