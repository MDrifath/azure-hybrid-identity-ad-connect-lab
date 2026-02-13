# azure-hybrid-identity-ad-connect-lab
Implemented hybrid identity by synchronizing on-premises Active Directory users, groups, and computers to Microsoft Entra ID using Azure AD Connect.

# Hybrid Identity Implementation using Azure AD Connect

## 📌 Project Overview

This project demonstrates the implementation of a hybrid identity
environment by synchronizing on-premises Active Directory with
Microsoft Entra ID using Azure AD Connect.

The objective of this lab was to configure directory synchronization
and validate that users and groups created on-premises are successfully
replicated to the cloud environment.

---

## 🧠 Architecture

- Windows Server configured as Domain Controller
- Active Directory Domain Services (AD DS)
- Azure AD Connect configured for synchronization
- Microsoft Entra ID (Azure Active Directory)

The synchronization method used: Password Hash Synchronization (PHS).

---

## 🔄 On-Premises vs Cloud Identity – Key Differences

| Category | On-Premises AD | Microsoft Entra ID (Cloud) |
|-----------|----------------|-----------------------------|
| **Service Type** | Local directory service running on Windows Server | Cloud-based identity and access management service |
| **Authentication** | Kerberos / NTLM | Modern authentication (OAuth, SAML, OpenID Connect) |
| **Infrastructure** | Requires physical/virtual servers and maintenance | Fully managed by Microsoft |
| **Structure** | Uses Organizational Units (OUs), domains, forests | Uses tenants and cloud-based directory objects |
| **Primary Use** | Internal enterprise networks, domain-joined systems | Cloud applications, SaaS, Microsoft 365, Azure services |
| **Device Management** | Domain-joined computers | Azure AD joined / registered devices |
| **Access Scope** | Corporate internal resources | Cloud and web-based resources |

---

## 🔧 Implementation Summary

1. Configured Active Directory Domain Services on-premises
2. Created test users and security groups
3. Installed and configured Azure AD Connect
4. Enabled Password Hash Synchronization
5. Initiated synchronization cycle
6. Verified objects in Microsoft Entra ID

---

## ❌ Issue Encountered

Initial verification required validation of synchronization status
to ensure identity objects were replicated correctly to the cloud.

---

## ✅ Verification & Outcome

- On-premises users and groups successfully synchronized
- Cloud identities show Source: Windows Server AD
- Synchronization completed without errors
- Hybrid identity environment functioning as expected

Screenshots included:
- On-premises users and groups
- Cloud-synchronized users and groups

---

## 📘 Key Learnings

- Understanding hybrid identity architecture
- Difference between traditional directory services and cloud identity
- Synchronization mechanisms using Azure AD Connect
- Identity source authority concepts
- Real-world enterprise identity integration

---

## 🎯 Conclusion

This project demonstrates practical implementation of a hybrid
identity model, bridging traditional on-premises Active Directory
with modern cloud-based identity management in Microsoft Entra ID.

