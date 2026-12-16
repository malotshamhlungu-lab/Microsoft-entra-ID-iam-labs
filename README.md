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
## Task 3: Enforcing Least Privilege with Admin Roles (RBAC)
Delegated password-reset capability to IT Helpdesk user Thabo Ndlovu (Thabo.Ndlovu) by assigning the built-in Helpdesk Administrator role in Microsoft Entra ID without granting full administrative control. After completing MFA sign-in in a separate session, verified password reset access on Sarah Finance and confirmed group management actions (such as viewing members in SG-Sales-Users: Amahle Nkosi and Tshepo Mabena) remained appropriately scoped under the Principle of Least Privilege (PoLP).

![Entra ID Helpdesk Administrator Role Assignment](IDENTITY%20ACCESS%20-page5-image1.png)

![Entra ID Password Reset Verification](IDENTITY%20ACCESS%20-page5-image2.png)

![Entra ID Group Membership Scope Check](IDENTITY%20ACCESS%20-page6-image1.png)
---

## Task 4: Baseline Multi-Factor Authentication (MFA) & Identity Protection
Hardened tenant-wide sign-in security across all 10 directory user accounts and administrative roles in Microsoft Entra ID without requiring Entra ID P1/P2 Conditional Access licensing. Enabled Security defaults (Default Directory | Properties) and configured baseline authentication method policies (Microsoft Authenticator, Email OTP, and Temporary Access Pass) to enforce MFA registration, block legacy authentication protocols, and protect identities against credential stuffing, password spray, and legacy protocol attacks.

![Entra ID Security Defaults Enabled](IDENTITY%20ACCESS%20-page7-image1.png)
---

## Task 5: Enterprise Application Integration & SAML Single Sign-On (SSO)
Onboarded a non-gallery enterprise application (Company HR Portal (SAML)) into Microsoft Entra ID and configured SAML 2.0 single sign-on using Entity ID https://hrportal.malotshamhlungu.local, Reply URL https://hrportal.malotshamhlungu.local/saml/acs, and user attribute claims (user.givenname and user.surname). Scoped direct user access strictly to HR personnel (Kabelo Mokoena and Naledi Molefe) and IT administration (Thabo Ndlovu) to eliminate separate application passwords, centralize identity governance, and block unauthorized departments from HR systems.

![Entra ID Company HR Portal SAML Configuration](IDENTITY%20ACCESS%20-page8-image1.png)

![Entra ID Company HR Portal Scoped User Assignments](IDENTITY%20ACCESS%20-page8-image2.png)
---

## Task 6: Joiner-Mover-Leaver (JML) Identity Lifecycle & Audit Verification
Executed complete Joiner, Mover, and Leaver identity lifecycle scenarios in Microsoft Entra ID and verified directory activity in Entra ID Audit logs. Provisioned new starter Lindiwe Mthembu (Lindiwe.Mthembu@malotshamhlungugmail.onmicrosoft.com) into SG-Sales-Users, reassigned Tshepo Mabena from Sales to HR (SG-HR-Users with SG-Sales-Users removed, comparing before and after states), and offboarded Bongani Sithole (Bongani.Sithole@malotshamhlungugmail.onmicrosoft.com) by disabling sign-in, revoking active refresh tokens, and removing group memberships. Checked Entra ID Audit logs to confirm group changes, user updates, token revocation, and account disablement were recorded for privilege-creep prevention and compliance traceability.

![Entra ID Joiner Provisioning - Lindiwe Mthembu](IDENTITY%20ACCESS%20-page10-image1.png)

![Entra ID Mover Before Transfer - Tshepo Mabena in Sales](IDENTITY%20ACCESS%20-page3-image1.png)

![Entra ID Mover After Transfer - Tshepo Mabena in SG-HR-Users](IDENTITY%20ACCESS%20-page10-image2.png)

![Entra ID Leaver Account Offboarding - Bongani Sithole](IDENTITY%20ACCESS%20-page11-image1.png)

![Entra ID Directory Audit Logs Verification](IDENTITY%20ACCESS%20-page11-image2.png)
