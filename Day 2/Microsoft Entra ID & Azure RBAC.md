# Day 2 – Microsoft Entra ID & Azure RBAC

## 1. What is Microsoft Entra ID?

**Microsoft Entra ID** (formerly Azure Active Directory) is Microsoft's cloud-based Identity and Access Management (IAM) service.

Its primary responsibilities are:
- Managing identities.
- Controlling access to applications and resources.
- Providing authentication and identity management.
- Enabling secure access to organizational resources.

### Types of identities managed by Microsoft Entra ID

| Identity | Description |
|---|---|
| Users | Employees, administrators, and other individuals. |
| Groups | Collections of users used to manage access collectively. |
| Devices | Registered or joined devices. |
| Applications | Applications registered in Microsoft Entra ID. |
| Service Principals | Identities representing applications in a particular tenant. |

---

## 2. What is a Tenant?

A **Microsoft Entra Tenant** is a dedicated instance of Microsoft Entra ID that represents an organization.

It contains the organization's:
- Users
- Groups
- Applications
- Devices
- Identity configurations

When you create an Azure subscription, it is associated with a Microsoft Entra tenant.

**Important:** An Azure subscription is used to organize and manage Azure resources and billing, whereas a Microsoft Entra tenant manages identities and authentication.

---

## 3. Azure Role-Based Access Control (RBAC)

**RBAC stands for Role-Based Access Control.**

Azure RBAC is Azure's authorization system that allows administrators to assign permissions to users, groups, service principals, and managed identities.

It determines:
- Who can access a resource?
- What actions can they perform?
- At what scope can they perform those actions?

### 3.1 Built-in Azure RBAC Roles

| Role | Permissions |
|---|---|
| Owner | Full resource management access, including the ability to assign Azure RBAC roles. |
| Contributor | Can create, modify, and delete resources but cannot assign Azure RBAC roles. |
| Reader | Can view resources but cannot make changes to them. |
| User Access Administrator | Can manage access to Azure resources by assigning roles within its granted scope. |

### 3.2 Four Main Azure RBAC Scopes

Azure RBAC permissions can be assigned at four different scopes.

| Scope | Description |
|---|---|
| Management Group | Permissions can apply across subscriptions within the management group. |
| Subscription | Permissions apply across the subscription and its child resources. |
| Resource Group | Permissions apply to resources within that resource group. |
| Resource | Permissions apply to one specific resource. |

### 3.3 Three Components of an RBAC Role Assignment

Every Azure RBAC role assignment consists of three main components.

**1. Security Principal – Who receives access?**

Examples:
- Rahul
- IT-Team
- Application

**2. Role Definition – What permissions are granted?**

Examples:
- Reader
- Contributor
- Owner

**3. Scope – Where do permissions apply?**

Examples:
- Subscription
- Resource Group
- Resource

**Remember:**

`Security Principal + Role Definition + Scope = RBAC Role Assignment`

---

# 4. Azure RBAC Practical – Assign Reader Role to a Security Group

## Objective

Create a security group in Microsoft Entra ID and assign the **Reader** role to that group at the Resource Group scope.

### Step 1: Create an Entra ID Security Group

1. Open Microsoft Entra ID in Azure Portal.
2. Navigate to **Groups**.
3. Select **All groups**.
4. Click **New group**.
5. Configure the following settings:

| Setting | Value |
|---|---|
| Group type | Security |
| Group name | GG_Azure_Readers |
| Group description | Group for Azure read-only access |
| Membership type | Assigned |
| Owners | Leave default |
| Members | Leave empty for now |

6. Click Create.

### Step 2: Create a Dedicated Resource Group

1. Search for **Resource groups** in Azure Portal.
2. Click Create.
3. Select your active subscription.
4. Enter the following details:

| Setting | Value |
|---|---|
| Resource group name | RG-Identity-Lab |
| Region | Central India (or another available region) |

5. Click Review + Create.
6. Click Create.

### Step 3: Assign the Reader Role

1. Open **Resource groups**.
2. Select `RG-Identity-Lab`.
3. Navigate to **Access control (IAM)**.
4. Click **Add → Add role assignment**.
5. Under Job function roles, search for and select **Reader**.
6. Click Next.
7. Under Members:
   - Assign access to: User, group, or service principal.
   - Click Select members.
   - Search for `GG_Azure_Readers`.
   - Select the group.
8. Click Review + assign.
9. Click Review + assign again to confirm.

### Step 4: Add a Member to the Security Group

1. Open Microsoft Entra ID.
2. Navigate to **Groups → All groups**.
3. Open `GG_Azure_Readers`.
4. Select Members.
5. Click Add members.
6. Search for your own user account.
7. Select your account and click Select.

### Expected Result
![alt text](image.png)
The user added to `GG_Azure_Readers` should receive Reader permissions on `RG-Identity-Lab` through group membership.

---

# 5. Effective Access and Permission Inheritance

Azure RBAC supports permission inheritance through its resource hierarchy.

### How Permission Inheritance Works

Consider the following Azure resource hierarchy:

```text
Management Group
       |
       └── Subscription
               |
               ├── Resource Group 1
               |       |
               |       ├── Virtual Machine
               |       └── Storage Account
               |
               └── Resource Group 2
                       |
                       ├── Virtual Machine
                       └── Virtual Network
```

### Scenario 1: Assign Reader at Subscription Scope

If you assign the Reader role at the Subscription scope:

- The permission applies to the subscription.
- It is inherited by Resource Group 1.
- It is inherited by Resource Group 2.
- It applies to the resources inside those resource groups.

### Scenario 2: Assign Reader at Resource Group Scope

If you assign the Reader role only to `RG-Identity-Lab`:

- The permission applies to that resource group.
- It is inherited by resources inside that resource group.
- It does not automatically apply to other resource groups.

**Key takeaway:** Permissions assigned at a parent scope are inherited by child scopes. Permissions assigned at a child scope do not flow upward or sideways.

---

# 6. Service Principals and Managed Identities

## Why Do Applications Need Their Own Identity?

Consider this scenario:

You have an Azure Virtual Machine running an application. The application needs to access an Azure Storage Account.

Should you store your personal username and password inside the application?

**No.**

Applications should use their own identities instead of relying on personal user credentials.

There are two important concepts:

## 6.1 Service Principal

A **Service Principal** is an identity representing an application in a particular Microsoft Entra tenant.

### Example: Backup Automation Application

Suppose your company creates an application called `BackupAutomation`.

It needs permission to access Azure Storage.

You can:

1. Register the application in Microsoft Entra ID.
2. Obtain its Service Principal in the tenant.
3. Assign it the appropriate permissions.
4. Allow it to authenticate and access authorized resources.

The Service Principal acts as the application's identity when accessing authorized resources.

## 6.2 Managed Identity

A **Managed Identity** is an identity managed by Azure for an Azure resource.

Examples of Azure resources that support Managed Identities:

- Azure Virtual Machines
- Azure App Service
- Azure Functions

### Example: VM Accessing Azure Storage

Suppose:
- You have an Azure VM.
- An application is running inside that VM.
- The application needs to access an Azure Storage Account.

Instead of storing credentials inside the application:

1. Enable a Managed Identity on the VM.
2. Assign the required permissions to that identity on the Storage Account.
3. Configure the application to authenticate using the Managed Identity.
4. Azure handles the identity's credentials.

### Benefits of Managed Identity

- No need to store application secrets in code.
- Azure manages the identity credentials.
- Reduces the risk of credential leakage.
- Provides a secure way for Azure resources to access other Azure resources.

### Service Principal vs Managed Identity

| Feature | Service Principal | Managed Identity |
|---|---|---|
| Identity represents | An application | An Azure resource or workload |
| Credential management | Application or administrator manages credentials | Azure manages credentials |
| Secret storage | May require secrets or certificates | No application-managed secret required |
| Common use case | Automation scripts and external applications | Azure VM accessing Azure Storage |

---

# 7. Day 2 – Key Learnings

By completing Day 2, I learned:

- What Microsoft Entra ID is and why it is important.
- The difference between an Azure subscription and an Entra tenant.
- What Azure RBAC is and how authorization works.
- The four Azure RBAC scopes.
- The three components of an RBAC role assignment.
- The difference between Owner, Contributor, Reader, and User Access Administrator.
- How permission inheritance works in Azure.
- How to create an Entra ID security group.
- How to assign the Reader role to a security group.
- The purpose of Service Principals and Managed Identities.
- Why applications should not use personal credentials to access Azure resources.

## Practical Completed

- [x] Created an Entra ID security group.
- [x] Created a dedicated Resource Group.
- [x] Assigned the Reader role to the security group.
- [x] Added a user to the security group.
- [x] Learned about RBAC scope and permission inheritance.
- [x] Studied Service Principals and Managed Identities.

---

## Important Concepts to Remember

| Concept | Remember |
|---|---|
| Microsoft Entra ID | Identity and Access Management |
| Azure RBAC | Authorization |
| Tenant | Identity boundary for an organization |
| Security Principal | Who receives access |
| Role Definition | What permissions are granted |
| Scope | Where permissions apply |
| Service Principal | Application identity |
| Managed Identity | Azure-managed identity for a workload |
| Permission Inheritance | Parent-scope permissions flow down to child scopes |
