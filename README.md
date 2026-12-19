# auth0-sso-mfa-lab
Configured Single Sign-On (SSO) application settings and enforced One-Time Password (TOTP) Multi-Factor Authentication (MFA) in an Auth0 cloud tenant.
# Auth0 SSO & MFA Authentication Lab

## Objective
Configured **Multi-Factor Authentication (MFA)** enforcement and **Single Sign-On (SSO)** application settings inside a live **Auth0** cloud tenant (`navkirat-iam-lab`). This project complements my earlier User Access Review (UAR) and Joiner-Mover-Leaver (JML) labs by securing the **authentication layer** against credential theft and unauthorized access.

---

## 1. MFA Policy Configuration
* **Action:** Enabled **One-time Password (TOTP)** (compatible with Google Authenticator / Authy) under **Security → Multi-factor Auth**.
* **Policy Enforcement:** Set **Require Multi-factor Auth** to **Always**, and enabled **Allow Users to Skip MFA on Trusted Browsers** to balance security with user experience.
* **Risk Mitigated:** Protects against credential stuffing, phishing, and compromised passwords by requiring a second verification factor at sign-in.

![MFA Policy Configuration]<img width="1900" height="4064" alt="auth project ss 1" src="https://github.com/user-attachments/assets/c5a3c638-c54e-4f5a-b3d3-0c6136f847e9" />


---

## 2. Application Registration for SSO
* **Action:** Registered **`Acme-Demo-Portal`** as a Regular Web Application in Auth0, configured its application URIs/callback endpoints, and prepared it for OAuth 2.0 / OIDC-based Single Sign-On.
* **Security Note:** The **Client Secret** has been intentionally redacted/cropped from public screenshots to follow secret-management best practices.

![SSO Application Configuration]<img width="1900" height="8628" alt="auth project ss 2" src="https://github.com/user-attachments/assets/1157d327-561f-4692-b0c0-4eba5e5280f8" />


---

## 3. MFA Enrollment Verification
* **Action:** Tested the live Universal Login flow and verified that Auth0 immediately triggers the **"Secure Your Account"** QR code enrollment screen for One-time Password MFA before granting access.
* **Troubleshooting / Lesson Learned:** Initially tested with a previously offboarded/blocked user (`priya.verma@acdemo.com` from Project 2), which reinforced the importance of separating active test identities from deprovisioned accounts during QA.

![MFA Enrollment Prompt]<img width="1900" height="1086" alt="auth project ss 3" src="https://github.com/user-attachments/assets/042ac5b0-4d28-4ded-8d9d-eb2807cfcad9" />


---

## Key IAM Concepts Demonstrated
* Multi-Factor Authentication (MFA / TOTP) Enforcement
* Single Sign-On (SSO) Application Registration (OIDC / OAuth 2.0)
* Universal Login & Trusted Browser Policies
* Secret Management Hygiene (Redacting Client Secrets)
* End-to-End Authentication Testing & Troubleshooting
