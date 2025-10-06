# AWS IAM Access Control Workshop

[![AWS](https://img.shields.io/badge/AWS-IAM-orange.svg)](https://aws.amazon.com/iam/)
[![Workshop](https://img.shields.io/badge/Workshop-Hands--on-blue.svg)](https://cloudjourney.awsstudygroup.com)
[![License](https://img.shields.io/badge/License-MIT--0-green.svg)](LICENSE)

## 🎯 Overview

This hands-on workshop teaches you how to implement enterprise-grade access control using **AWS Identity and Access Management (IAM)**. You'll learn to manage users, groups, roles, and policies following AWS security best practices.

## 🔒 What You'll Learn

- **IAM Fundamentals**: Users, Groups, Policies, and Roles
- **Security Best Practices**: Principle of least privilege
- **Role-Based Access**: Temporary credentials and secure access patterns
- **Access Management**: Group-based permissions and role switching

## 🏗️ Workshop Architecture

The workshop demonstrates two key IAM patterns:

### 1. Basic Administrative Structure
```
IAM Group (Admins) → IAM Policy (AdministratorAccess) → IAM Users
```

### 2. Role-Based Access Control
```
IAM User → Assume Role → IAM Role (with specific permissions)
```

## 📚 Workshop Modules

| Module | Topic | Duration |
|--------|-------|----------|
| **1** | [Introduction to IAM](content/1-Introduction/) | 15 min |
| **2** | [Create Admin User and Group](content/2-Create-Admin-User-and-Group/) | 20 min |
| **3** | [AWS Roles](content/3-AWS-Role/) | 25 min |
| **4** | [Switch Roles](content/4-switch-roles/) | 20 min |
| **5** | [Cleanup](content/5-Cleanup/) | 10 min |

## 🚀 Getting Started

### Prerequisites
- AWS Account with root access
- Basic understanding of AWS Console
- Web browser

### Quick Start
1. **Clone the repository**
   ```bash
   git clone https://github.com/AWS-First-Cloud-Journey/000002-CreateIAMUser.git
   cd 000002-CreateIAMUser
   ```

2. **Access the workshop**
   - Open `public/index.html` in your browser, or
   - Visit the [live workshop site](https://cloudjourney.awsstudygroup.com)

3. **Follow the modules** in sequence starting with Introduction

## 🛠️ Workshop Content

### Module 1: Introduction
- IAM concepts and terminology
- Users vs Groups vs Roles
- Policy structure and permissions

### Module 2: Admin User Setup
- Create IAM Group with admin permissions
- Add IAM User to the group
- Configure console access and MFA

### Module 3: IAM Roles
- Create administrative role
- Create operator user with limited permissions
- Understand role trust relationships

### Module 4: Role Switching
- Configure role assumption permissions
- Practice switching between roles
- Understand temporary credentials

### Module 5: Cleanup
- Remove created resources
- Best practices for resource cleanup

## 🔧 Local Development

This workshop uses Hugo static site generator:

```bash
# Install Hugo (if needed)
# macOS: brew install hugo
# Ubuntu: sudo apt install hugo

# Run locally
hugo server -D

# Build static site
hugo
```

## 🌐 Multi-Language Support

- **English**: Complete workshop content
- **Vietnamese**: Full translation available

## 📖 Additional Resources

- [AWS IAM Documentation](https://docs.aws.amazon.com/iam/)
- [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS Security Blog](https://aws.amazon.com/blogs/security/)

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

## 📄 License

This project is licensed under the MIT-0 License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Issues**: [GitHub Issues](https://github.com/AWS-First-Cloud-Journey/000002-CreateIAMUser/issues)
- **Community**: [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)
- **Blog**: [AWS Study Group Blog](https://awsstudygroup.com)

---

**Part of the [AWS First Cloud Journey](https://cloudjourney.awsstudygroup.com) series**

Made with ❤️ by the AWS Study Group Community
