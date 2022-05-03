+++
title = "IAM Policy"
date = 2022
weight = 2
chapter = false
pre = "<b>1.2 </b>"
+++

#### IAM Policy

**IAM Policy** cấp quyền cho phép bạn truy cập các tài nguyên trong AWS account của bạn. IAM Policy có thể gán cho IAM Group, IAM User và IAM Role.

Ví dụ ở hình dưới chúng ta sẽ gán IAM Policy vào IAM Group hoặc IAM User. IAM User được gán IAM Policy sẽ có thể truy cập và thực hiện các hành động được cho phép bởi IAM Policy tới các tài nguyên của AWS như máy chủ ảo EC2 hoặc Amazon S3 bucket.

![GroupandUser](/images/architecture/groupuser.png?width=60pc)
