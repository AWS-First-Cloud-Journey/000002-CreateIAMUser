---
title : "Login Admin User"
date : "`r Sys.Date()`"
weight : 3
chapter : false
pre : " <b> 2.3 </b> "
---

## Login to AdminUser

1. Go back to the IAM service, and on the left sidebar, select **Users**.
2. Click on the name of the IAM User you just chose.
3. Under the **Summary** section, go to the **Security credentials** tab. Locate the line **Summary: Console sign-in link** and copy the link provided. This link will be used for logging in to the IAM User.

   ![AWS IAM](/images/3/0001.png?featherlight=false&width=90pc)

4. Open an incognito tab in your browser and paste the copied link into the address bar. Press Enter.

   ![AWS IAM](/images/3/0002.png?featherlight=false&width=90pc)

   {{% notice info %}}
   Logging in through the incognito tab allows access to AWS using the IAM User credentials without needing to log out from the root user session in the main tab.
   {{% /notice %}}

5. Enter the correct IAM User username and password that you set up in the **create IAM User** section earlier. Click **Sign In**.

   - Proceed to change the password.

   ![AWS IAM](/images/02/0002.png?featherlight=false&width=90pc)

   - You have successfully logged in.

   ![AWS IAM](/images/3/0003.png?featherlight=false&width=90pc)

6. Congratulations! You have now successfully accessed your account as an IAM User named **AdminUser**.

   ![AWS IAM](/images/3/0004.png?featherlight=false&width=90pc)

7. In the next step, we will transition to using an IAM Role to enhance the security of your account.
