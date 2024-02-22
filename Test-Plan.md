### Introduction:
This document outlines the test plan for [GDP_Project_ESPARTA ], aiming to ensure the quality and reliability of a webstore for art collections which can be posted by artists and bought by guests. It includes details on the purpose of the test plan, the goals, constraints, references, features to be tested, features not to be tested, approach, test deliverables, and criteria for pass/fail.

### Purpose of the Document:
The purpose of this document is to provide a structured approach to testing the [[GDP_Project_ESPARTA] to ensure its functionality, usability, and reliability meet the requirements and expectations.

### Summary of Goals:

The goals of this test plan include:

•	To validate that all functional requirements are implemented correctly.

•	To ensure the software operates within specified constraints.

•	To identify and resolve defects to enhance the software's quality.

### Constraints:

•	Limited availability of test data.

•	Time constraints for testing.

•	Limited resources for testing.

### References:

https://github.com/AjayKumar1403/GDP_Project_ESPARTA/wiki/Functional-Requirements-of-Esparta

### Functional Requirements:

1.	The system SHALL allow artists to register for an account.
2.	The system SHALL allow buyers to register for an account.
3.	The system SHALL provide user profiles for artists and buyers.
4.	The system SHALL enable artists to upload images of their artwork.
5.	The system SHALL provide a search feature allowing users to find artwork by various criteria (e.g., artist name, genre, price).
6.	The system SHALL allow buyers to add artwork to their shopping cart.
7.	The system SHALL facilitate secure online payments for purchased artwork.
8.	The system SHALL provide a messaging system for communication between artists and buyers regarding artwork inquiries and transactions.
9.	The system SHALL allow users to provide feedback and ratings for artists and purchased artwork.
10.	The system SHALL store user data securely and handle user privacy in compliance with applicable data protection laws.

### Features to be Tested:
1.	Login:

•	Verify users can log in with valid credentials.

•	Test handling of incorrect passwords.

•	Test handling of non-existing usernames.

•	Test session management and timeout.

2.	User Profile Management:

•	Verify users can update their profiles.

•	Test validation of user input (e.g., email format).

•	Test handling of profile deletion.

3.	Data Entry:

•	Verify users can enter data accurately.

•	Test validation of required fields.

•	Test handling of invalid data entry.

### Features Not to be Tested:

1.	Integration with External Systems:

•	External systems integration will not be tested due to constraints on access and dependencies.

2.	Performance Testing:

•	Performance testing will not be conducted in this phase due to time limitations.

3.	The system SHALL NOT store user passwords in plain text in the database.
4.	The system SHALL NOT allow users to post explicit or offensive content.

### Approach:

### Tools:

•	Test Management Tool: UI Testing

•	Automation Testing Tool: Eclipse IDE, Selenium

### Methods:

•	Unit Testing: To test individual units or components.

•	Black Box Testing: To test the functionality of the system without knowing its internal structure.

•	UI Testing: To test the user interface for usability and consistency.

### Test Deliverables:

For each functional requirement, the following deliverables will be provided:
•	Test Plan
•	Test Cases
•	Test Reports

### How it Will be Tested:

1.	Login:

•	Test via UI: Manually log in with valid and invalid credentials.

•	Unit Test: Automated tests to verify login functionality.

2.	User Profile Management:

•	Test via UI: Manually update user profile details.

•	Unit Test: Automated tests to verify profile update functionality.

3.	Data Entry:

•	Test via UI: Manually input valid and invalid data.

•	Unit Test: Automated tests to validate data entry.

### Test Cases:

1.	Login:

•	General Case: Login with valid credentials.

•	Error Case: Login with invalid password.

•	Edge Case: Login with blank fields.

2.	User Profile Management:

•	General Case: Update user profile with valid data.

•	Error Case: Update user profile with invalid email format.

•	Edge Case: Update user profile with maximum character limit.

3.	Data Entry:

• General Case: Enter valid data into all required fields.

• Error Case: Enter data with invalid format or characters.

• Edge Case: Enter data at the maximum allowed length.

### Pass/Fail Criteria:
• Unit Tests: Pass if all automated tests pass without errors.

• Other Tests: Pass if all test cases execute successfully without any critical defects.
