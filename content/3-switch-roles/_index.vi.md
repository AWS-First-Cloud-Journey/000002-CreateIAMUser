+++
title = "Chuyển đổi Role"
date = 2020
weight = 3
chapter = false
pre = "<b>3. </b>"
+++

Role là xác định một tập các quyền hạn mà bạn có thể dựa vào đó truy xuất dữ liệu. Khái niệm này khá tương tự như sử dụng IAM. Khi bạn đăng nhập như là một user, bạn có một tập các quyền liên quan.

Tuy nhiên, bạn sẽ không đăng nhập vào role mà sẽ có thể chuyển đổi qua lại giữa các role. Việc này sẽ tạm thời sử dụng các quyền hạn của role thay cho quyền hạn của account. Role có thể nằm bên trong tài khoản của bạn hoặc từ một AWS Account khác.

**Nội dung:**
- [Thêm các Role đã tạo](#thêm-các-role-đã-tạo)
- [Chuyển đổi giữa các Role](#chuyển-đổi-giữa-các-role)

#### Thêm các Role đã tạo

1. Truy cập vào AWS Management Console, tìm đến menu người dùng ở vị trí góc trên bên phải của trang.

![SwitchRoles](../../../images/3/1.png?width=90pc)

2. Chọn **Switch Roles** để bắt đầu việc chuyển đổi Role.

![SwitchRoles](../../../images/3/2.png?width=90pc)

1. Ở trang **Switch role**, chọn **Switch Role** để thêm Role vào account.

![SwitchRoles](../../../images/3/3.png?width=90pc)

4. Ở trang tiếp đó, nhập thông tin của role đã được tạo
   - **Account:**  Số tài khoản định danh của AWS
   - **Role:**      Tên role mà bạn đã tạo ra trước đó (VD): **MyAdminRole**)
   - **Color:**     Thiết lập màu cho tài khoản nhằm phân biệt tài khoản
   - Chọn **Switch Role** để thêm role.
5. Thực hiện lại các bước trên để thêm role MyDBAdmin  **MyDBAdmin** vào account.

![SwitchRoles](../../../images/3/5.png?width=90pc)

6. Cuối cùng, mục **Role History** sẽ hiển thị 2 role đã được thêm vào ở trên.

![SwitchRoles](../../../images/3/6.png?width=90pc)

#### Chuyển đổi giữa các Role

1. Trong **User menu**, chọn vào một role ở mục **Role History**. Hãy thử chọn role **MyAdminRole**.
2. Truy cập vào **EC2 Management Console**, bạn sẽ thấy danh sách các instance trong region.

![SwitchRoles](../../../images/3/4.png?width=90pc)

3. Bây giờ, hãy thực hiện lại bước trên và chọn role **MyDBAdmin**.
4. Truy cập vào **EC2 Management Console**, bạn sẽ thấy danh sách các instance không còn được hiển thị nữa.
5. Nếu chọn vào **EC2 Dashboard**, sẽ có một số chức năng hiển thị lỗi do không được phân quyền trên EC2 với role **MyDBAdmin**.

![SwitchRoles](../../../images/3/7.png?width=90pc)

6. Cuối cùng, hãy thử truy xuất vào **RDS Management Console**. Chọn **Databases** ở thanh điều hướng.
7. Bởi vì role đã được phân quyền với chính sách **DatabaseAdministrator**, vì vậy sử dụng role này bạn sẽ có thể thấy được danh sách các RDS Instance.

![SwitchRoles](../../../images/3/8.png?width=90pc)
