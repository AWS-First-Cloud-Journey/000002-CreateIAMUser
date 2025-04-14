---
title : "Create Admin Group"
date : "`r Sys.Date()`"
weight : 1
chapter : false
pre : " <b> 2.1 </b> "
---

#### Creating an IAM Admin Group

ℹ️ **Overview**
In this section, you will create an IAM Group with administrative permissions to centrally manage AWS administrators. This follows AWS best practices for identity and access management.

🔒 **Security Note**
Managing admin permissions through IAM Groups is a security best practice that enables centralized access control and simplified permission updates.

#### Implementation Steps

1. Access the **AWS Management Console** at [AWS Web Service page](https://aws.amazon.com/)

2. Click your AWS account name in the upper right corner and select **Security Credentials**

![AWS IAM](/images/1/0001.png?featherlight=false&width=90pc)

💡 **Pro Tip**
You can quickly access IAM by:
- Using the search bar in AWS Management Console
- Typing "IAM"
- Selecting IAM from the search results

![AWS IAM](/images/1/0002.png?featherlight=false&width=90pc)

3. In the navigation pane on the left, select **User Groups** then click **Create Group**

![AWS IAM](/images/1/0003.png?featherlight=false&width=90pc)

4. Under **Name the group**, enter your group name (Example: *AdminGroup*)

![AWS IAM](/images/1/0004.png?featherlight=false&width=90pc)

5. In the **Attach permissions policies** section:
   - Search for `AdministratorAccess`
   - Select the **AdministratorAccess** policy from the list
   - Click **Create Group**

⚠️ **Warning**: The AdministratorAccess policy grants full access to your AWS account. Use caution when assigning this policy and only grant it to trusted administrators.

![AWS IAM](/images/1/0005.png?featherlight=false&width=90pc)

6. Confirm that the Admin Group has been successfully created

![AWS IAM](/images/1/0006.png?featherlight=false&width=90pc)
