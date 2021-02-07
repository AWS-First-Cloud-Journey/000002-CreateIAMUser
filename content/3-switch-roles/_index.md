+++
title = "Switching Roles"
date = 2020
weight = 3
chapter = false
pre = "<b>3. </b>"
+++

A *role* specifies a set of permissions that you can use to access AWS resources that you need. In that sense, it is similar to a user in AWS Identity and Access Management (IAM). When you sign in as a user, you get a specific set of permissions. 

However, you don't sign in to a role, but once signed in you can switch to a role. This temporarily sets aside your original user permissions and instead gives you the permissions assigned to the role. The role can be in your own account or any other AWS account.

**Contents:**
- [Adding roles for switching](#adding-roles-for-switching)
- [Switch between Roles](#switch-between-roles)

#### Adding roles for switching

1. Access to AWS Management Console, navigate to your account menu on the top right of the page.

![SwitchRoles](../../../images/3/1.png?width=90pc)

2. Select **Switch Roles** to start role switching.

![SwitchRoles](../../../images/3/2.png?width=90pc)

3. On **Switch role** page, select **Switch Role** to adding role to account.

![SwitchRoles](../../../images/3/3.png?width=90pc)

4. In the next page, input the role information:
   - **Account:**  Account number that attached the role
   - **Role:**      Name of the Role that we previously created (Ex: **MyAdminRole**)
   - **Color:**     Select color for labeling.
   - Select **Switch Role** to change the role.
5. Repeat one more time to add the role **MyDBAdmin** to account.

![SwitchRoles](../../../images/3/5.png?width=90pc)

6. After all, the **Role History** will shows the two role that you added above.

![SwitchRoles](../../../images/3/6.png?width=90pc)

#### Switch between Roles

1. In the **User menu**, click on the added role in the **Role History** section. We will try first with **MyAdminRole**.
2. Access the **EC2 Management Console**, you can see the list of instance show in **Tokyo** region.

![SwitchRoles](../../../images/3/4.png?width=90pc)

3. Now, change the role to **MyDBAdmin**.
4. Access the **EC2 Management Console**, you will see that there is no EC2 instance listed out in **Tokyo** region any more.
5. If you go to **EC2 Dashboard**, there will be some error due to the lack of permission of this role.

![SwitchRoles](../../../images/3/7.png?width=90pc)

6. Finally, try to access **RDS Management Console**. Select **Databases** on the navigation panel.
7. Because the role attached with the policy of **DatabaseAdministrator**, so that when using this role to access RDS databases, you can list out the list of DB Instances there.

![SwitchRoles](../../../images/3/8.png?width=90pc)
