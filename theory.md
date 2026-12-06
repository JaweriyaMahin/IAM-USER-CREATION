IAM User (identity and access management)
1. Definition

An IAM User is an identity created inside an AWS account for a specific person or application.

It is used to authenticate and access AWS resources according to the permissions assigned to that user.

2. Purpose of IAM User

IAM users are mainly used to provide individual and controlled access to AWS.

For example:

AWS Account
    |
    ├── Developer
    ├── Tester
    ├── Admin
    └── Support

Each user can have different access depending on their job.

3. IAM User Name

Every IAM user has a unique username within the AWS account.

Example:

developer01
tester01
admin01

The username identifies the user.

4. IAM User Credentials

An IAM user can have credentials depending on how the user needs to access AWS.

Console credentials

Used to log in to the AWS Management Console.

Username
Password
Programmatic credentials

Used to access AWS through:

AWS CLI
AWS SDK
AWS API

These can include:

Access Key ID
Secret Access Key

5. IAM User Permissions

Permissions determine what an IAM user can do in AWS.

For example:

IAM User
   ↓
Can view S3
Can upload S3 files
Cannot delete S3 files

Without the required permission, the requested action is denied.

6. IAM User Authentication

Authentication means verifying the identity of the user.

For console access:

Username + Password
        ↓
Authentication
        ↓
AWS Console

MFA can provide an additional security factor.

7. IAM User Authorization

After authentication, AWS checks whether the user is authorized to perform the requested action.

Example:

User → Delete S3 Object
             ↓
       Permission Check
             ↓
       Allowed / Denied
8. IAM User and MFA

MFA = Multi-Factor Authentication

MFA adds another verification step during login.

Example:

Password
   +
MFA Code
   ↓
Access

It provides additional protection if the password is compromised.

9. IAM User Access

An IAM user can be given access according to the organization's requirements.

For example:

Developer → Required development access
Support   → Required support access
Tester    → Required testing access

The important principle is to give only the access required for the user's work.


10. IAM User for Programmatic Access

An IAM user can also be used when programmatic access is required.

Example:

Script
  ↓
AWS CLI/API
  ↓
IAM User Credentials
  ↓
AWS Resource

However, long-term access keys should be avoided when a more secure temporary-credential mechanism is available.

11. IAM User Security

Important security practices:

Use strong passwords.
Enable MFA.
Never share credentials.
Never expose secret access keys.
Don't upload access keys to GitHub.
Give only required permissions.
Remove unused credentials.
Review access regularly.


12. IAM User Example

Suppose a company has an employee who needs access to AWS.

The administrator creates:

Username: developer01

The user receives appropriate access.

Now the user can perform only the AWS actions permitted to that identity.

For example:

developer01
     ↓
Allowed → View S3
Allowed → Upload S3
Denied  → Delete S3


“An IAM user is an identity created within an AWS account for a specific person or application. It can have credentials such as a console password or programmatic access credentials. The user's access to AWS resources is controlled by permissions, and MFA can be enabled for additional security. IAM users are mainly used to provide individual and controlled access to AWS.”

