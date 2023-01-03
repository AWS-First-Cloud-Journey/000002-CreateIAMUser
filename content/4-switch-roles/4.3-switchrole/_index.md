---
title : "IAM Group and IAM User"
date : "`r Sys.Date()`"
weight : 3
chapter : false
pre : " <b> 4.3 </b> "
---


#### Implement switch role
1. After successful login. Click on the user name **OperatorUser** in the upper right corner menu.
    + Click **Switch Roles**

![AWS IAM](/images/8/0001.png?featherlight=false&width=90pc)

2. Click **Switch Role**.


![AWS IAM](/images/8/0002.png?featherlight=false&width=90pc)


3. At the **Switch Role** page:
      - **Account:** enter the Account ID we are using
      - **Role:** enter the name of the role you created earlier **AdminRole**
      - **Color:** set the color for the account to distinguish the account
      - Click **Switch Role**.

![AWS IAM](/images/8/0003.png?featherlight=false&width=90pc)

4. After a successful role switch you can see the name has changed to **AdminRole**. You can also return to **OperatorUser** by clicking **Back to OperatorUser**.\
You now have the **AdministratorAccess** permission that we assigned to the **Admin Role**.

![AWS IAM](/images/8/0004.png?featherlight=false&width=90pc)

5. Congratulations on completing the lab, through this lab you have learned:
     + How to create IAM Group, User, and Role.
     + How to assign a policy.
     + How to assign an inline policy. (assign to OperatorUser )
     + How to log in using IAM User.
     + How to implement switch role.

![AWS IAM](/images/8/0005.png?featherlight=false&width=90pc)