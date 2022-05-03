+++
title = "Create Admin Group"
date = 2022
weight = 1
chapter = false
pre = "<b>2.1 </b>"
+++

#### Create Admin Group

1. **Login to Dashboard** at [AWS Web Service page](https://aws.amazon.com/)
2. Click on the account name in the upper right corner and select **My Security Credentials**

![Image](/images/1-account-setup/MySecurity.png?width=15pc)

{{%notice tip%}}
In case you do not see the **My Security Credentials** menu, you can click on the search icon and enter **IAM**. \
Then click on the IAM service to access the IAM service management interface.
{{%/notice%}}

![Image](/images/1-account-setup/iam.png?width=90pc)

3. In the left sidebar, select **User Groups** then select **Create Group**
4. Under **Name the group**, enter a Group name (Example: *AdminGroup*) and scroll down.

![Image](/images/1-account-setup/GroupName.png?width=90pc)

5. In the **Attach permissions policies** section, type **AdministratorAccesss** in the search bar and click it. Finally, select **Create Group**.

![Image](/images/1-account-setup/GroupPolicy.png?width=90pc)