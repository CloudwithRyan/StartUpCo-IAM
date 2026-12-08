# Project 1 - Identity and Access Management

# Project overview

This project focuses on improving the security of StartupCo's AWS environment through IAM.

# Client Background 

A fast growing tech start up company that recently launched their first product - A fitness tracking app. 
The company has 10 employees who all currently share the AWS root account credentials to access and manage their cloud resources.

### Security Challenges

- Shared root access account
- No individual user permissions
- No MFA
- Credentials shared through team chat 

## 1. Existing Architecture

StartupCo's current architecture highlights how businesses can overlook important security measures when initially getting their infrastructure off the ground.

The infrastructure is deployed within a single Availability Zone, creating a potential single point of failure. If that Availability Zone experiences an outage, the application could become unavailable. This is a potential future infrastructure improvement but not something that is associated with the task at hand.

They are also using default security groups rather than configuring rules specifically for their infrastructure. This can introduce unnecessary access and communication between resources.

Additionally, employees are sharing access to the root account and distributing credentials through team chat. This creates significant security risks, as compromised credentials could give an unauthorised person access to the AWS environment.

![AWS Architecture](architecture/current-architecture.png)

## 2. Root Account Security

### 2.1 Multi Factor Authentication 

MFA was already enabled on the root account before this project but was reviewed and verified, this provides an additional layer of security and reduces the risk of unauthorised access

![Root account MFA](evidence/01-root-security/mfa-enabled.png)

### 2.2 Seperate Administrator Account

Existing administrator account used to carry out the project instead of creating another administrator. 
AWS root account credentials should not be used for everyday administration.
A separate administrator account should be created with the permissions required to manage AWS resources, IAM users, groups and policies.
This reduces exposure of the highly privileged root account and ensures routine administrative activities are carried out using a separate identity.
The root account should be reserved for tasks that specifically require root access, with MFA enabled and credentials stored securely.
The administrator account should also have MFA enabled and its permissions should be protected.

![Admin user account](evidence/01-root-security/admin-user.png)

### 2.3 Storing Credentials Securely

The root account credentials, along with MFA recovery information, recovery codes and any backup authentication arrangements, should be stored in an approved company password manager or secure credential vault, with access restricted to authorised personnel.
Account credentials, especially the root account should never be shared over group chats, emails or team storage.

## 3. IAM Users & Groups

### 3.1 IAM Groups

I navigated to the AWS console's IAM section and selected Groups from the side menu. I created the four groups required for the startup.

I approached the groups first so that when I came to create the users, I could assign them to the relevant groups during the creation process.

I created four groups, each with its own purpose. Each group will require different access and permissions based on the tasks they will be carrying out. Not everyone needs the same level of access, so this allows us to implement the principle of least privilege, only giving users the minimum access required to complete their tasks and minimising potential security risks.

- Analysts - They will be responsible for analysing data and accessing relevant data resources. Their permissions will be read-only, preventing them from making unwanted changes.
- Developers - They will be responsible for testing and developing the application and its supporting infrastructure. They will require access to EC2 and S3 resources, along with the ability to view CloudWatch logs.
- Finance - They will have access to Cost Explorer and AWS Budgets to monitor where money is being spent and identify opportunities to refine the current setup and reduce costs.
- Operations -  They will be responsible for managing the infrastructure and ensuring the application is operating as smoothly and reliably as required.

You will also have the option to assign permissions when creating a group. I didn't do this just yet, as that's something I'll be covering later in the project.

![IAM Groups Created](evidence/02-iam-user-groups/IAMGroups.png)

### 3.2 IAM Users

I navigated to the AWS console's IAM section and selected Users from the side menu. I created the 10 users required for the startup to help organise employee access and structure permissions.

I created 4 Developers, 3 Analysts, 2 Operations and 1 Finance user. I chose a naming structure that would keep things organised without overcomplicating the situation. You'll notice I used a slightly different naming convention for Finance. My reasoning was that this user is the Finance Manager, and if additional employees join the team in the future, I can introduce the numbered naming structure for those working under the manager.

When creating each user, you're given the option to add them to a group. As I had already created my groups, I could assign each user to the relevant group during this stage.

Each user is now assigned to a group containing employees working within the same area of the business. This helps keep access organised and ensures that employees receive permissions relevant to their responsibilities, rather than giving everyone the same level of access.

![IAM Users](evidence/02-iam-user-groups/IAMUsers.png)
![IAM Users Analyst](evidence/02-iam-user-groups/analysts-users.png)
![IAM Users Dev](evidence/02-iam-user-groups/developer-users.png)
![IAM Users Finance](evidence/02-iam-user-groups/finance-user.png)
![IAM Users Ops](evidence/02-iam-user-groups/operations-users.png)
![Users Groups](evidence/02-iam-user-groups/Users-Groups.png)

## 4. Security Requirements

### 4.1 Enable MFA for all Users

Enabling MFA for all users creates a stronger security wall between the employee and any potential threats. This is an additional authentication process when trying to access the account, where the user must input a code or approve a request using their chosen authenticator app or device.

Adding this second simple step to your security can block over 99% of automated account-compromise attacks. It makes you a much harder target, although more sophisticated attacks such as phishing and stolen session credentials can still pose a risk.

The project does imply and require all users to have MFA enabled. For the purpose of this project, I have just completed, captured and documented this for one user, as it's not a real working environment and I wouldn't be gaining anything from setting up MFA 10 separate times using my own authenticator app. In a real working environment, each employee would need to register their own MFA device.

![MFA Enabled](evidence/02-iam-user-groups/MFA-enabled.png)

### 4.2 Create strong password policy

This is also a crucial stage and something that you can implement just once from your user account, which has been given administrator access. You navigate the console again to the IAM section and, on the left-hand side, you'll see Account settings, where you should find the password policy section.

You are given the option to use the AWS default policy or create your own custom policy. Creating your own custom policy will give you more control over how you'd like your employees to handle their logins.

You have the ability to choose the minimum password length, require a selection of symbols, numbers and letters, and configure password reuse restrictions. You can also decide whether users are allowed to change their own passwords.

Again, this is a simple, account-wide setup that will automatically apply to IAM users, including any new users created in the future. A one-time configuration that helps establish consistent password requirements across the account.

The password policy you can see below is what I have implemented on my own account, adding that extra layer of security.

![Password Policy set up](evidence/01-root-security/password-policy.png)

### 4.3 Ensuring Users can only access whats needed.

This plays a crucial part in the security setup of any infrastructure, as it comes back to the principle of least privilege. You only want to give each employee the bare minimum access needed to carry out the tasks they have been assigned.

This prevents the possibility of information getting into the wrong hands, reduces confusion or misunderstandings among staff, and in the case of a breach through another user's account, significantly limits the area in which the intruder can navigate.

Without these policies and access rules in place, an attacker could potentially gain access to large parts of your infrastructure and make changes or access much more sensitive information and configurations.

I will carry on with the permissions and policies in the next section.

## 5. Permission Implementation

### 5.1 Analysts

Analysts use the information/data in S3 and the database to analyse the infrastructure. By going over that data, they can see where problems are developing, whether a certain setup isn't working as well as it should be and, in turn, suggest possible ways to improve the setup and help the start-up run more productively.

Read-only access allows the Analysts team to access files in S3 and the database to view them, but not change, move or delete files. To analyse all this, they only need read permissions. Files don't have to be changed for them to carry out their work, staying within the principles of least privilege.

AmazonRDSReadOnlyAccess also provides more than just RDS permissions. Having access to CloudWatch and CloudWatch Logs would give valuable information regarding the infrastructure and the application's performance, providing good insight into identifying potential problems.

![Analysts Policies](evidence/03-group-permissions/analysts.png)
![RDS Read Only Permissions](evidence/03-group-permissions/policy-details/rdsreadonlyanalyst.png)
![S3 Read Only Permissions](evidence/03-group-permissions/policy-details/s3readonlyanalyst.png)

### 5.2 Developers

I have given full access to EC2 and S3 for developers because they should have the ability to change infrastructure and test new development ideas. These permissions may vary depending on the environment in which they are working. If certain setups aren't working, then it's the development team that will test and implement new designs to create a better-running application.

CloudWatch read-only access is more than enough for the development team, as it gives them insightful information about how the infrastructure is operating and whether resources are encountering problems. All this information can be viewed here through real-time logging of any resource complications. Giving full access is unnecessary, as it would give them the ability to make changes that fall outside the scope of their work.

![Developer Policies](evidence/03-group-permissions/developer.png)
![EC2 Full Access](evidence/03-group-permissions/policy-details/ec2fullaccessDevs.png)
![CloudWatch Read Only](evidence/03-group-permissions/policy-details/cloudwatch0Devs.png)
![CloudWatch Read Only](evidence/03-group-permissions/policy-details/cloudwatch01Devs.png)

### 5.3 Finance

The Finance team are in control of the costs and budgeting surrounding the start-up. For them to carry out the relevant tasks, they need access to the associated billing and cost information.

**AWSBillingReadOnlyAccess**

This will give them access to view everything related to billing across the infrastructure, where money is being spent and insights into whether changes can be made to save the start-up money.

**AWSBudgetsActionsWithAWSResourceControlAccess**

This gives them the ability to configure budget actions and make changes to budgets after assessing the information regarding costs.

**ViewOnlyAccess**

This gives them much broader viewing access across the infrastructure, including all areas of the application, not just billing. This will be used alongside the billing access to correlate resources with their associated costs.

Together, these permissions give the Finance team the ability to monitor spending, manage budgets and view the wider infrastructure to understand where costs are coming from. They have the access needed to carry out their responsibilities without being given full administrative control over the infrastructure. This follows the principle of least privilege by giving them access relevant to their role.

![Finance Policies](evidence/03-group-permissions/finance.png)
![Billing Read Only](evidence/03-group-permissions/policy-details/billingreadonlyfinance.png)
![Budget Actions](evidence/03-group-permissions/policy-details/budgetactionsfinance.png)

### 5.4 Operations

Operations have been given full access across these four policies as they are the team that keeps the entire infrastructure and application running smoothly. They'll be in charge of monitoring the health and availability, and investigating infrastructure and operational issues.

Unlike the development team, who will be building and testing, Operations need full access to carry out what needs to be done to keep StartupCo's business ticking over. This may include making specific changes to EC2, Database, CloudWatch and SSM settings during this process. Without the ability to have full access to these resources, it may slow down and hinder the smooth running of the business.

**AmazonEC2FullAccess**

This policy gives Operations full access to EC2, EC2 Auto Scaling, ELB and ELB v2, as well as CloudWatch. They need to be able to make changes to these services if things aren't running smoothly and adjustments are required to fix issues.

For example, the configuration settings for the ASG or ELB may not be set up correctly, causing issues such as bottlenecks or overloaded servers. Operations need the ability to adjust these settings to help keep the infrastructure running smoothly.

CloudWatch full access is important because making changes based on CloudWatch reports means the infrastructure may be different. Operations will need to adjust the CloudWatch monitoring to suit the changes made.

**AmazonRDSFullAccess** 

This policy gives Operations full access to RDS, allowing them to make changes to database configurations if the current setup isn't working efficiently. Similar to EC2, they may need to adjust scaling or increase/decrease database capacity to resolve performance issues and keep everything running smoothly.

Performance Insights and CloudWatch provide important background information about database performance. This information can be reviewed and cross-examined to identify potential problems and make appropriate changes. Having these insights available can reduce the time spent trying to identify issues and improve operational efficiency.

Application Auto Scaling can also play a key part in how well the infrastructure runs without relying on constant manual checks and updates. Operations can configure scaling policies based on specific metrics, allowing database capacity to adjust as demand changes. This helps maintain performance while keeping costs down by using only the resources needed and avoiding overprovisioning.

**AmazonSSMFullAccess**

Systems Manager can be used by Operations for remote access to supported resources when changes need to be made. Having full access allows the team to do more than just connect and view resources. They need the ability to run commands, make relevant changes, troubleshoot issues and carry out maintenance when required.

Without full access to SSM, Operations may not have the permissions needed to access and manage resources or carry out the relevant changes required to keep the infrastructure running smoothly.

**CloudWatchFullAccessV2**

This has been covered a lot in EC2/RDS which explains and justifies the reasoning behind why its needed and what its used for.

![Operations Policies](evidence/03-group-permissions/operations.png)
![EC2 Full Access](evidence/03-group-permissions/policy-details/ec2fullaccessops.png)
![RDS Full Access](evidence/03-group-permissions/policy-details/rdsfullaccessops.png)
![SSm Full Access](evidence/03-group-permissions/policy-details/ssmfullaccessops.png)

## 6. Conclusion

This project has addressed the main security weaknesses within StartupCo's AWS environment by introducing individual IAM users, structured groups and permissions based on employee responsibilities.

Root account security, MFA and password policies have also been reviewed to establish stronger access controls and reduce the risk of unauthorised access.

The result is a more organised and secure approach to managing employee access, following the principle of least privilege and providing a foundation that can be expanded as StartupCo grows.

