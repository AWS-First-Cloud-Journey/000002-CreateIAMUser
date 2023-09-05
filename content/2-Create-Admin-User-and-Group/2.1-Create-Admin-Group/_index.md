---
title : "Create Admin Group"
date : "`r Sys.Date()`"
weight : 1
chapter : false
pre : " <b> 2.1 </b> "
---

## Create Admin Group

1. **Login to Dashboard** at [AWS Web Service page](https://aws.amazon.com/)

2. Click on the account name in the upper right corner and select **Security Credentials**

![AWS IAM](/images/1/0001.png?featherlight=false&width=90pc)

> **Tip:** In case you do not see the **Security Credentials** menu, you can click on the search icon and enter **IAM**.
Then click on the IAM service to access the IAM service management interface.

![AWS IAM](/images/1/0002.png?featherlight=false&width=90pc)

3. In the left sidebar, select **User Groups** and then select **Create Group**

![AWS IAM](/images/1/0003.png?featherlight=false&width=90pc)

4. Under **Name the group**, enter a Group name (Example: *AdminGroup*) and scroll down.

![AWS IAM](/images/1/0004.png?featherlight=false&width=90pc)

5. In the **Attach permissions policies** section, type `AdministratorAccess` in the search bar and press Enter.
From the list that appears, select **AdministratorAccess**. Finally, select **Create Group**.

![AWS IAM](/images/1/0005.png?featherlight=false&width=90pc)

6. Finish creating an admin group.

![AWS IAM](/images/1/0006.png?featherlight=false&width=90pc)
