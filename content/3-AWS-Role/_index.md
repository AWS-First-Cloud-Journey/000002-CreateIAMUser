---
title : "Create IAM Role and IAM User"
date : "`r Sys.Date()`"
weight : 3
chapter : false
pre : " <b> 3. </b> "
---

## Create IAM Role and IAM User

IAM Role serves as a valuable security feature within AWS. It enables the temporary assignment of privileges to both IAM Users and AWS resources, whether they are associated with your account internally or externally. Essentially, when an IAM User assumes an IAM Role, they temporarily inherit the permissions associated with that specific role.

IAM Roles are particularly useful when granting short-term access to IAM Users or AWS resources.

Throughout this exercise, we will perform the following tasks:
- Establish an IAM Role named **Admin** and associate it with the IAM Policy **AdministratorAccess**.
- Generate an additional IAM User titled **OperatorUser**.
- Authorize **OperatorUser** to utilize the designated role.

## Content

- [Create Admin Role](3.1-create-admin-role)
- [Create OperatorUser](3.2-create-operator-user)


