## Test Plan

**Introduction:** This test plan outlines the testing approach for ESPARTA, an online platform connecting artists and buyers. It aims to ensure the system functions as expected, meeting functional requirements while maintaining quality and security standards.

**Purpose of the Document:** This document serves as a guide for testing ESPARTA's features, identifying tools, methods, and deliverables necessary for comprehensive testing.

**Summary of Goals:** Verify the functionality, security, and quality of ESPARTA platform, ensuring it meets user requirements and complies with data protection laws.

**Constraints:** Limited resources may affect the depth and extent of testing, prioritizing critical features for thorough examination.
References: Functional Requirements Document (FReD) for ESPARTA.

**Functional Requirements:**
  * **Features to be Tested:**
    1. Account Registration for Artists and Buyers
    2. User Profiles
    3. Artwork Upload
    4. Artwork Search
    5. Secure Online Payments
    6. Messaging System
    7. Favorite Artwork 
    8. Gallery Management for Artists
  * **Features not to be Tested:**
    1. Offline Mode (Excluded due to resource constraints.)
    2. Feedback and Ratings
    3. Data Security and Privacy
    4. Automated Image Compression

**Methods:** 
  * Black box testing for functionality
  * Regression testing for maintenance
  * Penetration testing for security

**Test Deliverables:**
  * Test cases for each function requirement
  * Test reports detailing test results and issues occured.

**Testing of Functional Requirements:**
  1. **Account Registration:**
     * Testing method: Black box testing
     * Test cases: Verify successful registration, handle invalid inputs.
     * Pass/fail criteria: Successful registration without errors.

  2. **User Profiles:**
     * Testing method: Black box testing
     * Test cases: Ensure profile creation and update.
     * Pass/fail criteria: Profiles created without errors, data accurately updated.

  3. **Artwork Upload**:
     * Testing method: Black box testing
     * Test cases: Validate image upload functionality.
     * Pass/fail criteria: Images uploaded successfully, supported formats verified.

  4. **Artwork Search**:
     * Testing method: Black box testing
     * Test cases: Verify search by artwork name, category and price.
     * Pass/fail criteria: Accurate search results displayed.

  5. **Secure Online Payments**:
     * Testing method: Black box testing
     * Test cases: Simulate payment transactions.
     * Pass/fail criteria: Payments processed securely without errors.

  6. **Messaging System**:
     * Testing method: Black box testing
     * Test cases: Test message sending and receiving.
     * Pass/fail criteria: Messages delivered accurately.

  7. **Feedback and Ratings**:
     * Testing method: Black box testing
     * Test cases: Verify feedback submission, rating system functionality.
     * Pass/fail criteria: Feedback recorded correctly, ratings reflect user input.

  8. **Data Security and Privacy**:
     * Testing method: Penetration testing
     * Test cases: Access encryption, access controls.
     * Pass/fail criteria: No breaches detected, compliance with data protection laws ensured.

  9. **Automated Image Compression**:
     * Testing method: Black box testing
     * Test cases: Upload large images, check compression.
     * Pass/fail criteria: Images compressed successfully, maintaining quality.

  10. **Favorite artwork**:
      * Testing method: Black box testing.
      * Test cases: Test adding or removing artwork as favorites.
      * Pass/fail criteria: Actions performed accurately, reflected in user profiles.

  11. **Gallery management for Artists**:
      * Testing method: Black box testing
      * Test cases: Test gallery creation, artwork organization.
      * Pass/fail criteria: Galleries created successfully, artworks displayed correctly.

  12. **Content Moderation Tool**:
      * Testing method: Black box testing.
      * Test cases: Test reporting content, moderation actions.
      * Pass/fail criteria: Reported content reviewed and moderated appropriately.

  13. **Multilingual Support**:
      * Testing method: Black box testing.
      * Test cases: Verify language options, translation accuracy.
      * Pass/fail criteria: Languages switch seamlessly, content displayed accurately.

***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |1                                                        |
|**Test Case Description**  |Test the "Register" functionality|
|**Test Scenario**          |Verify if a new user can be able to create a new account.|
|**Pre-requisites**||
|**Test data**||
|**Test Case Type**           |General working case                                                       |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Navigate to localhost:3000                |Site should open                                     |As expected    |Pass|
|2     |Click on the login button in the header   |The site should navigate to the login/sign-up page   |As expected    |Pass|
|3     |Click on the signup button                |Registration form should open                        |As expected    |Pass|
|4     |Enter Username, Mobile, Email & Password  |Credentials can be entered                           |As expected    |Pass|
|5     |Click on Sign-up                          |Alert: saved success                                 |As expected    |Pass|

***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |2                                                        |
|**Test Case Description**  |Test the “register” functionality with existing username and email address|
|**Test Scenario**          |Verify if an existing user can register for a new account with existing credentials.|
|**Pre-requisites**         |User should be already registered                        |
|**Test data**              |{Username, Password} = {Vishnu01, s560446}|
|**Test Case Type**         |Error case                                                       |



|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Navigate to localhost:3000                |Site should open                                     |As expected    |Pass|
|2     |Click on the login button in the header   |The site should navigate to the login/sign-up page   |As expected    |Pass|
|3     |Click on the signup button                |Registration form should open                        |As expected    |Pass|
|4     |Enter Mobile number, {Username, Email, Password}={Vishnu01, s560446@nwmissouri.edu, s560446}  |Credentials can be entered                           |As expected    |Pass|
|5     |Click on Sign-up                          |It should throw an error and the user should not be created. |As expected    |Pass|

***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |3                                                        |
|**Test Case Description**  |Test the “login” functionality.|
|**Test Scenario**          |Verify that, upon entering valid Username and password, the user can login.|
|**Pre-requisites**         |User should be already registered                        |
|**Test data**              |{Username, Password} = {ajay, 123}|
|**Test Case Type**         |General working case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Navigate to localhost:3000                |Site should open                                     |As expected    |Pass|
|2     |Click on the login button in the header   |The site should navigate to the login/sign-up page   |As expected    |Pass|
|3     |Enter Username & Password                |Credentials can be entered                           |As expected    |Pass|
|4     |Click on Submit                          |User should be logged in successfully. |As expected    |Pass|

***
***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |4                                                        |
|**Test Case Description**  |Test the “login” functionality.|
|**Test Scenario**          |Verify that, upon entering valid Username and wrong password, the user gets an error message.|
|**Pre-requisites**         |User should be already registered                        |
|**Test data**              |{Username, Password} = {ajay, 1234}|
|**Test Case Type**         |Error case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Navigate to localhost:3000                |Site should open                                     |As expected    |Pass|
|2     |Click on the login button in the header   |The site should navigate to the login/sign-up page   |As expected    |Pass|
|3     |Enter Username & Password                |Credentials can be entered                           |As expected    |Pass|
|4     |Click on Submit                          |User should get  an error message "Password wrong" |As expected    |Pass|

***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |5                                                        |
|**Test Case Description**  |Test the “login” functionality.|
|**Test Scenario**          |Verify that, upon entering Wrong Username and valid password, the user gets an error message.|
|**Pre-requisites**         |User should be already registered                        |
|**Test data**              |{Username, Password} = {ajayyy, 123}|
|**Test Case Type**         | Error case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Navigate to localhost:3000                |Site should open                                     |As expected    |Pass|
|2     |Click on the login button in the header   |The site should navigate to the login/sign-up page   |As expected    |Pass|
|3     |Enter Username & Password                |Credentials can be entered                           |As expected    |Pass|
|4     |Click on Submit                          |User should get error message "User not found" |As expected    |Pass|

***


|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |6                                                        |
|**Test Case Description**  |Test the “user profile” section.|
|**Test Scenario**          |Verify if the profile information can be edited.|
|**Pre-requisites**         |User should be already registered                        |
|**Test data**              |{Username, Password} = {ajay, 123}|
|**Test Case Type**         | General working case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Login using an account                |User should be logged in                                     |As expected    |Pass|
|2     |Navigate to the profile page. (**In the header**, click on the user icon and then click on "MY PROFILE". _**(OR)**_ **In the footer**, click on "MY ACCOUNT"  |The site should navigate to the profile page   |As expected    |Pass|
|3     |Click on the "Edit Profile" link                |It should show the profile information form                           |As expected    |Pass|
|4     |Change mobile number, password, about, profile image, or username(new) or email(new)                          |The corresponding field should be editable. |As expected    |Pass|
|5     |Click on submit button                          |Alert: saved success. |As expected    |Pass|

***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |7                                                        |
|**Test Case Description**  |Test the “user profile” section (with duplicate credentials).|
|**Test Scenario**          |Verify if the profile information can be saved upon entering existing user credentials.|
|**Pre-requisites**         |User should be already registered                        |
|**Test data**              |{Username, Password} = {ajay, 123}|
|**Test Case Type**         | Error case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Login using an account                |User should be logged in                                     |As expected    |Pass|
|2     |Navigate to the profile page. (**In the header**, click on the user icon and then click on "MY PROFILE". _**(OR)**_ **In the footer**, click on "MY ACCOUNT"  |The site should navigate to the profile page   |As expected    |Pass|
|3     |Click on the "Edit Profile" link                |It should show the profile information form                           |As expected    |Pass|
|4     |Click on username or email                          |The corresponding field should be editable. |As expected    |Pass|
|5     |Type an existing username(`Vishnu01`) or email(`s560446@nwmissouri.edu`) and click on submit button                          |It should throw an error and the details should not be updated. |As expected    |Pass|

***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |8                                                       |
|**Test Case Description**  |Test the artwork upload functionality.|
|**Test Scenario**          |Verify if the user can upload an artwork.|
|**Pre-requisites**         |User should be already registered                        |
|**Test data**              |{Username, Password} = {ajay, 123}|
|**Test Case Type**         | General working case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Login using an account                |User should be logged in                                     |As expected    |Pass|
|2     |Click on the user icon in the header and then click on "ADD PRODUCT"  |The site should navigate to the upload page   |As expected    |Pass|
|3     |Fill in the details "Art Name", "Art Description", "Art Price", "Art Category" and choose the art images.                |Credentials can be entered.                           |As expected    |Pass|
|4     |Click on submit button                          |Alert: saved success |As expected    |Pass|

***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |9                                                        |
|**Test Case Description**  |Test if the artist can manage/delete the artwork uploaded.|
|**Test Scenario**          |Verify if the user (artist) can edit the details of his artwork.|
|**Pre-requisites**         |User should be already registered. User should have uploaded an artwork.                        |
|**Test data**              |{Username, Password} = {ajay, 123}|
|**Test Case Type**         | General working case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Login using an account                |User should be logged in                                     |As expected    |Pass|
|2     |Click on the user icon in the header and then click on "MY ARTS"  |The site should navigate to the arts page   |As expected    |Pass|
|3     |Click on "Edit Product" link.                |The site should navigate to the edit product page.                           |As expected    |Pass|
|4     |Edit any details “Product Name”, “Product Description”, “Product Price”, “Product Category”, “Product Image” and then click on submit button                          |Alert: saved success |As expected    |Pass|

***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |10                                                        |
|**Test Case Description**  |Test if the artist can manage/delete the artwork uploaded.|
|**Test Scenario**          |Verify if the user (artist) can delete his artwork.|
|**Pre-requisites**         |User should be already registered. User should have uploaded an artwork.                        |
|**Test data**              |{Username, Password} = {ajay, 123}|
|**Test Case Type**         | General working case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Login using an account                |User should be logged in                                     |As expected    |Pass|
|2     |Click on the user icon in the header and then click on "MY ARTS"  |The site should navigate to the arts page   |As expected    |Pass|
|3     |Click on "Delete Product" link.                |Alert: delete success |As expected    |Pass|

***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |11                                                        |
|**Test Case Description**  |Test the search functionality.|
|**Test Scenario**          |Verify if the user (artist) can search for an artwork.|
|**Pre-requisites**         |User should be already registered.                        |
|**Test data**              |{Username, Password} = {ajay, 123}|
|**Test Case Type**         | General working case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Login using an account                |User should be logged in                                     |As expected    |Pass|
|2     |Click on the search bar in the header and then type the keywords to search  |Entered text should be displayed   |As expected    |Pass|
|3     |Click on search icon.                |It should display the list of appropriate artworks as the search results |As expected    |Pass|

***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |12                                                       |
|**Test Case Description**  |Test the search functionality.|
|**Test Scenario**          |Verify if the user (artist) can search for an artwork that is not available|
|**Pre-requisites**         |User should be already registered.                        |
|**Test data**              |{Username, Password} = {ajay, 123}|
|**Test Case Type**         | General working case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Login using an account                |User should be logged in                                     |As expected    |Pass|
|2     |Click on the search bar in the header and then type the keywords to search  |Entered text should be displayed   |As expected    |Pass|
|3     |Click on search icon.                |It should display the message "No Results Found" |As expected    |Pass|

***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |13                                                        |
|**Test Case Description**  |Test the favorites feature.|
|**Test Scenario**          |Verify if the user (artist) can like or add an artwork to favorites.|
|**Pre-requisites**         |User should be already registered.                        |
|**Test data**              |{Username, Password} = {ajay, 123}|
|**Test Case Type**         | General working case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Login using an account                |User should be logged in                                     |As expected    |Pass|
|2     |Click on the heart icon of any artwork  |The heart icon should turn red color   |As expected    |Pass|
|3     |Click on the user icon in the header and then click on "FAVORITES".                |It should display the list of artworks liked by the user. |As expected    |Pass|

***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |14                                                        |
|**Test Case Description**  |Test the favorites feature.|
|**Test Scenario**          |Verify if the user (artist) can remove an artwork from favorites.|
|**Pre-requisites**         |User should be already registered. User should have at least one artwork in the favorites.                       |
|**Test data**              |{Username, Password} = {ajay, 123}|
|**Test Case Type**         | General working case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Login using an account                |User should be logged in                                     |As expected    |Pass|
|2     |Click on the red color heart icon of any artwork  |The heart icon should turn gray color   |As expected    |Pass|
|3     |Click on the user icon in the header and then click on "FAVORITES".                |It should not display the list of artworks just removed from favorites by the user. |As expected    |Pass|

***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |15                                                        |
|**Test Case Description**  |Test the messaging functionality.|
|**Test Scenario**          |Verify if the user can send a message to the artist of an artwork.|
|**Pre-requisites**         |User should be already registered                        |
|**Test data**              |{Username, Password} = {Vishnu01, s560446}, {ajay, 123}|
|**Test Case Type**         | General working case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Login using the account (Vishnu01)               |User should be logged in as Vishnu01                                     |As expected    |Pass|
|2     |Click on any artwork  |The site should navigate to the artwork details page, where it has chat option.   |As expected    |Pass|
|3     |In the chat text field, type a message and click on send button.                |It should show the message sent by the user in the form of chat thread                           |As expected    |Pass|
|4     |Logout and then login using the account (ajay)                          |User should be logged in as ajay. |As expected    |Pass|
|5     |Open the same artwork                         |It should show the message sent by the user Vishnu01 in the chat thread. |As expected    |Pass|

***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |16                                                        |
|**Test Case Description**  |Test the payments functionality.|
|**Test Scenario**          |Verify if the user can purchase an artwork.|
|**Pre-requisites**         |User should be already registered                        |
|**Test data**              |{Username, Password} = {ajay, 123}|
|**Test Case Type**         | General working case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Login using the account (Vishnu01)               |User should be logged in as Vishnu01                                     |As expected    |Pass|
|2     |Click on any artwork  |The site should navigate to the artwork details page.   |As expected    |Pass|
|3     |Click on "Checkout Now" button.                |It should show the Payment dialog box.                           |As expected    |Pass|
|4     |Enter the email, name and address and then click on "Payment info" button.                          |It should navigate to the credit/debit card details section. |As expected    |Pass|
|5     |Enter the card details and then click on "Pay" button.                         |It should show a message saying payment is successful. |As expected    |Pass|

***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |17                                                        |
|**Test Case Description**  |Test the My Orders page|
|**Test Scenario**          |Verify if the user can verify My Orders page after successfully placing an order|
|**Pre-requisites**         |User should be already registered  and made a purchase                      |
|**Test data**              |{Username, Password} = {ajay, 123}|
|**Test Case Type**         | General working case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Login using an account                |User should be logged in                                     |As expected    |Pass|
|2     |Click on the user icon in the header and then click on "My Orders"  |The site should navigate to the my orders page   |As expected    |Pass|
|3     |User should be able to see all the purchases  |Each order with Order ID, Price and Order date  should be displayed |As expected    |Pass|


***

|||
|---------------------------|---------------------------------------------------------|
|**Test Case ID**           |18                                                       |
|**Test Case Description**  |Test the Ratings feature |
|**Test Scenario**          |Verify if the user can rate the product |
|**Pre-requisites**         |User should be already registered                    |
|**Test data**              |{Username, Password} = {ajay, 123}|
|**Test Case Type**         | General working case                                                  |


|Step #|Step details                              |Expected results                                     |Actual results |Pass/Fail/Not executed/Suspended|
|:-:   |------------------------------------------|-----------------------------------------------------|:-:            |:-:|
|1     |Login using the account               |User should be logged in                                      |As expected    |Pass|
|2     |Click on any artwork  |The site should navigate to the artwork details page, where it has ratings section.   |As expected    |Pass|
|3     |Provide the rating on a scale of 1 to 5 and then click on "Submit Rating" button.    |It should display the message "Rating submitted successfully!" and also the Average Rating has to be updated. |As expected        |Pass|
