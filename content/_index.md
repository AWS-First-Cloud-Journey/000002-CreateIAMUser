+++
title = "Quản trị quyền truy cập với IAM"
date = 2020
weight = 1
chapter = false
+++

# Quản trị quyền truy cập với IAM

#### Tổng quan
Trong bài lab này, bạn sẽ cải thiện khả năng quản trị quyền truy cập của tài khoản AWS của bạn với dịch vụ AWS Identity Access Management, thường được viết tắt là IAM. 

Bạn sẽ tạo IAM Group, gán quyền Admin (thông qua IAM Policy) sau đó thêm một IAM User vào group đó để user đó cũng có quyền Admin. 

Để thắt chặt vấn đề bảo mật hơn, bước tiếp theo bạn sẽ không sử dụng quyền admin trực tiếp nữa mà sẽ sử dụng IAM Role để có thể trao quyền truy cập admin tạm thời cho một IAM User.

#### AWS Identity and Access Management (IAM)

**IAM** là một công cụ trong AWS cho phép bạn kiểm soát truy cập tới các tài nguyển AWS của bạn một cách an toàn. Bạn có thể sử IAM để kiểm soát công tác **xác thực** (authentication) trong quá trình đăng nhập và công tác **ủy quyền** (authorization) trong quá trình sử dụng tài nguyên. 

#### IAM Group
**IAM Group** là một tính năng hỗ trợ việc quản lý người dùng (*IAM User*). Một IAM Group có thể chứa nhiều IAM User. Các IAM User ở trong một IAM Group đều hưởng chung quyền mà IAM Group đó được gán.

#### IAM User
**IAM User** là một người dùng nằm trong AWS Account. Khi bạn đăng nhập vào AWS, bạn sẽ phải đăng nhập dưới danh nghĩa của một IAM User. Nếu bạn mới đăng nhập vào AWS lần đầu tiên, bạn sẽ đăng nhập dưới danh nghĩa của *root user* (tạm dịch là người dùng gốc). Ngoài root user ra, bạn có thể tạo ra nhiều IAM User khác để cho phép người khác truy cập vào tài nguyên AWS trong tài khoản AWS của bạn.

#### IAM Policy
**IAM Policy** cấp quyền cho phép bạn truy cập các tài nguyên trong AWS account của bạn. IAM Policy có thể gán cho IAM Group, IAM User và IAM Role.
![GroupandUser](/images/architecture/groupuser.png?width=60pc)

#### IAM Role
**IAM Role** là tính năng giúp việc nâng cao tính bảo mật trên AWS. Một IAM Role có thể được gán tạm thời cho các IAM User và các tài nguyên AWS trong nội bộ (internal) hoặc bên ngoài (external) tài khoản của bạn. Giả sử, khi một IAM User tiếp nhận ( assume ) một IAM Role, IAM User đó sẽ **tạm thời** có được những quyền hạn của IAM Role đó. Bạn nên sử dụng IAM Role khi bạn muốn cung cấp quyền truy cập **ngắn hạn** cho một IAM User hoặc tài nguyên AWS.

Để một IAM User có thể tiếp nhận (assume) IAM Role, thì bản thân IAM Role cần cho phép User thực hiện thao tác tiếp nhận (trust policy).

Một đậc điểm quan trọng là IAM Role không có thông tin chứng thực (credentials) nên bạn sẽ không đăng nhập trực tiếp vào tài khoản AWS bằng IAM Role.

![GroupandUser](/images/architecture/roleuser.png?width=60pc)

{{% notice info %}}
Trong thực tế, một trong các phương pháp thực hành bảo mật là hạn chế cấp những quyền hạn gây ảnh hưởng trực tiếp tới hệ thống cho IAM User. IAM User sẽ phải chuyển vai trò ( switch role ) để có thể thực hiện những tác vụ quan trọng.
{{% /notice %}}

#### Nội dung chính

1. [IAM User và IAM Group](1-create-admin-user-and-group/)
2. [IAM Role](2-aws-role/)
3. [Chuyển đổi Role](3-switch-roles/)
