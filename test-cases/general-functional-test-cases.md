# General Functional Test Cases

These test cases represent **core functional behaviours expected in a production implementation of Kairos**.
However, the available demo environment is a **front-end prototype only**:

https://kairos-hackathon2025.lovable.app/

Because the demo does **not include backend services, authentication, or persistent data**, some test cases cannot be executed and are therefore marked as:

**Blocked – Backend functionality not implemented**

This reflects realistic QA practice where test execution depends on system availability.

---

# TC-GF-001: User Login with Valid Credentials

**Test Case ID:** TC-GF-001  
**Module:** Authentication  
**Test Case Title:** Verify user can log in with valid credentials  
**Test Type:** Functional  
**Priority:** High  
**Status:** Blocked – Authentication not implemented in demo environment

### Preconditions
- User account exists
- User is on login page

### Test Steps
1. Enter valid username
2. Enter valid password
3. Click Login

### Expected Result
- User is logged in successfully
- User is redirected to dashboard/home page

---

# TC-GF-002: User Login with Invalid Credentials

**Test Case ID:** TC-GF-002  
**Module:** Authentication  
**Test Case Title:** Verify error message is shown for invalid login credentials  
**Status:** Blocked – Authentication not implemented in demo environment

### Preconditions
- User is on login page

### Test Steps
1. Enter invalid username or password
2. Click Login

### Expected Result
- Login is rejected
- Clear error message is displayed
- User remains on login page

---

# TC-GF-003: User Performs Primary Action After Login

**Test Case ID:** TC-GF-003  
**Module:** Core Functionality  
**Test Case Title:** Verify user can perform a primary action after login  
**Status:** Blocked – Core system functionality not implemented

### Preconditions
- User is logged in
- User history and profile is uploaded and active

### Test Steps
1. Navigate to main dashboard
2. Perform a primary action (e.g. view data, download data, trigger action)

### Expected Result
- Action completes successfully
- Confirmation or result is displayed

---

# TC-GF-004: User Performs Multiple Actions in One Session

**Test Case ID:** TC-GF-004  
**Module:** User Workflow  
**Test Case Title:** Verify user can perform multiple actions sequentially  
**Status:** Blocked – Core system functionality not implemented

### Preconditions
- User account exists
- Actions are available for role type being tested

### Test Steps
1. Log in
2. Perform Action A
3. Perform Action B
4. Perform Action C

### Expected Result
- All actions execute successfully
- No unexpected logout or errors

---

# TC-GF-005: User Navigates Between Pages

**Test Case ID:** TC-GF-005  
**Module:** Navigation  
**Test Case Title:** Verify user can navigate between pages using menu links  
**Status:** Executable in demo environment

### Preconditions
- User has access to the application interface

### Test Steps
1. Open the Kairos demo site
2. Click menu option A
3. Click menu option B
4. Click menu option C

### Expected Result
- Correct pages load
- Page content matches selected menu option
- Navigation occurs without UI errors

---

# TC-GF-006: User Logout

**Test Case ID:** TC-GF-006  
**Module:** Authentication  
**Test Case Title:** Verify user can log out successfully  
**Status:** Blocked – Authentication system not implemented

### Preconditions
- User is logged in

### Test Steps
1. Click Logout

### Expected Result
- User is logged out
- Login page is displayed

---

# TC-GF-007: Access Restricted Page After Logout

**Test Case ID:** TC-GF-007  
**Module:** Security  
**Test Case Title:** Verify logged-out user cannot access restricted pages  
**Status:** Blocked – Authentication and access control not implemented

### Preconditions
- User account exists

### Test Steps
1. Log in
2. Log out
3. Use browser back button or direct URL to access dashboard

### Expected Result
- Access is denied
- User is redirected to login page
- Login password field is empty

---

# TC-GF-008: Data Download Validation

**Test Case ID:** TC-GF-008  
**Module:** Action Validation  
**Test Case Title:** Verify that chosen data is downloaded successfully in the correct format  
**Status:** Blocked – Data generation and download functionality not implemented

### Preconditions
- User account exists
- User data exists
- Action is available for role type being tested

### Test Steps
1. Navigate to data
2. Click Download button

### Expected Result
- Download confirmation message is displayed
- Data appears on device
- Data is in the correct format
- Data is correct

---

# TC-GF-009: Session Timeout Handling

**Test Case ID:** TC-GF-009  
**Module:** Session Management  
**Test Case Title:** Verify user session expires after inactivity  
**Status:** Blocked – Session management not implemented

### Test Steps
1. Log in
2. Remain inactive for configured timeout period
3. Attempt to perform an action

### Expected Result
- Timeout message is displayed
- User is logged out
- Login page is displayed

---

# TC-GF-010: Error Handling on Invalid Action

**Test Case ID:** TC-GF-010  
**Module:** Error Handling  
**Test Case Title:** Verify system displays friendly error message for invalid action  
**Status:** Partially Executable (UI validation only)

### Test Steps
1. Navigate through the interface
2. Attempt an unsupported or unavailable action

### Expected Result
- Relevant error or validation message is displayed
- Application remains stable
- Application does not crash
