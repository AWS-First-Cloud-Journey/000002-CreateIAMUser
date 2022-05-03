+++
title = "Create Admin Role"
date = 2022
weight = 2
chapter = false
pre = "<b>3.2 </b>"
+++

#### Create Admin Role
1. Access the management interface of the IAM service.
2. In the left sidebar, select **Roles** and then select **Create role**.

![Add Role](/images/2/createrole.png?width=90pc)
3. Click **Another AWS account** to create a role to be used in your existing account or any other AWS account.
4. With **Account ID**, enter the AWS account ID of the current account you are using
    - To see your account ID, click on your account name in the upper right corner
    ![View Account ID](/images/1-account-setup/AccountID.png?width=90pc)

![Add Role](/images/2/createrole2.png?width=90pc)

5. Select **Next: Permission**.

6. Type **AdministratorAccess** in the search bar and tick **AdministratorAccess**. Thus, you have allowed this IAM Role to have Admin access to your main account's AWS resources.

![Add Role](/images/2/createrole3.png?width=90pc)

7. Select **Next: Tags**.
8. Select **Next: Review**.
9. For **Role name**, Enter a name for the **AdminRole** role.
{{% notice info %}}
The name of the role must be unique to your account. Names are not case-sensitive.\
For example, the old role name ADMINUSER and creating a new role name adminuser will not work.
{{% /notice %}}

![Check Role Information](/images/2/createrole4.png?width=90pc)

10. Review the role and then select **Create role**