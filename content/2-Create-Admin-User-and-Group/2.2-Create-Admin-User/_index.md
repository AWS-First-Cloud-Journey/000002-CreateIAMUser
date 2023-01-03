---
title : "Create Admin User"
date : "`r Sys.Date()`"
weight : 2
chapter : false
pre : " <b> 2.2 </b> "
---

#### Create Admin User

1. In the left sidebar, select **Users** then select **Add User**

![AWS IAM](/images/2/0001.png?featherlight=false&width=90pc)

2. Step 1: Details
   -  Enter the User name, example *AdminUser*.
    + Click **Access key - Programmatic Access**.
    + Click **Password - AWS Management Console access**.
    + Click **Custom password** and then type a strong password of your choice (note: you must remember this password for future logins).
    + Uncheck the item **User must create a new password...**.
    + Click **Next: Permissions**.


![AWS IAM](/images/2/0002.png?featherlight=false&width=90pc)

<!---
Trong hình,  đánh số các bước 13456, không có bước 2
--->


{{% notice note %}}
 By selecting **AWS Management Console access**, you have just authorized the IAM User to access AWS through the AWS web console.\
 Removing the **User must create a new password...** entry allows the first user to log in to the IAM User without having to create a new password.
{{% /notice %}}

3. Step 2: Permissions 
   - Click the **Add user to group**  
   - Select the **AdminGroup** that we created earlier.
   - Click **Next: Tags**

![AWS IAM](/images/2/0003.png?featherlight=false&width=90pc)

4. Step 3: Tags
   
    - Tags are optional to organize, track, or control user access, so you can add tags or not.
    - Click **Next: Review**.

5. Step 4: Review 
   - Check the information 
   - Click **Create user**

![AWS IAM](/images/2/0004.png?featherlight=false&width=90pc)

6. Complete user creation. 
   You can download.csv to store the Access key.

![AWS IAM](/images/2/0005.png?featherlight=false&width=90pc)

7. Create admin user successfully.

![AWS IAM](/images/2/0006.png?featherlight=false&width=90pc)

8. Check user details.

![AWS IAM](/images/2/0007.png?featherlight=false&width=90pc)


![AWS IAM](/images/2/0008.png?featherlight=false&width=90pc)

{{% notice info %}}
After creating a user, you will see a dialog box to download the access key and secret key information. This is the information used to perform **Programmatic access** to AWS resources through the **AWS CLI** and **AWS SDK**. We will not be using it for the time being.

{{% /notice %}}