Authors: William Mbandi

# Overview

Account Management Workflows describe how Itiner-Ease users (Travelers, Local Experts, and Businesses) view and update their account details, securely change passwords, and delete accounts when allowed. These workflows enforce validation (ex: unique email) and role-based authorization.  

## 1. Accessing Account Management

### Goal
Allow any authenticated user to reach the Account Management area and modify eligible account fields.

Workflow Steps
1. User logs in successfully using email + password.  
2. User navigates to “Account Management” from their dashboard/menu.
3. System loads the Account Management page.
4. System ensures the user is authorized to perform actions fitting their role. 

## 2. Updating Basic Account Information (Name / Phone / DOB / Bio / Email)

### Goal
Allow users to update standard profile fields and keep their account information current.

Workflow Steps
1. User opens Account Management.
2. System displays editable fields including:
* Name
* Email
* Phone Number
* Date of Birth
* Profile information (bio)
3. User edits one or more fields and selects “Save.”
4. System validates updates (format/required fields and any security rules).
5. If user changed email:
* System prevents changing email to an email that already exists in the system for another user.  
* System persists the changes and refreshes the user’s profile.

## 3. Changing Password (with Current Password Confirmation)

### Goal
Allow users to change their password securely by confirming their current password first.

Workflow Steps
1. User opens Account Management and selects “Change Password.”
2. System prompts for:
* Current password
* New password
* Confirm new password
3. System requires the user to confirm their current password before changing to a new password.  
4. System validates the new password meets security requirements (ex: minimum length).  
5. If validations pass:
* System updates the stored password and confirms success to the user.

## 4. Deleting an Account (Non-Admin Users Only)

### Goal
Allow users (except admins) to delete their accounts while preventing unauthorized deletion.

Workflow Steps
1. User opens Account Management and selects “Delete Account.”
2. System displays a confirmation prompt (and may request password confirmation).
3. System checks role permissions:
* System allows users, except admins, to delete their accounts.  
4. If the user is authorized and confirms:
* System deletes (or deactivates) the account and ends the session.
* System redirects the user to the login/landing page.

## 5. Role-Based Authorization Safeguards

### Goal
Ensure users can only access actions appropriate for their role (Traveler / Local Expert / Business).

Workflow Steps
1. User attempts an Account Management action (update fields, change password, delete account).
2. System verifies the action is permitted for the user’s role.
3. System blocks unauthorized actions and displays an informative message.

Summary
1. Account Management enables users to:
* Update account information (name, email, phone, DOB, bio)
* Change passwords securely (requires current password confirmation)  
* Delete accounts when permitted (not admins) 
* Maintain system integrity via unique email enforcement and role-based authorization 