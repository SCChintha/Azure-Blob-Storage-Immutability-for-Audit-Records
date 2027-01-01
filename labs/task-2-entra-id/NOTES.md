# Task 2 Notes — Microsoft Entra ID Identities & Tenant Constraints

This lab covers user creation, assigned/dynamic security groups, tenant creation, and external (B2B) guest invitations in Microsoft Entra ID (see [AZ-104_Task2.docx](AZ-104_Task2.docx) and [AZ-104_SESSION2.pptx](AZ-104_SESSION2.pptx)).

## Environment Context

- **Tenant:** K L University (`kluniversityin.onmicrosoft.com`)
- **Tenant ID:** `808cc83e-a546-47e7-a03f-73a1ebba24f3`
- **License Observed:** Microsoft Entra ID Basic for EDU

## Constraints Encountered

### 1. Creating New Users (Task 2.1)

- The **Create new user** option was disabled in the university tenant.
- Creating internal Entra ID users (such as `az104-user1@kluniversityin.onmicrosoft.com`) requires at least the **User Administrator** or **Global Administrator** role.
- Because the lab ran under a student account in the managed K L University directory rather than a personal lab tenant, user creation could not be completed directly without administrator access.

### 2. Assigned & Dynamic Groups (Task 2.2)

- **Assigned Group (`AZ104-Assigned-Group`):** Expects `az104-user1` from Task 2.1 as a member, which was unavailable due to the user-creation restriction above.
- **Dynamic Membership Group (`user.jobTitle == "Student"`):** Requires **Microsoft Entra ID P1 or P2** licensing, which is not guaranteed on Microsoft Entra ID Basic for EDU.
- No existing university directory users or groups were modified.

## Evidence

Screenshots captured during the Task 2 exploration are stored in [`screenshots/`](screenshots/).
