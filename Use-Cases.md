# Use Cases

_Task Basics_ <br/>
Use Case 1: US 01.01.01, 01.01.02, & 01.01.03: Create New Problem <br/>
Use Case 2: US 01.02.01: View List of Problems <br/>
Use Case 3: US 01.03.01: Edit Problem Details <br/>
Use Case 4: US 01.04.01: Delete Problem <br/>
Use Case 5: US 01.05.01, 02.02.01, 02.03.01, 02.04.01, <br/> 
02.05.01, 02.06.01, & 09.01.01:  Add a Record <br/>

_Record Details_ <br/>
Use Case 7: US 02.01.01: View All Records of a Problem  <br/>
Use Case 8: US 02.07.01 & 07.01.03: Add Comment Records  <br/>
Use Case 9: US 02.08.01: Add a Timestamp <br/>
Use Case 10: US 02.09.01: Reminder to Take Photo of Area <br/>
Use Case 11: US 02.10.01: Slideshow Mode <br/>

_User Profile_ <br/>
[Use Case 12:](#up1) US 03.01.01, 03.01.02, 03.01.03: Create User Profile <br/>
[Use Case 13:](#up2) US 03.02.01: Edit Profile Contact Information <br/>
[Use Case 14:](#up3) US 03.03.01: Retrieve Contact Information from Username <br/>

_Searching_ <br/>
Use Case 15: US 04.01.01: Search for Problems <br/>
Use Case 16: US 04.02.01: ?????? <br/>

_Patient Assigned_ <br/>
Use Case 17: US 06.01.01: View Assigned Patients <br/>

_Care Provider_ <br/>
Use Case 18: US 07.01.01: Add Assigned Patients <br/>
Use Case 19: US 07.01.02: Browse Patient Problems <br/>

_Photographs_ <br/>
Use Case 21: US 09.01.01, 09.01.02, & 09.03.01: Add a Photo <br/>
Use Case 22: US 09.02.01: View Photos <br/>

_Geo-location and Maps_ <br/>
Use Case 23: US 10.01.01: Add Geo Location to Record <br/>
Use Case 24: US 10.02.01 & 10.03.01: View Geo Location for Record <br/>

_Body-Locations_ <br/>
TBD 


<a name="up1"></a>
<br/>
Use Case 1:

|Type|Description|
|----|-----------|
|Addresses User Stories|US 03.01.01, US 03.01.02, US 03.01.03|
|Name|Create User Profile|
|Actors|Patient, Care provider|
|Goal|User can create a user profile with their contact information |
|Trigger|User chooses the “Sign up” option when prompted|
|Precondition|Open the app, not signed up|
|Postcondition|On success, user profile is created|
|Constraints|UserID must be unique, minimum length for UserID must be 8 characters, contact information must include a phone number and email address|
|Basic Flow|1. System prompts user with a sign up screen with space to fill in UserID, email address, phone number, and whether they are a patient or care provider <br/>2. User fills in UserID, email address, phone number, and their role. They then press the “Sign up” button <br/>3. System notifies user that account has successfully been created, and brings them to the main screen with them already logged in|
|Alternative Flow|_User Cancels_<br/> 1. System prompts user with a sign up screen with space to fill in UserID, email address, phone number, and whether they are a patient or care provider<br/> 2. User chooses “Cancel” option<br/> 3. System brings user back to main login screen|
|Exceptions|_Invalid information input_<br/> 2.1.1. User chooses the “Sign up” option<br/> 2.1.2. System indicates any incorrect fields<br/> 2.1.3. User edits incorrect fields and returns to step 2<br/>_Username not unique_<br/> 2.2.1. User chooses the “Sign up” option<br/> 2.2.2. System informs the user that the username is not unique, and asks them to try another<br/> 2.2.3. User edit username and returns to step 2|

<a name="up2"></a>
<br/>
Use Case 2:

|Type|Description|
|----|-----------|
|Addresses User Stories|US 03.02.01|
|Name|Edit Profile Contact Information|
|Actors|Patient, Care provider|
|Goal|Users can edit the contact information of their profile|
|Trigger|User chooses the “Edit Profile” option|
|Precondition|User Profile has been created, and is logged in|
|Postcondition|On success, contact information has been changed, within constraints|
|Constraints|Email address and phone number must be valid|
|Related Artifacts|US 03.01.01, US 03.01.03|
|Basic Flow|1. System prompts user with space to edit their contact information<br/> 2. User enters new contact information and selects “Save”<br/> 3. System indicates that contact information has been altered and returns to main screen|
|Alternative Flow|_User Cancels_<br/> 1. System prompts user with space to edit their contact information<br/> 2 User presses the back button<br/> 3. System brings user back to previous screen without altering contact information|
|Exceptions|_Contact information is invalid_<br/> 2.1. User chooses the “Save” option<br/> 2.1. System indicates any incorrect fields<br/> 2.1. User edits incorrect fields and returns to step 2|

<a name="up3"></a>
<br/>
Use Case 3:

|Type|Description|
|----|-----------|
|Addresses User Stories|US 03.03.01|
|Name|Retrieve Contact Information From Username|
|Actors|Patient, Care provider|
|Goal|Patients and Care providers can retrieve and see contact information whenever a username is shown|
|Trigger|User selects a different user’s username and navigates to “Contact info”|
|Precondition|Other user’s username is shown to current user|
|Postcondition|On success, contact information from username is retrieved and displayed|
|Includes|US 03.01.01, US 03.01.03|
|Basic Flow|1. System retrieves and displays the contact information of the selected username<br/> 2. User selects back button<br/> 3. System brings user back to previous screen|
|Alternative Flow||
|Exceptions||
