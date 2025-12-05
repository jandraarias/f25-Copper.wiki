
# User Authentication

**Author:** Balemual Ymamu  

## Overview
The User Authentication workflows describe how travelers and business users securely access the Itiner-Ease platform.  
These workflows cover logging in, logging out, handling incorrect credentials, and maintaining secure sessions so that only authorized users can view dashboards and manage their data.


## 1. Login Workflow

### Goal
Allow a registered user to securely access their account using email and password.

### Workflow Steps
1. User selects **“Login”** from the navigation or landing page.
2. System displays the login form with:
   - Email field  
   - Password field  
   - “Remember me” checkbox (optional)  
   - Links to **“Forgot Password?”** and **“Create Account”**
3. User enters email and password, then clicks **“Login.”**
4. System validates:
   - Required fields are not empty  
   - Email is in a valid format
5. System checks the credentials against stored user records.
6. If credentials are valid:
   - System creates a secure session for the user  
   - User is redirected to the appropriate dashboard (Traveler or Business)
7. If credentials are invalid:
   - System displays an error message:  
     “Incorrect email or password. Please try again.”
   - Login form remains available for retry


## 2. Logout Workflow

### Goal
Allow a user to safely end their session so others cannot access their account on a shared device.

### Workflow Steps
1. User clicks the **“Logout”** option from the top navigation or account menu.
2. System clears the user’s session and any temporary authentication tokens.
3. System redirects the user to the public landing page or login screen.
4. User can no longer access protected pages unless they log in again.


## 3. Session & Timeout Management

### Goal
Keep accounts secure by managing active sessions and automatically logging users out after inactivity.

### Workflow Steps
1. When a user logs in successfully, the system creates a session with:
   - User ID  
   - Role (Traveler, Business, Admin)  
   - Session start time
2. While the user is active, the system continues to refresh the session.
3. If there is no activity for a set time (for example, 20–30 minutes):
   - The session expires  
   - System requires the user to log in again
4. When a user tries to access a protected page after timeout:
   - System redirects them to the **Login** page  
   - Displays a message such as:  
     “Your session has expired. Please log in again.”


## 4. Failed Login & Account Lockout (Conceptual)

### Goal
Protect user accounts from repeated guessing attempts.

### Workflow Steps
1. Each time a user enters an incorrect password, the system records a **failed attempt**.
2. After several failed attempts in a row (for example, 5):
   - System may show a warning:  
     “Multiple failed attempts detected. Please double-check your information.”
   - In a full implementation, the system could temporarily lock the account or require additional verification.
3. User can still use **“Forgot Password?”** to reset credentials if they cannot remember their password.


## 5. Access Control for Protected Pages

### Goal
Ensure that only authenticated users can view or modify sensitive information such as itineraries, profiles, and business dashboards.

### Workflow Steps
1. User navigates to a protected page (Traveler Dashboard, Itinerary, Business Dashboard, etc.).
2. System checks for a valid session:
   - If session is valid → page loads normally  
   - If session is missing or expired → user is redirected to **Login**
3. After successful login, the user is returned to:
   - The page they originally requested  
   - Or their main dashboard if no specific page was requested


## 6. Basic Security Considerations (Prototype Level)

> These steps are described at a conceptual level for the prototype.

- Passwords are stored using secure hashing (conceptually; actual storage depends on implementation).  
- Login forms are protected from obvious errors (required fields, basic validation).  
- Session IDs are not shown in URLs, reducing the risk of copying/sharing links.  
- Users are encouraged to log out when using shared or public devices.


## 7. Summary

The User Authentication workflows ensure that:
- Only registered users can access personalized features.  
- Users can safely log in and log out across devices.  
- Sessions are managed to balance convenience and security.  

These flows support all other processes in Itiner-Ease, including traveler dashboards, business dashboards, rewards, and account management.