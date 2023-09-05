---
title : "Introduction"
date : "`r Sys.Date()`"
weight : 1
chapter : false
pre : " <b> 1. </b> "
---

## AWS Identity and Access Management (IAM) Overview

AWS Identity and Access Management (IAM) is a powerful web service that enables you to effectively manage access to your AWS resources while maintaining security. IAM provides centralized control over permissions, allowing you to determine which users have access to specific AWS resources. This article outlines the key features and components of IAM and how to access and utilize them.

## AWS Account Root User

Upon creating an AWS account, you are given an initial sign-in identity known as the AWS account root user. This root user possesses complete access to all AWS services and resources within the account. It's essential to safeguard these credentials and refrain from using them for routine tasks. Instead, reserve the root user for tasks exclusive to its capabilities. Refer to the [AWS Account Management Reference Guide](#) for tasks necessitating root user credentials.

## IAM Features

IAM offers several critical features:

### Shared Access to AWS Account

Grant others permissions to manage and use your AWS resources without sharing your passwords or access keys.

### Granular Permissions

Allocate varying permissions to different individuals for distinct resources. For example, provide complete access to services like Amazon EC2, Amazon S3, and more for some users, while granting others read-only access to specific S3 buckets or limited control over certain EC2 instances.

### Secure Access for EC2-based Applications

IAM facilitates secure credential provisioning for applications running on Amazon EC2 instances, granting them permissions to access other AWS resources, including S3 buckets and DynamoDB tables.

### Multi-factor Authentication (MFA)

Enhance security by enabling two-factor authentication for both your account and individual users. This mandates the use of both a password or access key and a code from a configured device. You can even employ WebAuthn for MFA if you possess an AWS-supported FIDO security key.

### Identity Federation

Allow users with existing passwords (e.g., from corporate networks or internet identity providers) to temporarily access your AWS account.

### Identity Information for Assurance

AWS CloudTrail provides log records containing identity information of resource requesters, all tied to IAM identities.

### PCI DSS Compliance

IAM adheres to Payment Card Industry (PCI) Data Security Standard (DSS) requirements for processing, storing, and transmitting credit card data.

### Integration with AWS Services

IAM seamlessly integrates with various AWS services. Refer to the [list of supported services](#).

### Eventual Consistency

IAM, like other AWS services, operates on an eventually consistent basis due to data replication across multiple servers. Plan IAM changes accordingly to ensure their propagation.

### No Additional Cost

IAM and AWS Security Token Service (STS) are included with your AWS account at no extra charge. Charges only apply when accessing other AWS services via IAM users or STS temporary credentials.

## Accessing IAM

You can interact with IAM through various methods:

### AWS Management Console

Utilize the browser-based AWS Management Console to manage IAM and AWS resources. Refer to the [AWS Sign-In User Guide](#) for more details.

### AWS Command Line Tools

The AWS command line tools enable you to perform IAM and AWS tasks from your system's command line efficiently. AWS provides the AWS Command Line Interface (AWS CLI) and AWS Tools for Windows PowerShell. Explore the [user guides](#) for installation and usage instructions.

### AWS SDKs

AWS offers SDKs for various programming languages and platforms, simplifying programmatic access to IAM and AWS services. The SDKs handle tasks like request signing and error management. Review the [Tools for Amazon Web Services page](#) for SDK information.

### IAM Query API

For programmatic access, use the IAM Query API to issue HTTPS requests directly to the service. Sign requests using your credentials. Refer to the [IAM API Reference](#) for more details.

## Exploring IAM Components

In this section, we'll delve into fundamental IAM components, including IAM Groups, IAM Users, IAM Policies, and IAM Roles.
#### Content
- [IAM Group and IAM User](1.1-group-user/)
- [IAM Policy](1.2-iam-policy/)
- [IAM Role](1.3-iam-role/)