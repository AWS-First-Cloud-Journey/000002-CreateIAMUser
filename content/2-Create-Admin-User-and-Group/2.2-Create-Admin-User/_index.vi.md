---
title : "Tạo Admin User"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 2.2 </b> "
---

#### Tạo Admin User

1.	Ở thanh bên trái, chọn **Users** sau đó chọn **Add User**

![AWS IAM](/images/2/0001.png?featherlight=false&width=90pc)

2.	Bước 1: Details
- Nhập User name, ví dụ *AdminUser*.
- Click **Access key - Programmatic Access**.
- Click **Password - AWS Management Console access**.
- Click **Custom password** rồi gõ một password mạnh, tùy ý của bạn (lưu ý: bạn phải ghi nhớ mật khẩu này cho những lần đăng nhập trong tương lai). 
- Bỏ chọn mục **User must create a new password...**.
- Click **Next: Permissions.**

![AWS IAM](/images/2/0002.png?featherlight=false&width=90pc)

{{% notice note %}}
 Bằng cách chọn **AWS Management Console access**, bạn vừa cho phép IAM User được truy cập vào AWS thông qua bảng điều khiển AWS trên web.\
 Việc bỏ mục **User must create a new password...** cho phép người dùng khi lần đầu đăng nhập vào IAM User đó không cần phải tạo mật khẩu mới.
{{% /notice %}}

3.	Bước 2: Permissions 
   - Chọn **Add user to group**  
   - Chọn **AdminGroup** mà chúng ta tạo trước đó.
   - Click **Next: Tags**

![AWS IAM](/images/2/0003.png?featherlight=false&width=90pc)
4. Bước 3: Tags
   
- Tags (thẻ) là một tùy chọn không bắt buộc để tổ chức, theo dõi, hoặc điều khiển truy cập của user, thế nên bạn có thể thêm tags hoặc không.
- Click **Next: Review**.

5. Bước 4: Review 
   - Kiểm tra thông tin 
   - Click **Create user**

![AWS IAM](/images/2/0004.png?featherlight=false&width=90pc)

6.  Hoàn thành tạo user. Có thể download.csv để lưu trữ Access key.

![AWS IAM](/images/2/0005.png?featherlight=false&width=90pc)

7.  Tạo admin user thành công.

![AWS IAM](/images/2/0006.png?featherlight=false&width=90pc)

8.  Kiểm tra thông tin chi tiết user.

![AWS IAM](/images/2/0007.png?featherlight=false&width=90pc)


![AWS IAM](/images/2/0008.png?featherlight=false&width=90pc)

{{% notice info %}}
Sau khi tạo user, bạn sẽ thấy hiện lên hộp thoại download thông tin access key và secret key. Đây là thông tin dùng để thực hiện **Programmatic access** tới các tài nguyên của AWS thông qua **AWS CLI** và **AWS SDK**. Tạm thời chúng ta sẽ chưa sử dụng tới.

{{% /notice %}}