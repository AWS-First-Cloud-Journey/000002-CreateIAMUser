---
title : "Allow OperatorUser switch role"
date : "`r Sys.Date()`"
weight : 1
chapter : false
pre : " <b> 4.1 </b> "
---

#### Allow OperatorUser to switch role
{{% notice info %}}
When we create **OperatorUser** there are absolutely no permissions.\
For **OperatorUser** to be able to assume the **AdminRole** role, we will need to give **OperatorUser** permission to take over the role.
{{% /notice %}}

1. After creating the IAM Role **AdminRole** and IAM User **OperatorUser**, return to the main interface of the IAM service.
    + Click **Users**.
    + Click **OperatorUser**.

![AWS IAM](/images/6/0001.png?featherlight=false&width=90pc)

2. Click **Add inline policy**.

![AWS IAM](/images/6/0002.png?featherlight=false&width=90pc)

{{% notice info %}}
The inline policy is permission assigned directly to the IAM User and will not be reused for another IAM User.
{{% /notice %}}

3. Click on the **JSON** tab.
    + Fill in the policy content below, remember to replace <ACCOUNTID> with the account ID you are using, and created the **AdminRole** role before.
    + This policy allows the IAM User to assume the **AdminRole** role located in the account ID you specify.
    + Click **Review Policy**.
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


![AWS IAM](/images/6/0003.png?featherlight=false&width=90pc)

4. Name the inline policy `AllowSwitchAdminPolicy`.

	 Click **Create Policy**.

![AWS IAM](/images/6/0004.png?featherlight=false&width=90pc)