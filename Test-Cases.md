## TestCase ID: EDIT_MEMORY

* **Test Priority:** High

* **Test Scenario:** User wants to change the story in the memory.

* **Test Purpose:** To see if editing story in a memory works.

* **Designed by:** Deniz Etkar

* **Design date:** 29/03/2018

* **Executed by:**

* **Execution date:**

* **Related Requirements:** 1.1.6.1.2.

* **Preconditions:** User is logged in to the account.


Step | Test Step | Test Data | Expected Data | Actual Output
-----|------|-------|-----|------
Step #1 | Start editing a memory. | User clicks edit button of their memory. | The edit memory page is opened. | |
Step #2 | Type edited story. | User makes changes to story text box. | If the story is non-empty then the memory is ready to be edited. | |
Step #3 | Finish editing the memory. | User clicks save changes button of the edit page. | Story of the memory has been changed to the edited story in step 2. | |

***

## TestCase ID: CREATE_MEMORY

* Test Priority: High

* Test Scenario: User wants to create a new memory.

* Test Purpose: To create a memory.

* Designed by: Ece Ata

* Design date: 30/03/2018

* Executed by: -

* Execution date: -

* Related Requirements: 1.1.2.2. and 1.1.3.

* Preconditions: User is logged in to the account.


Step | Test Step | Test Data | Expected Data | Actual Output
-----|------|-------|-----|------
Step #1 | Start creating a memory | Users click the add memory button | New memory page is opened | |
Step #2 | Add any class of memory | Users add all instance of a memory | All instance are added | |
Step #3 | Finish creating a memory | Users click done button | New memory shows at the main page | 

* Postcondition: New memory show to all users.

***

## TestCase ID: LIKE

* Test Priority: Medium

* Test Scenario: User wants to like a memory.

* Test Purpose: To like a memory.

* Designed by: Ece Ata

* Design date: 30/03/2018

* Executed by: -

* Execution date: -

* Related Requirements: 1.1.2.6.

* Preconditions: User is logged in to the account.


Step | Test Step | Test Data | Expected Data | Actual Output
-----|------|-------|-----|------
Step #1 | Like a memory | Users click the like memory button | Name of the liker is shown at memory| |

* Postcondition: Liker is shown at the bottom of a memory.

***

## TestCase ID: CHANGE_PASSWORD

* Test Priority: HIGH

* Test Scenario: User wants to change his/her password.

* Test Purpose: Changing password

* Designed by: Cemal Aytekin

* Design date: 31.03.2018

* Executed by: -

* Execution date: -

* Related Requirements: 1.1.2.4.

* Preconditions: User must be logged in to the account.


Step | Test Step | Test Data | Expected Data | Actual Output
-----|------|-------|-----|------
Step #1 | User wants to see profile settings | "Profile Settings" button | Profile Options page will be shown | --- |
Step #2 | User wants to change his/her password | "Change password" button | Change password page is shown | --- |
Step #3 | User will enter his/her previous password | previous password = "<previous_password>" | --- | --- |
Step #4 | User will enter his/her new password twice | new password = "<new_password>" | --- | --- |
Step #5 | User will complete the process | "Change" button | The password has been updated | --- |

* Postcondition: Password has been updated

***

## TestCase ID: ADD_ANNOTATION

* Test Priority: MEDIUM

* Test Scenario: User wants to add an annotation

* Test Purpose: Adding annotation

* Designed by: Cemal Aytekin

* Design date: 31.03.2018

* Executed by: -

* Execution date: -

* Related Requirements: 1.1.2.9. and 1.1.7.

* Preconditions: User muss be logged in to the account.


Step | Test Step | Test Data | Expected Data | Actual Output
-----|------|-------|-----|------
Step #1 | User wants to add annotation to an area | Everywhere on an image or a text area | --- | --- |
Step #2 | User type a text or add an image | "Annotate" Button | Annotation will be on the screen | --- |

* Postcondition: Annotations on the specified area has been updated.

***

## TestCase ID: EDIT BIO

* Test Priority: Medium

* Test Scenario: User wants to edit her/his bio.

* Test Purpose: Editing user bio.

* Designed by: Mr. Keleş

* Design date: 31.03.2018

* Executed by: -

* Execution date: TBD

* Related Requirements: 1.1.6.1.4.

* Preconditions: User must have a registered account and logged in.


Step | Test Step | Test Data | Expected Data | Actual Output
-----|------|-------|-----|------
Step #1 | User opens profile page | User clicks profile page button | Profile page opens up | --- |
Step #2 | User wants to open edit bio page | User clicks on edit bio | Edit bio page opens up | --- |
Step #3 | User wants to change/edit his/her bio | User makes change in bio textbox and clicks save | User profile page with the new edited bio is displayed | --- |

* Postcondition: User bio is changed

***

## TestCase ID: SEARCH_BY_FILTERS

* Test Priority: Medium

* Test Scenario: User wants to search by filtering.

* Test Purpose: To see if a user can search by filters

* Designed by: Hatice Melike Ecevit

* Design date: 31.03.2018

* Executed by:-

* Execution date:-

* Related Requirements: 1.1.4.

* Preconditions: ---


Step | Test Step | Test Data | Expected Data | Actual Output
-----|------|-------|-----|------
Step #1 | User wants to search with a filter | Search area  | Cursor will be on the search area | ---|
Step #2 | User starts to type some filters | Keywords that has been written by the user | - | ---|
Step #3 | User selects the filter type that he/she wants to filter by | Selected filter | Filtered timeline will be shown to user | ---|

* Postcondition: In the filtered memory page, memories will be sorted in terms of popularity.
***
## TestCase ID: LOG_OUT
* Test Priority: 	Low

* Test Scenario: User wants to log out from the application

* Test Purpose: To let user log out from the app.

* Designed by: Hatice Melike Ecevit

* Design date: 31.03.2018

* Executed by:-

* Execution date:-

* Related Requirements: 1.1.2.2.

* Preconditions: User needs to be logged in.


Step | Test Step | Test Data | Expected Data | Actual Output
-----|------|-------|-----|------
Step #1 |  User wants to log out from the app | Log out button | - |-|
Step #2 | User presses the log out button | Log out button | User will log out from the app | -|


* Postcondition: ---
***

## TestCase ID: SIGN_UP
* Test Priority: High

* Test Scenario: User wants to sign up

* Test Purpose: To see if users are be able to sign up

* Designed by: Ahmet Yasin Alp

* Design date: 31.03.2018

* Executed by: N/A

* Execution date: N/A

* Related Requirements: 1.1.1.1

* Preconditions: N/A


Step | Test Step | Test Data | Expected Data | Actual Output
-----|------|-------|-----|------
Step #1 | User presses to sign up button | Sign up button | Sign up page will open | - |
Step #2 | User fill sign up form | Username, password and e-mail address | - | - |
Step #3 | User presses to register button | Register button | Confirmation massage will be shown and user will be redirected to main page | - |

* Postcondition: User will be able to sign with username and password

## TestCase ID: SIGN_IN
* Test Priority: High

* Test Scenario: User wants to sign in

* Test Purpose: To see if users are able to sign in

* Designed by: Ahmet Yasin Alp

* Design date: 31.03.2018

* Executed by: N/A

* Execution date: N/A

* Related Requirements: 1.1.2

* Preconditions: User must be registered before the sign in


Step | Test Step | Test Data | Expected Data | Actual Output
-----|------|-------|-----|------
Step #1 | User presses to sign in button | Sign in button | Sign in page will open | - |
Step #2 | User fill username and password fields | Username and password | - | - |
Step #3 | User presses to sign in button | Sign in button | User will be redirected to main page | - |

* Postcondition: User will be able to see his/her main page

***

## TestCase ID: DISPLAY RECOMMENDED MEMORY

* Test Priority: Medium

* Test Scenario: User wants to see recommended memories

* Test Purpose: In order to check whether recommendation system works or not

* Designed by: Volkan YILMAZ

* Design date: 01.04.2018

* Executed by: N/A

* Execution date: N/A

* Related Requirements: 1.2.1.

* Preconditions: User must have a registered account and logged in.


Step | Test Step | Test Data | Expected Data | Actual Output
-----|------|-------|-----|------
Step #1 | User presses lists button in Nav Menu | Lists button in Nav Menu | Flowing page opens up and some recommended memories are loaded and displayed  | --- |
Step #2 | User swipes up on the screen | Swiping up action | New recommended memories are loaded and displayed | --- |


* Postcondition: In the flowing memories page, memories will be sorted in terms of recommendation algorithm

***


## TestCase ID: COMMENT
* Test Priority: High

* Test Scenario: User comments on an existing story

* Test Purpose: To ensure that commenting functionality works

* Designed by: Akın İlerle

* Design date: 01/04/2018

* Executed by: -

* Execution date: -

* Related Requirements: 1.1.2.6.

* Preconditions: User is logged in.


Step | Test Step | Test Data | Expected Data | Actual Output
-----|------|-------|-----|------
Step #1 | Open a memory  | Click or tap on a memory in the main feed | Detailed memory page is opened | |
Step #2 | Go to the comments section | Scroll to the comments section | Comments on the memory is shown | |
Step #3 | Start creating a comment | Click or tap on new comment box. | Keyboard appears (on mobile) | |
Step #4 | Write a comment | Type a comment | The comment is shown on the screen | |
Step #5 | Finish writing the comment | Click or tap on send button | A confirmation appears and the comment is now listed with other comments | |

* Postcondition: The database is updated.

***


## TestCase ID: 
* Test Priority: ---

* Test Scenario: ---

* Test Purpose: ---

* Designed by: ---

* Design date: ---

* Executed by:

* Execution date:

* Related Requirements: ---

* Preconditions: ---


Step | Test Step | Test Data | Expected Data | Actual Output
-----|------|-------|-----|------
Step #1 | Test Step #1 | Test Data #1 | Expected Data #1 | Actual Output #1|
Step #2 | Test Step #2 | Test Data #2 | Expected Data #2 | Actual Output #2|
Step #3 | Test Step #3 | Test Data #3 | Expected Data #3 | Actual Output #3|

* Postcondition: ---