# Entitlement Management Lab — Finance Reports Read Access

## 🎥 Walkthrough

📺 https://youtu.be/E9BDlNpQWeU

A recorded walkthrough of this lab covering catalog creation, access package configuration, the end-user request experience, approval, and lifecycle expiry.

---

## 📋 Overview

Entitlement Management automates the entire access-request lifecycle:
- Users request access themselves through a portal
- They must justify why they need it
- An approver reviews and decides
- Access is granted automatically if approved
- Access expires after a set time
- Periodic reviews confirm whether access should continue

---

## 🧱 What Was Built

### Step 1 — Created a Catalog

A catalog is a container that holds resources like security groups, applications, and SharePoint sites. Think of it as a library of available resources that can be bundled into access packages.

**Catalog:** Finance-Resources
**Description:** All Finance Resources
**Created by:** jaredhernandez@Google042.onmicrosoft.com
**Created on:** 7/4/2026
**Object ID:** `10231ad5-ba82-4a2c-b121-7fc03a37de59`
**Enabled:** Yes
**Enabled for external users:** No

**Catalog contents:**

| Resource type | Count |
|---|---|
| Groups and Teams | 1 |
| Apps | 2 |
| SharePoint Sites | 1 |
| Microsoft Entra roles | 0 |
| OAuth Applications | 0 |

<img width="975" height="481" alt="Finance-Resources catalog overview" src="https://github.com/user-attachments/assets/97e9a726-40f6-450c-b34c-d61fcbb6caa5" />

---

### Step 2 — Built the Access Package

An access package bundles resources together so users can request everything they need in one step.

**Access Package:** Finance Reports Read Access
**Description:** All Finance data

**Resource roles configured:**

| Resource | Type | Sub Type | Role |
|---|---|---|---|
| Zoom | Application | Application | Basic |
| Finance Reports Read Access | Group and Team | Dynamic | Owner |
| Contoso-HR | SharePoint Site | Site | Contoso-HR Members |
| QuickSign Docs | Application | Application | Default Access |

<img width="975" height="353" alt="Finance Reports Read Access resource roles" src="https://github.com/user-attachments/assets/145079f2-b312-48ef-94ca-9986729cc899" />

---

### Step 3 — Configured the Request Policy

| Setting | Value |
|--------|--------|
| Who can request | All users including guests |
| Require justification | Yes |
| Approval required | Yes |
| Approver | Fernando Huizar |
| Decision window | 7 days |
| Access expires | After 90 days |
| Access reviews | Quarterly |
| If reviewer doesn't respond | Remove access |

---

### Step 4 — User Requested Access

The user (**Alice Chen** — achen@meridianiam.net) logged into the My Access portal at **myaccess.microsoft.com**, found the **Finance Reports Read Access** package and submitted a request with the following justification:

> "I am a new contractor assigned to the Finance team and require access to Finance and HR resources to complete my onboarding tasks and collaborate with the team on the current project."

**Request details:**
- Resources included: Zoom, Finance Reports Read Access, Contoso-HR, +1 more
- Start date: Jul 4, 2026

---

### Step 5 — Approver Reviewed and Approved

The approver received the pending request in their My Access portal under **Approvals**.

**Approval reason:**

> "Verified contractor onboarding request. Business justification confirmed. Granting 90-day access to Finance and HR resources per onboarding policy."

---

### Step 6 — Access Granted and Tracked

After approval, access was delivered automatically with no manual IT intervention.

The assignment shows:
- The user
- The policy used
- Delivery status
- Expiration date

<img width="1880" height="798" alt="Access assignment tracking" src="https://github.com/user-attachments/assets/2e4bf1c6-9200-4efe-b2c8-5ced91f83105" />

---

## 🔐 Key IAM Concepts Demonstrated

### Self-Service Access Governance
Users request their own access through a portal instead of emailing IT. Every request is tracked, justified, and audited.

### Least Privilege
Access is scoped to exactly what the user needs, granted only for the time they need it, and removed automatically when it expires.

### Approval Workflows
No access is granted without a human reviewing the justification and making a deliberate decision.

### Automated Lifecycle Management
Access expires automatically. Quarterly reviews ensure access is still needed before it auto-renews.

### Zero Trust
No user is assumed to need persistent access. Every access grant is time-limited and periodically recertified.

---

## 🛠 Tools Used

- Microsoft Entra ID Premium P2
- Identity Governance — Entitlement Management
- My Access Portal (myaccess.microsoft.com)
- Access Packages
- Catalogs
- Access Reviews
