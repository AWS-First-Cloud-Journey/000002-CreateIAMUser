---
title : "Dọn dẹp tài nguyên"
date :  "`r Sys.Date()`" 
weight : 5 
chapter : false
pre : " <b> 5. </b> "
---

#### Giới thiệu về Dọn dẹp Tài nguyên AWS

ℹ️ **Tổng quan**
Sau khi hoàn thành bài lab, việc dọn dẹp tài nguyên AWS là bước quan trọng để:
- Tránh phát sinh chi phí không cần thiết
- Duy trì môi trường AWS gọn gàng và có tổ chức
- Tuân thủ các nguyên tắc quản lý tài nguyên tốt nhất

#### Các bước dọn dẹp tài nguyên IAM

⚠️ **Lưu ý quan trọng**
Trước khi xóa tài nguyên IAM, hãy đảm bảo:
- Đã đăng xuất khỏi các phiên làm việc của user cần xóa
- Không còn tài nguyên AWS nào phụ thuộc vào các IAM entity này
- Đã sao lưu bất kỳ dữ liệu quan trọng nào (nếu cần)

1. Xóa IAM User:
   - Truy cập AWS Management Console
   - Điều hướng đến dịch vụ **IAM**
   - Chọn mục **Users**
   - Chọn user liên quan đến bài lab
   - Click **Delete**

![AWS IAM](/images/9/0001.png?featherlight=false&width=90pc)

2. Xác nhận việc xóa IAM User:
   - Kiểm tra kỹ thông tin user sẽ xóa
   - Nhập tên user để xác nhận
   - Click **Delete** để hoàn tất

![AWS IAM](/images/9/0002.png?featherlight=false&width=90pc)

3. Xóa IAM User Group:
   - Quay lại dịch vụ **IAM**
   - Chọn mục **User groups**
   - Chọn group liên quan đến bài lab
   - Click **Delete**

![AWS IAM](/images/9/0003.png?featherlight=false&width=90pc)

4. Xác nhận việc xóa IAM User Group:
   - Kiểm tra kỹ thông tin group sẽ xóa
   - Click **Delete** để hoàn tất

💡 **Pro Tip**
Sử dụng AWS CloudFormation hoặc AWS CDK để tự động hóa việc tạo và xóa tài nguyên trong các bài lab tương lai

🔒 **Security Note**
Việc dọn dẹp tài nguyên IAM không sử dụng giúp tăng cường bảo mật bằng cách giảm thiểu các điểm truy cập tiềm ẩn vào tài khoản AWS của bạn

![AWS IAM](/images/9/0004.png?featherlight=false&width=90pc)