**_General Functional Test Cases_**

**TC-GF-001: User Login with Valid Credentials**
**Test Case ID:** TC-GF-001
**Module:** Authentication
**Test Case Title:** Verify user can log in with valid credentials
**Test Type:** Functional
**Priority:** High

**Preconditions:**
- User account exists
- User is on login page

**Test Steps:**
1. Enter valid username
2. Enter valid password
3. Click Login

**Expected Result:**
- User is logged in successfully
- User is redirected to dashboard/home page


**TC-GF-002: User Login with Invalid Credentials**
**Test Case ID:** TC-GF-002
**Module:** Authentication
**Test Case Title:** Verify error message is shown for invalid login credentials

**Preconditions:**
- User is on login page

**Test Steps:** 
1. Enter invalid username or password
2. Click Login

**Expected Result:**
- Login is rejected
- Clear error message is displayed
- User remains on login page


**TC-GF-003: User Performs Primary Action After Login**
**Test Case ID:** TC-GF-003
**Module:** Core Functionality
**Test Case Title:** Verify user can perform a primary action after login

**Preconditions:**
- User is logged in
- User history and profile is uploaded and active

**Test Steps:**
1. Navigate to main dashboard
2. Perform a primary action (e.g. view data, download data, trigger action)

**Expected Result:**
- Action completes successfully
- Confirmation or result is displayed


**TC-GF-004: User Performs Multiple Actions in One Session**
**Test Case ID:** TC-GF-004
**Module:** User Workflow
**Test Case Title:** Verify user can perform multiple actions sequentially

**Preconditions:**
- User account exists
- Actions are available for role type being tested

**Test Steps:**
1. Log in
2. Perform Action A
3. Perform Action B
4. Perform Action C

**Expected Result:**
- All actions execute successfully
- No unexpected logout or errors


**TC-GF-005: User Navigates Between Pages**
**Test Case ID:** TC-GF-005
**Module:** Navigation
**Test Case Title:** Verify user can navigate between pages using menu links

**Preconditions:**
- User account exists

**Test Steps:**
1. Log in
2. Click menu option A
3. Click menu option B
4. Click menu option C

**Expected Result:** 
- Correct pages load
- Page content matches selected menu option


**TC-GF-006: User Logout**
**Test Case ID:** TC-GF-006
**Module:** Authentication
**Test Case Title:** Verify user can log out successfully

**Preconditions:**
- User is logged in

**Test Steps:**
1. Click Logout

**Expected Result:**
- User is logged out
- Login page is displayed


**TC-GF-007: Access Restricted Page After Logout**
**Test Case ID:** TC-GF-007
**Module:** Security
**Test Case Title:** Verify logged‑out user cannot access restricted pages

**Preconditions:**
- User account exists

**Test Steps:**
1. Log in
2. Log out
3. Use browser back button or direct URL to access dashboard

**Expected Result:**
- Access is denied
- User is redirected to login page
- Login password field is empty


**TC-GF-008: Data Download Validation**
**Test Case ID:** TC-GF-008
**Module:** Action Validation
**Test Case Title:** Verify that chosen data is downloaded successfully in the correct format

**Preconditions:**
- User account exists
- User data exists
- Action is available for role type being tested

**Test Steps:**
1. Navigate to data
2. Click Download button

**Expected Result:**
- Download Validation message is displayed
- Data appears on device
- Data is in the correct format
- Data is correct


**TC-GF-009: Session Timeout Handling**
**Test Case ID:** TC-GF-009
**Module:** Session Management
**Test Case Title:** Verify user session expires after inactivity

**Test Steps:**
1. Log in
2. Remain inactive for configured timeout period
3. Attempt to perform an action

**Expected Result:** 
- Timeout message is diplayed
- User is logged out
- Login page is displayed


**TC-GF-010: Error Handling on Invalid Action**
**Test Case ID:** TC-GF-010
**Module:** Error Handling
**Test Case Title:** Verify system displays friendly error message for invalid action

**Test Steps:**
1. Log in
2. Attempt to perform an unsupported or invalid or restricted action

**Expected Result:**
- Relavant error message is displayed
- Action is not executed
- Application does not crash
