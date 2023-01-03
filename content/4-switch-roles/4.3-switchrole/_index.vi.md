---
title : "Chuyển đổi role"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 4.3 </b> "
---


#### Thực hiện switch role
1. Sau khi đăng nhập thành công, bạn click vào tên **OperatorUser** ở menu góc trên bên phải.
    + Click **Switch Roles**

![AWS IAM](/images/8/0001.png?featherlight=false&width=90pc)

2. Click **Switch Role**.


![AWS IAM](/images/8/0002.png?featherlight=false&width=90pc)


3. Tại trang **Switch Role**:
      - **Account:** nhập Account ID chúng ta đang sử dụng
      - **Role:** nhập tên role **AdminRole** mà bạn đã tạo ra trước đó 
      - **Color:** thiết lập màu cho tài khoản nhằm phân biệt tài khoản
      - Click **Switch Role**.

![AWS IAM](/images/8/0003.png?featherlight=false&width=90pc)

4. Sau khi switch role thành công bạn có thể thấy tên đã chuyển sang **AdminRole**. Bạn cũng có thể trở vể **OperatorUser** bằng cách click vào **Switch back**.

	Hiện tại bạn đã có quyền **AdministratorAccess** mà chúng ta đã gán cho **Admin Role**.

![AWS IAM](/images/8/0004.png?featherlight=false&width=90pc)

5. Chúc mừng bạn đã hoàn tất bài lab.
   
   Thông qua bài lab này bạn đã nắm được:
     + Cách tạo IAM Group, User, Role.
     + Cách gán một policy.
     + Cách gán một inline policy (gán vào OperatorUser).
     + Cách đăng nhập sử dụng IAM User.
     + Cách thực hiện switch role.

![AWS IAM](/images/8/0005.png?featherlight=false&width=90pc)