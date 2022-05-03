+++
title = "Manage access with IAM"
date = 2022
weight = 1
chapter = false
+++

# Manage access to AWS resources with AWS Identity and Access Management (IAM)

#### Overview
In this lab, you will improve the access management of your AWS account with the AWS Identity Access Management service, commonly abbreviated as IAM.

You will create an IAM Group, assign Admin rights (via IAM Policy) then add an IAM User to that group so that user also has Admin rights.
![GroupandUser](/images/architecture/groupuser.png?width=60pc)

To tighten the security issue even more, in the next steps you will not use direct admin user anymore but will use IAM Role to be able to give temporary admin access to an IAM User.
![GroupandUser](/images/architecture/roleuser.png?width=60pc)

#### Content
1. [IAM User and IAM Group](1-create-admin-user-and-group/)
2. [IAM Role](2-aws-role/)
3. [Switch Roles](3-switch-roles/)