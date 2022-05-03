+++
title = "Create OperatorUser"
date = 2022
weight = 1
chapter = false
pre = "<b>3.1 </b>"
+++

#### Create Operator User

1. Using the **AdminUser** account you signed in to in the previous step, go to the AWS Management Console and type IAM in the search bar. Then click on the search result **IAM**.
{{% notice note %}}
You can search for any AWS service by typing keywords in the search bar
{{% /notice %}}

![Search Service](/images/2/search.png?width=90pc)

2. In the left navigation bar, select **Users** then select **Add User**
  + Enter User name **Operator User**.
  + Click **AWS Management Console access**.
  + Click **Custom password** and then type a password of your choice (note: you must remember this password for future logins).
  + Uncheck the item **User must create a new password...**.
  + Click **Next:Permissions**.
{{% notice info %}}
You are about to create a user without any permissions, this user will not be able to perform any tasks on your AWS account.
{{% /notice %}}
3. Click **Next:Tags**
4. Click **Next:Review**.
5. Check user details then select **Create User**.