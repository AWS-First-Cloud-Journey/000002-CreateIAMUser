---
title : "Switch Role"
date : "`r Sys.Date()`"
weight : 4
chapter : false
pre : " <b> 4. </b> "
---

#### IAM Role Switching in AWS

ℹ️ Information
In this section, you will learn how to switch to an IAM Role that you previously created in your AWS account. Role switching is a fundamental IAM security feature that enables temporary access to resources across AWS accounts.

![AWS IAM Console - Role Switching Interface](/images/10/0006.png?featherlight=false&width=60pc)

🔒 Security Note
Role switching follows the principle of least privilege by providing temporary credentials instead of long-term access keys. This is a AWS security best practice for cross-account access.

#### Content
1. [Configure Role Switch Permissions for *OperatorUser*](3.1-allow-operatoruser/)
2. [Access AWS Console as *OperatorUser*](3.2-login-operatoruser/)
3. [Perform IAM Role Switch](3.3-switchrole/)

💡 Pro Tip
Always remember to switch back to your original role when you've completed your tasks in the assumed role. This helps maintain clear audit trails and prevents unintended resource access.
