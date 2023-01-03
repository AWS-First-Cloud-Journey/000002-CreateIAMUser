---
title : "Create Admin Role"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 3.1 </b> "
---

#### Create Admin Role

1. Access the management interface of the IAM service.

2. In the left sidebar, select **Roles** and then select **Create role**.

![AWS IAM](/images/5/0001.png?featherlight=false&width=90pc)

3. Click **AWS account** to create a role to be used in your existing account or any other AWS accounts.

![AWS IAM](/images/5/0002.png?featherlight=false&width=90pc)

4. Click **Another AWS account** 
- With **Account ID**, enter the AWS account ID of the current account you are using.
  (To see your account ID, click on your account name in the upper right corner.) 
- Select **Next**.

5. Type `AdministratorAccess` in the search bar, enter and tick **AdministratorAccess**. 
   
   Thus, you have allowed this IAM Role to have Admin access to your main account's AWS resources.
   
   Select **Next**.

![AWS IAM](/images/5/0003.png?featherlight=false&width=90pc)

6.  For **Role name**, enter a name for the role, example `AdminRole`.

![AWS IAM](/images/5/0004.png?featherlight=false&width=90pc)

{{% notice info %}}
The role name must be unique to your AWS account. Names are not case-sensitive.\
For example, the old role name ADMINUSER and creating a new role name adminuser will not work.
{{% /notice %}}

7. Select **Create role**.

![AWS IAM](/images/5/0005.png?featherlight=false&width=90pc)

8. Complete role creation.

![AWS IAM](/images/5/0006.png?featherlight=false&width=90pc)

9. View detailed information about the role.

![AWS IAM](/images/5/0007.png?featherlight=false&width=90pc)