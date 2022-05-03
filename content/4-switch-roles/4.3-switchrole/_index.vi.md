+++
title = "Thực hiện switch role"
date = 2022
weight = 3
chapter = false
pre = "<b>4.3 </b>"
+++

#### Thực hiện switch role
1. Sau khi đăng nhập thành công. Click vào tên user **OperatorUser** ở menu góc trên bên phải.
 + Click **Switch Roles**
![Switch Role](../../../images/switchrole/switchrole6.png?width=90pc)

2. Click **Switch Role**.
![Switch Role](../../../images/switchrole/switchrole7.png?width=90pc)
3. Tại trang **Switch Role**:
   - **Account:** nhập Account ID chúng ta đang sử dụng
   - **Role:** nhập tên role mà bạn đã tạo ra trước đó **AdminRole**
   - **Color:** thiết lập màu cho tài khoản nhằm phân biệt tài khoản
   - Click **Switch Role**.

![Switch Role](../../../images/switchrole/switchrole8.png?width=90pc)

4. Sau khi switch role thành công bạn có thể thấy tên đã chuyển sang **AdminRole**. Bạn cũng có thể trở vể **OperatorUser** bằng cách click vào **Back to OperatorUser**.\
Hiện tại bạn đã có quyền **AdministratorAccess** mà chúng ta đã gán cho **Admin Role**.
![Switch Role](../../../images/switchrole/switchrolesuccess.png?width=90pc)

5. Chúc mừng bạn đã hoàn tất bài lab, thông qua bài lab này bạn đã nắm được:
  + Cách tạo IAM Group, User, Role.
  + Cách gán một policy.
  + Cách gán một inline policy. ( gán vào OperatorUser )
  + Cách đăng nhập sử dụng IAM User.
  + Cách thực hiện switch role.