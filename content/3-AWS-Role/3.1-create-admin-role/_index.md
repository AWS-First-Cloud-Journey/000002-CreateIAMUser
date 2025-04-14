---
title : "Create Admin Role"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 3.1 </b> "
---

#### Creating an IAM Admin Role

ℹ️ **Overview**
In this section, you will create an IAM Role with administrative permissions that can be assumed by trusted entities within your AWS account. This implements the AWS security principle of temporary, role-based access.

🔒 **Security Note**
IAM Roles provide more secure access management compared to long-term credentials, as they issue temporary security credentials with automatic rotation.

#### Implementation Steps

1. Navigate to the **IAM Console**:
   - Access the AWS Management Console
   - Search for and select "IAM" in the services search bar

2. Create a new role:
   - In the left navigation pane, select **Roles**
   - Click **Create role**

![AWS IAM](/images/5/0001.png?featherlight=false&width=90pc)

3. Select the trusted entity type:
   - Choose **AWS account** 
   - This allows the role to be used within your AWS account or other trusted AWS accounts

![AWS IAM](/images/5/0002.png?featherlight=false&width=90pc)

4. Configure trust relationship:
   - Select **Another AWS account**
   - Enter your AWS account ID in the **Account ID** field
   - To find your account ID, check the upper right corner of the console
   - Click **Next**

💡 **Pro Tip**
Save your AWS account ID in a secure location - you'll need it frequently for IAM configurations and cross-account access.

5. Assign permissions:
   - Search for `AdministratorAccess` in the permissions filter
   - Select the **AdministratorAccess** managed policy
   - Click **Next**

⚠️ **Warning**
The AdministratorAccess policy grants full access to all AWS services and resources. Follow your organization's security policies when assigning this level of access.

![AWS IAM](/images/5/0003.png?featherlight=false&width=90pc)

6. Configure role details:
   - Enter a descriptive name (e.g., `AdminRole`)
   - (Optional) Add a description explaining the role's purpose
   - Review the trust policy and permissions

![AWS IAM](/images/5/0004.png?featherlight=false&width=90pc)

ℹ️ **Important**
Role names must be unique within your AWS account and are not case-sensitive. For example, you cannot create 'AdminRole' if 'adminrole' already exists.

7. Review and create:
   - Verify all configurations are correct
   - Click **Create role**

![AWS IAM](/images/5/0005.png?featherlight=false&width=90pc)

8. Confirm role creation:
   - You should see a success message
   - The role is now ready for use

![AWS IAM](/images/5/0006.png?featherlight=false&width=90pc)

9. Review role details:
   - Access the role's summary page
   - Note the role ARN and trusted entities
   - Verify the attached permissions

![AWS IAM](/images/5/0007.png?featherlight=false&width=90pc)

💡 **Pro Tip**
Consider implementing additional security controls such as permission boundaries or trust policy conditions to further restrict role access based on your security requirements.
