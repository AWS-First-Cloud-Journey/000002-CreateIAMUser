+++
title = "IAM Group and IAM User"
date = 2022
weight = 1
chapter = false
pre = "<b>1.1 </b>"
+++


#### IAM Group

**IAM Group** is a feature that supports user management (*IAM User*). An IAM Group can contain many IAM Users. IAM Users in an IAM Group all enjoy the same rights to which that IAM Group is assigned.

#### IAM User

**IAM User** is a user located in an AWS Account. When you sign in to AWS, you will be signed in as an IAM User. If you're logging into AWS for the first time, you'll be logging in as a **root user**. In addition to the root user, you can create multiple other IAM Users to allow others to access the AWS resources in your AWS account.

![GroupandUser](/images/architecture/groupuser.png?width=60pc)