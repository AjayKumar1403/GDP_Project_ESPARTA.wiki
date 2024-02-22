**Test Plan: ESPARTA**

**Introduction:**
This test plan outlines the testing approach for ESPARTA, an online platform connecting artists and buyers. It aims to ensure the system functions as expected, meeting functional requirements while maintaining quality and security standards.

**Purpose of the Document:**
This document serves as a guide for testing ESPARTA's features, identifying tools, methods, and deliverables necessary for comprehensive testing.

**Summary of Goals:**
Verify functionality, security, and quality of ESPARTA platform, ensuring it meets user requirements and complies with data protection laws.

**Constraints:**
Limited resources may affect the depth and extent of testing, prioritizing critical features for thorough examination.

**References:**
Functional Requirements Document (FReD) for ESPARTA.

**Functional Requirements:**

**Features to be Tested:**
1. Account Registration for Artists and Buyers
2. User Profiles
3. Artwork Upload
4. Artwork Search
5. Shopping Cart Management
6. Secure Online Payments
7. Messaging System
8. Feedback and Ratings
9. Data Security and Privacy
10. Automated Image Compression
11. Favorite Artwork and Artist Following
12. Gallery Management for Artists
13. Content Moderation Tool
14. Multilingual Support

**Features not to be Tested:**
1. Offline Mode (Excluded due to resource constraints)

**Approach:**
- **Required Tools:** Selenium for UI testing, Postman for API testing, JMeter for performance testing.
- **Methods:** Black box testing for functionality, penetration testing for security, and regression testing for maintenance.

**Test Deliverables:**
1. Test cases for each functional requirement.
2. Test reports detailing test results and issues encountered.

**Testing of Functional Requirements:**

1. **Account Registration:**
   - *Testing Method:* Black box testing.
   - *Test Cases:* Verify successful registration, handle invalid inputs.
   - *Pass/Fail Criteria:* Successful registration without errors.

2. **User Profiles:**
   - *Testing Method:* Black box testing.
   - *Test Cases:* Ensure profile creation, update, and deletion.
   - *Pass/Fail Criteria:* Profiles created without errors, data accurately updated.

3. **Artwork Upload:**
   - *Testing Method:* Black box testing.
   - *Test Cases:* Validate image upload functionality.
   - *Pass/Fail Criteria:* Images uploaded successfully, supported formats verified.

4. **Artwork Search:**
   - *Testing Method:* Black box testing.
   - *Test Cases:* Verify search by artist name, genre, and price.
   - *Pass/Fail Criteria:* Accurate search results displayed.

5. **Shopping Cart Management:**
   - *Testing Method:* Black box testing.
   - *Test Cases:* Test adding/removing artwork, quantity adjustments.
   - *Pass/Fail Criteria:* Items added/removed accurately, cart total calculated correctly.

6. **Secure Online Payments:**
   - *Testing Method:* Black box testing.
   - *Test Cases:* Simulate payment transactions.
   - *Pass/Fail Criteria:* Payments processed securely without errors.

7. **Messaging System:**
   - *Testing Method:* Black box testing.
   - *Test Cases:* Test message sending, receiving, and notifications.
   - *Pass/Fail Criteria:* Messages delivered accurately, notifications triggered.

8. **Feedback and Ratings:**
   - *Testing Method:* Black box testing.
   - *Test Cases:* Verify feedback submission, rating system functionality.
   - *Pass/Fail Criteria:* Feedback recorded correctly, ratings reflect user input.

9. **Data Security and Privacy:**
   - *Testing Method:* Penetration testing.
   - *Test Cases:* Assess encryption, access controls.
   - *Pass/Fail Criteria:* No breaches detected, compliance with data protection laws ensured.

10. **Automated Image Compression:**
    - *Testing Method:* Black box testing.
    - *Test Cases:* Upload large images, check compression.
    - *Pass/Fail Criteria:* Images compressed effectively, maintaining quality.

11. **Favorite Artwork and Artist Following:**
    - *Testing Method:* Black box testing.
    - *Test Cases:* Test adding/removing favorites, following/unfollowing artists.
    - *Pass/Fail Criteria:* Actions performed accurately, reflected in user profiles.

12. **Gallery Management for Artists:**
    - *Testing Method:* Black box testing.
    - *Test Cases:* Test gallery creation, artwork organization.
    - *Pass/Fail Criteria:* Galleries created successfully, artworks displayed correctly.

13. **Content Moderation Tool:**
    - *Testing Method:* Black box testing.
    - *Test Cases:* Test reporting content, moderation actions.
    - *Pass/Fail Criteria:* Reported content reviewed and moderated appropriately.

14. **Multilingual Support:**
    - *Testing Method:* Black box testing.
    - *Test Cases:* Verify language options, translation accuracy.
    - *Pass/Fail Criteria:* Languages switch seamlessly, content displayed accurately.

This concise test plan outlines the approach, deliverables, and testing process for ESPARTA, ensuring a thorough evaluation of its functionality and compliance with user requirements and standards.



---

| Test Case ID | Test Case Description           | Created By | Reviewed By | Version | 
|--------------|--------------------------------|------------|-------------|---------|
| 1            | Test the Login Functionality  | Ajay       | Sahithi     | 2.1     |

### QA Tester’s Log

| Tester's Name | Date Tested | Test Case (Pass/Fail/Not Executed) |
|---------------|-------------|--------------------------------------|
|               |             |                                      |
|               |             |                                      |
|               |             |                                      |
|               |             |                                      |

### Test Scenarios
**Prerequisites:**
1. Access to Chrome Browser

**Test Data:**
1. Userid = ajay
2. Pass = 123
3. 
4. 

#### Test Scenario:
Verify on entering valid userid and password, the customer can login

| Step # | Step Details            | Expected Results        | Actual Results | Pass / Fail / Not executed / Suspended |
|--------|-------------------------|-------------------------|----------------|----------------------------------------|
| 1      | Navigate to localhost:3000 | Site should open     | As Expected    | Pass                                   |
| 2      | Enter Userid & Password    | Credential can be entered | As Expected    | Pass                                   |
| 3      | Click Submit               | Customer is logged in  | As Expected    | Pass                                   |
| 4      |                           |                         |                |                                        |


---

| Test Case ID | Test Case Description           | Created By | Reviewed By | Version |
|--------------|--------------------------------|------------|-------------|---------|
| 2            | Test the Register Functionality | Sahithi   | Ajay        |         |

### QA Tester’s Log

| Tester's Name | Date Tested | Test Case (Pass/Fail/Not Executed) |
|---------------|-------------|--------------------------------------|
|               |             |                                      |
|               |             |                                      |
|               |             |                                      |
|               |             |                                      |

### Test Conditions

**Prerequisites:**
1. 
2. 
3. 
4. 

#### Test Scenario:

**Prerequisites:**

| S # | Prerequisites:             | Test Data Requirement |
|-----|----------------------------|-----------------------|
| 1   |                            |                       |
| 2   |                            |                       |
| 3   |                            |                       |
| 4   |                            |                       |

| Step # | Step Details           | Expected Results       | Actual Results | Pass / Fail / Not executed / Suspended |
|--------|------------------------|------------------------|----------------|----------------------------------------|
| 1      | Click on Sign up       | Form should open       |                |                                        |
| 2      | Enter the user name    | Take the input         |                |                                        |
| 3      | Click on Sign up       | Alert saved success    |                |                                        |

---

| Test Case ID | Test Case Description                                           | Created By | Reviewed By | Version |
|--------------|------------------------------------------------------------------|------------|-------------|---------|
| 3            | The system SHALL enable artists to upload images of their artwork | Sahithi    | Ajay        |         |

### QA Tester’s Log

| Tester's Name | Date Tested | Test Case (Pass/Fail/Not Executed) |
|---------------|-------------|--------------------------------------|
|               |             |                                      |
|               |             |                                      |
|               |             |                                      |
|               |             |                                      |

### Test Conditions

**Prerequisites:**
1. 
2. 
3. 
4. 

#### Test Scenario:

**Prerequisites:**

| S # | Prerequisites: | Test Data Requirement |
|-----|----------------|-----------------------|
| 1   |                |                       |
| 2   |                |                       |
| 3   |                |                       |
| 4   |                |                       |

| Step # | Step Details           | Expected Results | Actual Results | Pass / Fail / Not executed / Suspended |
|--------|------------------------|------------------|----------------|----------------------------------------|
|        | Login                  |                  |                |                                        |
|        | Click on user          |                  |                |                                        |
|        | Click on Add Product   |                  |                |                                        |
|        | Enter Art name         |                  |                |                                        |
|        | Enter Art description  |                  |                |                                        |
|        | Enter Art price        |                  |                |                                        |
|        | Enter Art category     |                  |                |                                        |
|        | Enter Art price        |                  |                |                                        |
|        | Enter Art category     |                  |                |                                        |


---



| Test Case ID | Test Case Description                                 | Created By | Reviewed By | Version |
|--------------|--------------------------------------------------------|------------|-------------|---------|
| 4            | Test the Login Functionality in Banking               | Sahithi    | Ajay        | 2.1     |

### QA Tester’s Log

| Tester's Name | Date Tested | Test Case (Pass/Fail/Not Executed) |
|---------------|-------------|--------------------------------------|
|               |             |                                      |
|               |             |                                      |
|               |             |                                      |
|               |             |                                      |

### Test Scenario

**Prerequisites:**

| S # | Prerequisites:          | Test Data          |
|-----|-------------------------|--------------------|
| 1   | Access to Chrome Browser | Username = ajay   |
| 2   |                         | Pass = 123        |
| 3   |                         |                    |
| 4   |                         |                    |

#### Test Scenario:
Verify on entering valid userid and password, the customer has the search option

| Step # | Step Details              | Expected Results               | Actual Results | Pass / Fail / Not executed / Suspended |
|--------|---------------------------|--------------------------------|----------------|----------------------------------------|
| 1      | Login                     | Login page should be displayed | As Expected    |                                        |
| 2      | Enter Userid & Password   | Credential can be entered      | As Expected    |                                        |
| 3      | Click Submit              | Customer is logged in          | As Expected    |                                        |
| 4      | Enter text in search bar  | Entered text should be displayed | As Expected  |                                        |
| 5      | Click on search icon      | Search results should be displayed | As Expected |                                        |
