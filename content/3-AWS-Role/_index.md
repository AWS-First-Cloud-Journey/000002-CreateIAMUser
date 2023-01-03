---
title : "Create IAM Role"
date : "`r Sys.Date()`"
weight : 3
chapter : false
pre : " <b> 3. </b> "
---

IAM Role is a feature that helps improve security on AWS. An IAM Role can be temporarily assigned to IAM Users and AWS resources either internally or externally to your account. Suppose, when an IAM User assumes an IAM Role, that IAM User will temporarily acquire the rights of that IAM Role. You should use the IAM Role when you want to provide short-term access to an IAM User or AWS resource.

In this practice, we will create one more IAM User named **OperatorUser**.

We will then create an IAM Role **Admin** assigned IAM Policy **AdministratorAccess** and allow **OperatorUser** to use this role.

#### Content
- [Create OperatorUser](3.1-create-operator-user)
- [Create Admin Role](3.2-create-admin-role)

IAM Role is a feature that helps improve security on AWS. An IAM Role can be temporarily assigned to IAM Users and AWS resources either internally or externally to your account. Suppose, when an IAM User assumes an IAM Role, that IAM User will temporarily acquire the rights of that IAM Role. You should use the IAM Role when you want to provide short-term access to an IAM User or AWS resource.

In this practice, we will create one more IAM User named **OperatorUser**.

We will then create an IAM Role **Admin** assigned IAM Policy **AdministratorAccess** and allow **OperatorUser** to use this role.

#### Nội dung
- [Create OperatorUser](3.1-create-operator-user)
- [Create Admin Role](3.2-create-admin-role)