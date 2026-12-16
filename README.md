# Microsoft-entra-ID-iam-labs
Hands-on Microsoft Entra ID Identity &amp; Access Management (IAM) labs: RBAC, MFA, SAML 2.0 SSO, JML Lifecycle, and Troubleshooting
## Task 1: User Provisioning & Identity Directory Setup
Configured enterprise user accounts in Microsoft Entra ID with standardized naming conventions, job titles, and departmental attributes. Establishing clean identity attributes forms the foundation for Role-Based Access Control (RBAC), least-privilege enforcement, and Joiner-Mover-Leaver (JML) lifecycle management.

![Entra ID User Provisioning 1](IDENTITY%20ACCESS%20-page2-image1.png)

![Entra ID User Provisioning 2](IDENTITY%20ACCESS%20-page3-image1.png)
---
## Task 2: Security Groups & Departmental Access Segmentation
Created role-aligned and departmental Security Groups in Microsoft Entra ID (SG-Finance-Users, SG-HR-Users, SG-IT-Helpdesk, SG-Operations-Users, SG-Sales-Users, and SG-Tier1-Helpdesk-Admins) using assigned membership. Grouping identities by department and administrative tier enables scalable Role-Based Access Control (RBAC), least-privilege delegation, and auditable access governance.

![Entra ID Security Groups](IDENTITY%20ACCESS%20-page4-image1.png)
---
## Task 3: Role-Based Access Control (RBAC) & Least Privilege
Assigned the built-in *Helpdesk Administrator* directory role to user *Thabo Ndlovu* in Microsoft Entra ID (Direct assignment at the Directory / Organization scope). Delegating targeted password-reset privileges instead of granting broad administrative access enforces the principle of least privilege and keeps administrative actions auditable.

![Entra ID Assigned Roles](IDENTITY%20ACCESS%20-page5-image1.png)
