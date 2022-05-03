+++
title = "Create Admin User"
date = 2022
weight = 2
chapter = false
pre = "<b>2.2 </b>"
+++

#### Create Admin User

1. In the left sidebar, select **Users** then select **Add User**
2. Enter the User name (Example: *AdminUser*).
  + Click **AWS Management Console access**.
  + Click **Programmatic Access**.
  + Click **Custom password** and then type a password of your choice (note: you must remember this password for future logins).
  + Uncheck the item **User must create a new password...**.
  + Click **Next:Permissions**.

![Image](/images/1-account-setup/AddUser.png?width=90pc)

{{% notice note %}}
 By selecting **AWS Management Console access**, you have just authorized the IAM User to access AWS through the AWS web console.\
 Removing the **User must create a new password...** entry allows the first user to log in to the IAM that User does not need to create a new password.
{{% /notice %}}

3. Click the **Add user to group** tab and click **AdminGroup** that we created earlier.
4. Click **Next:Tags**
    - Tags are optional to organize, track, or control user access, so you can add tags or not.
5. Click **Next:Review**.
6. Check user details then select **Create User**.
{{% notice info %}}
After creating a user, you will see a dialog box to download access key and secret key information. This is the information used to perform **Programmatic access** to AWS resources through the **AWS CLI** and **AWS SDK**. We will not be using it for the time being.

{{% /notice %}}