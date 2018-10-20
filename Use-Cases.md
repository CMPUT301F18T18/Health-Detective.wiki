# Use Cases

_Task Basics_ <br/>
[Use Case 1:](#tb1) US 01.01.01, 01.01.02, & 01.01.03: Create New Problem <br/>
[Use Case 2:](#tb2) US 01.02.01: View List of Problems <br/>
[Use Case 3:](#tb3) US 01.03.01: Edit Problem Details <br/>
[Use Case 4:](#tb4) US 01.04.01: Delete Problem <br/>
[Use Case 5:](#tb5) US 01.05.01 & 02.02.01: Add a Record <br/>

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

<a name="tb1"></a>
<br/>
Use case 1:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 01.01.01|
|Name|Create New Problem|
|Actors|Patient|
|Goal|Create a new problem with a title, a start date, and a description of the problem (optional)|
|Trigger|User selects “New Problem”|
|Precondition|User must be logged in|
|Postcondition|A problem is created and associated with the User|
|Basic Flow|1. System creates a new problem with empty title and description fields within the users problem space. The start date is set by default to the current time<br/> 2. System implements Edit Problem Use Case.|
|Alternative Flow||
|Exceptions|_Failed to create problem exception_ <br/> 1. Notify user that the problem was not created and they should try again.|


<a name="tb2"></a>
<br/>
Use Case 2:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 01.02.01|
|Name|View List of Problems|
|Actors|Patient|
|Goal|Displays the list of problems associated with the logged in user.|
|Trigger|Sign in|
|Precondition|User must be logged in. Must be a patient|
|Postcondition|Problems are displayed on screen|
|Basic Flow|1. User logs in<br/> 2. System requests the list of problems associated with user, from local database or cloud<br/> 3. System displays list of problems|
|Alternative Flow||
|Exceptions|_Unable to properly display problems_<br/>1. System warns user that some problems may be corrupted and could not be loaded|

<a name="tb3"></a>
<br/>
Use Case 3:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 01.03.01|
|Name|Edit Problem|
|Actors|Patient|
|Goal|Take user input for title description and start date and overwrite problems existing data|
|Trigger|User selects "Edit Problem" Button|
|Precondition|Problem must already exist, User must be logged in|
|Postcondition|Details have been updated for problem|
|Constraints|Problem title max 30 characters<br/> Problem description max 300 characters|
|Related Artifacts|Add Problem|
|Basic Flow|1. User clicks on “edit problem”  for desired problem<br/> 2. System opens a second edit activity<br/> 3. User edits desired content and clicks “submit”<br/> 4. System updates problem information and returns to problem list activity|
|Alternative Flow|1. Add problem calls this Use Case<br/> 2. System opens a second edit activity<br/> 3. User edits desired content and clicks “submit”<br/> 4. System updates problem information and returns to problem list activity|
|Exceptions|3. App crashes during update<br/> 3.1 Revert to save data before updates made|

<a name="tb4"></a>
<br/>
Use Case 4:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 01.04.01|
|Name|Delete Problem|
|Actors|Patient|
|Goal|Deletes a problem from the user’s collection of problem’s|
|Trigger|User presses the “Delete” button|
|Precondition|User must be logged in, Problem must be part of user’s problem collection|
|Postcondition|Selected problem is removed from the database |
|Basic Flow|1. User selects “delete” on desired problem<br/> 2. System prompts users to confirm deletion<br/> 3. User confirms deletion<br/> 4. System removes problem from users collection of problems|
|Alternative Flow||
|Exceptions|3. User declines deletion<br/> 3.1 Return to 1|

<a name="tb5"></a>
<br/>
Use Case 5:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 01.05.01, US 02.02.01|
|Name|Add a Record|
|Actors|Patient|
|Goal|Add records such as photos, locations, and comments to a specific problem|
|Trigger|User selects the "+" Button|
|Precondition|User must be patient, and logged in. Problem must already exist|
|Postcondition|Record has been attached to a problem|
|Includes|Add a Photo, Add a Location, Add a Geolocation, Add a Comment, Add a Title|
|Basic Flow|1. User selects problem they wish to add record too<br/> 2. System displays problems attributes<br/> 3. User selects “add record”<br/> 4. System displays “add record” activity<br/> 5. User adds desired information to the record and submits<br/> 6. System adds record to problem|
|Alternative Flow||
|Exceptions|3. User cancels record addition<br/> 3.1 Return to 2|


Use Case 5:

|Type|Description|
|----|-----------|
|Addressed User Stories||
|Name||
|Actors||
|Goal||
|Trigger||
|Precondition||
|Postcondition||
|Basic Flow||
|Alternative Flow||
|Exceptions||

<a name="up1"></a>
<br/>
Use Case 12:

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
Use Case 13:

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
Use Case 14:

|Type|Description|
|----|-----------|
|Addresses User Stories|US 03.03.01|
|Name|Retrieve Contact Information From Username|
|Actors|Patient, Care provider|
|Goal|Patients and Care providers can retrieve and see contact information whenever a username is shown|
|Trigger|User selects a different user’s username and navigates to “Contact info”|
|Precondition|Other user’s username is shown to current user|
|Postcondition|On success, contact information from username is retrieved and displayed|
|Basic Flow|1. System retrieves and displays the contact information of the selected username<br/> 2. User selects back button<br/> 3. System brings user back to previous screen|
|Alternative Flow||
|Exceptions||
