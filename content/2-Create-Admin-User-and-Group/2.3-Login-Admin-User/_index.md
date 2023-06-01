---
title : "Login Admin User"
date : "`r Sys.Date()`"
weight : 3
chapter : false
pre : " <b> 2.3 </b> "
---

#### Login to AdminUser

1. Return to the IAM service, and select **Users** in the left sidebar.
2. Click on the name of the IAM User you just selected.
3. In the **Summary** section, select the **Security credentials** tab. Look at the line **Summary: Console sign-in link** and copy the link next to it. This is the link you use to log in to the IAM User.

![AWS IAM](/images/3/0001.png?featherlight=false&width=90pc)


4. Open an incognito tab of the browser you are using and paste the link into the search bar. Enter.

![AWS IAM](/images/3/0002.png?featherlight=false&width=90pc)

{{% notice info %}}
The incognito tab login allows you to log in to AWS with an IAM User without having to log out of the root user in the main tab.
{{% /notice %}}

5. Enter the correct IAM User name and password that you entered in the **create IAM User** section above. Click **sign in**.

- Then change the password.

![AWS IAM](/images/02/0002.png?featherlight=false&width=90pc)

- Logged in successfully.

![AWS IAM](/images/3/0003.png?featherlight=false&width=90pc)

6. Congratulations, you have successfully accessed your account as an IAM User **AdminUser**.


![AWS IAM](/images/3/0004.png?featherlight=false&width=90pc)


7. In The next step, we will switch to using IAM Role to improve the security of your account.