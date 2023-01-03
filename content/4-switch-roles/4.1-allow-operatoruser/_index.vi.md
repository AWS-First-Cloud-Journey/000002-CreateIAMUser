---
title : "Cho phép OperatorUser switch role"
date :  "`r Sys.Date()`" 
weight : 1
chapter : false
pre : " <b> 4.1 </b> "
---

#### Cho phép OperatorUser switch role
{{% notice info %}}
Khi chúng ta tạo ra **OperatorUser** hoàn toàn không có quyền nào cả.\
Để **OperatorUser** có thể đảm nhận role **AdminRole**, chúng ta sẽ cần cấp quyền cho **OperatorUser** có thể đảm nhận role.
{{% /notice %}}

1. Sau khi tạo xong IAM Role **AdminRole** và IAM User **OperatorUser**, quay lại giao diện chính của dịch vụ IAM.
    + Click **Users**.
    + Click **OperatorUser**.

![AWS IAM](/images/6/0001.png?featherlight=false&width=90pc)

2. Click **Add inline policy**.

![AWS IAM](/images/6/0002.png?featherlight=false&width=90pc)

{{% notice info %}}
Inline policy là quyền gán trực tiếp vào IAM User và sẽ không tái sử dụng cho một IAM User khác.
{{% /notice %}}

3. Click vào tab **JSON**.
    + Điền vào nội dung policy dưới đây, nhớ thay thế <ACCOUNTID> bằng account ID mà bạn đang sử dụng và trước đó bạn đã tạo role **AdminRole**.
    + Policy này cho phép IAM User có thể đảm nhận role **AdminRole** nằm trong account ID mà bạn chỉ định.
    + Click **Review Policy**.
 ```
{
    "Version": "2012-10-17",
    "Statement": {
        "Effect": "Allow",
        "Action": "sts:AssumeRole",
        "Resource": "arn:aws:iam::<ACCOUNTID>:role/AdminRole"
    }
}
 ```
  
![AWS IAM](/images/6/0003.png?featherlight=false&width=90pc)

4. Đặt tên cho inline policy là `AllowSwitchAdminPolicy`.
   
	Click **Create Policy**.

![AWS IAM](/images/6/0004.png?featherlight=false&width=90pc)
