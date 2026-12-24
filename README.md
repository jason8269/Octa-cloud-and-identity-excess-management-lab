# Okta Cloud Identity & Access Management (IAM) Lab

## Overview
Built and hardened a simulated enterprise Cloud Identity Provider (IdP) environment in **Okta** (`https://okta.com`). In this lab, I configured cloud directory lifecycle management, Role-Based Access Control (RBAC), least-privilege admin delegation, automated attribute-based provisioning, phishing-resistant Multi-Factor Authentication (MFA), and security audit logging—mirroring real-world Tier-1/Tier-2 IAM operations.

* **Platform:** Okta Identity Cloud (Admin Console)
* **Core Focus Areas:** RBAC, Least Privilege, Automated Provisioning, Phishing-Resistant MFA, Threat Prevention & Audit Logging

---

## 1. Cloud Directory & User Lifecycle Management

Provisioned and managed user identities inside **Directory → People**, enforcing initial credential security by placing incoming user **Maria Garcia** into a mandatory password-reset state (`Password expired / one-time password mode`) upon account creation while maintaining active accounts for **Bob Johnson** and **Chris Brown**.

![Okta Directory Users](screenshots/2.png)


## 2. Group Architecture, Automated Rules & Application Provisioning

* **Departmental Grouping & RBAC:** Created structured functional groups (`IT department` and `sales department`) and mapped group-based application entitlements—assigning **Okta Workflows** to `IT department` and assigning **Okta Workflows** plus **Okta Access Certifications** (Identity Governance) to `sales department`.
* **Automated Group Rules:** Configured an attribute-driven Group Rule (`department == "sales"`) to automatically provision users into `sales department` based on profile metadata—and verified Okta's built-in privilege escalation safeguard that blocks automated group rules from targeting administrator-privileged groups (`IT department`).

![Okta Groups and Application Assignments](screenshots/1.png)

---

## 3. Least-Privilege Admin Delegation & Security Posture (`HealthInsight`)

* **Group-Based Admin Delegation:** Followed the **Principle of Least Privilege** by delegating **Application Administrator** and **Help Desk Administrator** roles to the `IT department` group rather than granting full Super Administrator privileges to individual technicians.
* **Network Zone Hardening:** Updated `BlockedIpZone` network rules to restrict unauthorized IP traffic.
* **Security Posture:** Achieved a **78% HealthInsight** security configuration score across the tenant.

![Okta Org Changes and Security Monitoring](screenshots/5.png)

---

## 4. Audit Trail & System Log Verification

Verified every administrative change—including group privilege grants, user profile policy updates, and network zone modifications—inside **Reports → System Log** to confirm full compliance traceability and audit readiness.

![Okta System Audit Log](screenshots/4.png)
![Okta Policy Audit History](screenshots/3.png)

---

## 5. Phishing-Resistant MFA & Authentication Policies

Configured a custom application sign-in policy (**`ENFORCE MFA FOR DASHBOARD ACCESS`**) requiring **phishing-resistant 2-factor authentication** (`Allowed with any 2 factor types`) before users can access the Okta Dashboard.

![Okta MFA Authentication Policy](screenshots/6.png)

---

## 6. Threat Prevention, Bot Protection & Security Notifications

* **Bot & Brute-Force Mitigation:** Configured **reCAPTCHA v2** integration on user sign-up workflows to block automated bot enrollment, alongside **User Enumeration Prevention** and **possession-factor-first** authentication to defend against password-spray attacks.
* **Real-Time Security Alerting:** Enabled automated end-user notification emails for **new sign-ons**, **password changes**, **authenticator enrollments**, and **authenticator resets** so users can immediately report unauthorized account activity.

![Okta reCAPTCHA Bot Protection](screenshots/7.png)

---

## Key IAM & Security Concepts Demonstrated
* **Principle of Least Privilege & Delegated Administration**
* **Role-Based Access Control (RBAC)** & Group-Based App Entitlements
* **Attribute-Based Automated Provisioning (Group Rules)**
* **Phishing-Resistant Multi-Factor Authentication (MFA)**
* **Threat Prevention** (reCAPTCHA v2, User Enumeration Prevention, IP Blocking)
* **Identity Governance & Audit Logging** (Access Certifications & System Logs)
