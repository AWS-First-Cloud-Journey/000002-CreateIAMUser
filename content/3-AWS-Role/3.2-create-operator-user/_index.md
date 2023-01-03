---
title : "Create OperatorUser"
date : "`r Sys.Date()`"
weight : 3
chapter : false
pre : " <b> 3.2 </b> "
---

#### Create OperatorUser

1. Using the **AdminUser** account you signed in to in the previous step. 
   
   Go to the AWS Management Console and type IAM in the search bar. 
   
   Then click on the search result **IAM**.
{{% notice note %}}
You can search for any AWS service by typing keywords in the search bar
{{% /notice %}}

![AWS IAM](/images/4/0001.png?featherlight=false&width=90pc)

2. In the left navigation bar, select **Users** then select **Add Users**

![AWS IAM](/images/4/0002.png?featherlight=false&width=90pc)


3. Enter User name `OperatorUser`.

     + Select **Access key - Programmatic access**
     + Select **Password - AWS Management Console access**.
     + Click **Custom password** and then type a strong password of your choice (note: you must remember this password for future logins).
     + Uncheck the item **User must create a new password...**.
     + Click **Next: Permissions**.

![AWS IAM](/images/4/0003.png?featherlight=false&width=90pc)

{{% notice info %}}
You are about to create a user without any permissions. This user will not be able to perform any tasks on your AWS account.
{{% /notice %}}

4. Click **Next:Tags**

![AWS IAM](/images/4/0004.png?featherlight=false&width=90pc)

5. Click **Next:Review**.

![AWS IAM](/images/4/0005.png?featherlight=false&width=90pc)

6. Check user details. Then select **Create User**.

![AWS IAM](/images/4/0006.png?featherlight=false&width=90pc)

7. Finish creating the OperatorUser.

![AWS IAM](/images/4/0007.png?featherlight=false&width=90pc)