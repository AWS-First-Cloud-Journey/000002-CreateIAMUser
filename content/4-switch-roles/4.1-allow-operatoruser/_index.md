+++
title = "Allow OperatorUser switch role"
date = 2022
weight = 1
chapter = false
pre = "<b>4.1 </b>"
+++

#### Allow OperatorUser switch role
{{% notice info %}}
When we create **OperatorUser** there are absolutely no permissions.\
In order for **OperatorUser** to be able to assume the **AdminRole** role, we will need to give **OperatorUser** permission to take over the role.
{{% /notice %}}

1. After creating IAM Role **AdminRole** and IAM User **OperatorUser**, return to the main interface of IAM service.
 + Click **Users**.
 + Click **OperatorUser**.
![Switch Role](../../../images/switchrole/switchrole.png?width=90pc)
2. Click **Add Inline Policy**.
![Switch Role](../../../images/switchrole/switchrole2.png?width=90pc)
{{% notice info %}}
Inline policy is a permission assigned directly to the IAM User and will not be reused for another IAM User.
{{% /notice %}}

3. Click on the "JSON" tab.
 + Fill in the policy content below, remember to replace <ACCOUNTID> with the account ID you are using and create the **AdminRole** role.
 + This policy allows the IAM User to assume the **AdminRole** role located in the account ID you specify.
 ```
{
    "Version": "2012-10-17",
    "Statement": {
        "Effect": "Allow",
        "Action": "sts:AssumeRole",
        "Resource": "arn:aws:iam::<ACCOUNTID>:role/AdminRole"
    }
}
 ```
  + Click **Review Policy**.
![Switch Role](../../../images/switchrole/switchrole3.png?width=90pc)

4. Name the inline policy **AllowSwitchAdminRole**.
  + Click **Create Policy**.

![Switch Role](../../../images/switchrole/switchrole4.png?width=90pc)