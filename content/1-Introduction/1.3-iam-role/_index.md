+++
title = "IAM Role"
date = 2022
weight = 3
chapter = false
pre = "<b>1.3 </b>"
+++

#### IAM Role

**IAM Role** is a feature that enhances security on AWS. An IAM Role can be temporarily assigned to IAM Users and AWS resources either internally or externally to your account. Suppose, when an IAM User assumes an IAM Role, that IAM User will **temporarily** acquire the rights of that IAM Role. You should use the IAM Role when you want to provide **short-term** access to an IAM User or AWS resource.

For an IAM User to assume an IAM Role, the IAM Role itself needs to allow the user to perform assumed action via a trust policy.

An important feature is that the IAM Role has no credentials, so you won't be able to log into your AWS account directly using the IAM Role.

![GroupandUser](/images/architecture/roleuser.png?width=60pc)

{{% notice info %}}
In the production environment, one of the security practices is to restrict the granting of permissions directly to the IAM User. The IAM user will have to switch roles to be able to perform important tasks.
{{% /notice %}}