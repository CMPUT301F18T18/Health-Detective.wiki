# Use Cases

_Task Basics_ <br/>
[Use Case 1:](#tb1) US 01.01.01, 01.01.02, & 01.01.03: **Create New Problem** <br/>
[Use Case 2:](#tb2) US 01.02.01: **View List of Problems** <br/>
[Use Case 3:](#tb3) US 01.03.01: **Edit Problem** <br/>
[Use Case 4:](#tb4) US 01.04.01: **Delete Problem** <br/>
[Use Case 5:](#tb5) US 01.05.01 & 02.02.01: **Add a Record** <br/>

_Record Details_ <br/>
[Use Case 6:](#rd1) US 02.01.01: **View All Records of a Problem**  <br/>
[Use Case 7:](#rd6) US 02.05.01: **Add Title and Comment to Record**  <br/>
[Use Case 8:](#rd2) US 02.07.01 & 07.01.03: **Add Comment Records for Patient**  <br/>
[Use Case 9:](#rd3) US 02.08.01: **Add a Time-stamp** <br/>
[Use Case 10:](#rd4) US 02.09.01: **Consistent Photo Technique** <br/>
[Use Case 11:](#rd5) US 02.10.01: **Slideshow Mode** <br/>

_User Profile_ <br/>
[Use Case 12:](#up1) US 03.01.01, 03.01.02, 03.01.03: **Create User Profile** <br/>
[Use Case 13:](#up2) US 03.02.01: **Edit Profile Contact Information** <br/>
[Use Case 14:](#up3) US 03.03.01: **Retrieve Contact Information From Username** <br/>
[Use Case 15:](#up4) US 03.04.01, 03.05.01, 03.06.01, 03.07.01: **Account access through short code**<br />

_Searching_ <br/>
[Use Case 15:](#s1) US 04.01.01: **Search Problems** <br/>
[Use Case 16:](#s2) US 04.02.01: **Search Problems by Geo-location** <br/>
[Use Case 17:](#s3) US 04.03.01: **Search Problems by Body-location** <br/>

_Patient Assigned_ <br/>
[Use Case 18:](#pa) US 06.01.01: **View Assigned Patients** <br/>

_Care Provider_ <br/>
[Use Case 19:](#cp1) US 07.01.01: **Add Assigned Patients** <br/>
[Use Case 20:](#cp2) US 07.01.02: **Browse Patient Problems** <br/>

_Offline Behavior_ <br/>
[Use Case 21:](#ob) US 08.01.01: **Add and Edit Problems Offline** <br/>

_Photographs_ <br/>
[Use Case 22:](#p1) US 02.06.01, 09.01.01, 09.01.02, & 09.03.01: **Add a Photo** <br/>
[Use Case 23:](#p2) US 09.02.01: **View Photos** <br/>

_Geo-location and Maps_ <br/>
[Use Case 24:](#gl1) US 02.03.01 & 10.01.01: **Add a Geo Location to Record** <br/>
[Use Case 25:](#gl2) US 10.02.01 & 10.03.01: **View Geo Location for Record** <br/>

_Body-Locations_ <br/>
[Use case 26:](#bl1) US 02.04.01, 11.01.01, 11.02.01 & 11.03.01: **Add Body Location Photo(s)** <br/>
[Use case 27:](#bl2) US 11.04.01: **See Body Location** <br/>
[Use case 28:](#bl3) US 11.07.01: **Remove Body Location Photo** <br />

<a name="tb1"></a>
<br/>
Use case 1:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 01.01.01, 01.01.02, 01.01.03|
|Name|Create New Problem|
|Actors|Patient|
|Goal|Create a new problem with a title, a start date, and a description of the problem (optional)|
|Trigger|User selects “New Problem”|
|Precondition|User must be logged in|
|Postcondition|A problem is created and associated with the User|
|Includes|Edit Problem ([Use Case 3](#tb3))|
|Basic Flow|1. System creates a new problem with empty title and description fields within the users problem space. The start date is set by default to the current time<br/> 2. System implements Edit Problem Use Case.|
|Alternative Flow||
|Exceptions||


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
|Exceptions|_Unable to properly display problems_<br/>2.1 System warns user that some problems may be corrupted and could not be loaded<br/> 2.2 Return to 1|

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
|Basic Flow|1. User clicks on “edit problem”  for desired problem<br/> 2. System opens a second edit activity<br/> 3. User edits desired content and clicks “submit”<br/> 4. System updates problem information and returns to problem list activity|
|Alternative Flow|1. Add problem calls this Use Case<br/> 2. System opens a second edit activity<br/> 3. User edits desired content and clicks “submit”<br/> 4. System updates problem information and returns to problem list activity|
|Exceptions|_App crashes during update_<br/> 3.1 Revert to save data before updates made|
|Related Artifacts|[Use case 1](#tb1)|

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
|Exceptions|_User declines deletion_<br/> 3.1 Return to 1|
|Related Artifacts| [Use case 3](#tb3)|

<a name="tb5"></a>
<br/>
Use Case 5:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 01.05.01, US 02.02.01, US 11.05.01|
|Name|Add a Record|
|Actors|Patient|
|Goal|Add records such as photos, locations, and comments to a specific problem|
|Trigger|User selects the "+" Button|
|Precondition|User must be patient, and logged in. Problem must already exist|
|Postcondition|Record has been attached to a problem|
|Includes|Add a Photo ([Use case 22](#p1)), Add a Geo Location to Record ([Use case 24](#gl1)), Add Title and Comment to Record ([Use case 7](#rd6)), Add a Time-stamp ([Use case 9](#rd3)), Add Body Location ([Use case 26](#bl1))|
|Basic Flow|1. User selects problem they wish to add record too<br/> 2. System displays problems attributes<br/> 3. User selects “add record”<br/> 4. System displays “add record” activity<br/> 5. User adds desired information to the record and submits<br/> 6. System adds record to problem|
|Alternative Flow||
|Exceptions|_User cancels record addition_<br/> 3.1 Return to 2|

<a name="rd1"></a>
<br/>
Use Case 6:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 02.01.01|
|Name|View All Records of Problem|
|Actors|Patient, Care provider|
|Goal|View list of all records of problem|
|Trigger|Clicking on the record|
|Precondition|Problem must already exist|
|Postcondition|User can view records titles, description, photos, ect.|
|Constraints|User must be a patient|
|Basic Flow|1. User selects record<br/> 2. System opens a screen with all records of problem that user has added<br/> 3. User can scroll through each record and click on the records.|
|Alternative Flow||
|Exceptions||

<a name="rd6"></a>
<br/>
Use Case 7:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 02.05.01|
|Name|Add Title or Comment to Record|
|Actors|Patient|
|Goal|Supply optional spaces for patients to add comments and titles to their records|
|Trigger|User presses "Add a Record" or "Edit Record"|
|Precondition|Record must be in the process of being created, or already created|
|Postcondition|Title and/or comment field is updated|
|Basic Flow|1. System provides user with space to fill in a title and/or comment for their record<br/> 2. User fills these spaces as wanted, presses "Save"<br/> 3. System updates title and/or comment for record|
|Alternative Flow||
|Exceptions|_User cancels_<br/> 2.1 User decides they do not want to update and presses "Cancel"<br/> 2.2 System discards changes and returns user to previous screen|
|Related Artifact|[Use case 5](#tb5)|

<a name="rd2"></a>
<br/>
Use Case 8:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 02.07.01, 07.01.03|
|Name|Add Comment Records for Patient|
|Actors|Care provider|
|Goal|Care provider can add new comment records for the patient|
|Trigger|User selects "Add comment" button|
|Precondition|Problem must exist, must be care provider, must be on record they want to add comment too|
|Postcondition|A new comment record is added to the problem|
|Constraints|Patient must be a patient of the care provider|
|Basic Flow|1. Care Provider clicks on “add comment” button for the record they want<br/> 2. System opens dialog or section where user can type comment in<br/> 3. User adds comment<br/> 4. System saves comment to the record|
|Alternative Flow||
|Exceptions||

<a name="rd3"></a>
<br/>
Use Case 9:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 02.08.01|
|Name|Add a Time-stamp|
|Actors|Patient|
|Goal|Add a timestamp to record |
|Trigger|Add a Record|
|Precondition|A record has been created|
|Postcondition|New time-stamp is attached to record|
|Constraints|Cannot be in the future|
|Basic Flow|1. User clicks Add a Record<br/> 2. System prompts user to add a time<br/> 3. User picks a time to be attached to the record and hits add button<br/> 4. Systems adds chosen time to the record|
|Alternative Flow||
|Exceptions|_User does not want to choose alternative time_<br/> 3.1 System adds a default time in (current time)<br/> 3.2 Go to 4|
|Related Artifact|[Use case 5](#tb5)|

<a name="rd4"></a>
<br/>
Use Case 10:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 02.09.01|
|Name|Consistent Photo Technique|
|Actors|Patient|
|Goal|Provide a way for the user to be able to take consistent photos to show the evolution of a problem|
|Trigger|Add a Record|
|Precondition|Problem must already exist, old photo must be there |
|Postcondition|Picture has been taken and correctly lines up with previous pictures|
|Basic Flow|1. User clicks “add a photo to the record”<br/> 2. System  opens up camera and displays guiding lines<br/> 3. User takes photo<br/> 4. System confirms the user wants it<br/> 5. User adds photo|
|Alternative Flow||
|Exceptions|_There is no old photo in the system_<br/> 4.1 System will just save the photo without showing comparison|

<a name="rd5"></a>
<br/>
Use Case 11:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 02.10.01|
|Name|Slideshow Mode|
|Actors|Patient|
|Goal|Show a slideshow of the photos|
|Trigger|View photos, click on photo to enlarge and enter slideshow mode|
|Precondition|Must be on view photos|
|Postcondition|Photos are viewed in slideshow mode|
|Constraints|User can only go through however many photos they added to the record|
|Basic Flow|1. User clicks photo<br/> 2. System full screens photo “slideshow mode”<br/> 3. User can swipe back and forth through all the photos<br/> 4. System changes photo on screen based on which way user chooses (forwards/backwards)<br/> 5. User hits exit slideshow button<br/> 6. System goes back to records screen|
|Alternative Flow||
|Exceptions|_There are no photos added in the record_<br/> 2.1 System alerts the user there are no photos for slideshow mode<br/> 2.2 System exits out of slideshow mode<br/> _User gets to last photo_<br/> 4.1 System stays on last photo and doesn’t go forward any longer; can go backwards<br/> 4.2 Go to 3|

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
|Includes|Edit Profile Contact Information ([Use case 13](#up2))|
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
|Basic Flow|1. System prompts user with space to edit their contact information<br/> 2. User enters new contact information and selects “Save”<br/> 3. System indicates that contact information has been altered and returns to main screen|
|Alternative Flow|_User Cancels_<br/> 1. System prompts user with space to edit their contact information<br/> 2 User presses the back button<br/> 3. System brings user back to previous screen without altering contact information|
|Exceptions|_Contact information is invalid_<br/> 2.1 User chooses the “Save” option<br/> 2.2 System indicates any incorrect fields<br/> 2.3 User edits incorrect fields and returns to step 2|
|Related Artifacts|[Use case 12](#up1)|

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

<a name="up4"></a>
<br/>
Use Case 15:

|Type|Description|
|----|-----------|
|Addresses User Stories|US 03.04.01, 03.05.01, 03.06.01, 03.07.01|
|Name|Account access through short code|
|Actors|Patient, Care provider|
|Goal|All account interactions can use a short code|
|Trigger|User wants to access or share account|
|Precondition|User exists and has their short code|
|Postcondition|On success user gives phone or care provider access to their account|
|Basic Flow| 1. User gets their short code and inputs it on a device<br /> 2. System allows device/care provider to access their profile.|
|Alternative Flow| 1. User adds a device then logs out<br /> 2. System remembers this user as the last logged in user.<br /> 3. User reopens app<br /> 4. Device logs in as user|
|Exceptions||

<a name="s1"></a>
<br/>
Use Case 16:

|Type|Description|
|----|-----------|
|Addresses User Stories|US 04.01.01|
|Name|Search Problems|
|Actors|Patient, Care provider|
|Goal|Displays the list of problems associated with the logged in user containing all keywords, displaying results in order of descending date|
|Trigger|Search button is clicked|
|Precondition|User must be logged in|
|Postcondition|List of Problems containing all keywords|
|Constraints|1. Keywords must be a single word<br/> 2. Keywords cannot be larger than 100 characters|
|Basic Flow|1. Search icon in top bar is selected<br/> 2. Search box expands<br/> 3. Keywords are entered via a text-box<br/> 4. “Search” button is pressed<br/> 5. Problems are retrieved<br/> 6. Problems are displayed with Use Case 2<br/>|
|Alternative Flow||
|Exceptions|_Keyword cannot be found_<br/> 4.1 System notifies user that keyword cannot be found<br/> 4.2 Return to 3|


<a name="s2"></a>
<br/>
Use Case 17:

|Type|Description|
|----|-----------|
|Addresses User Stories|US 04.02.01|
|Name|Search Problems by Geo-location|
|Actors|Patient, Care provider|
|Goal|Displays the list of problems associated with the logged in user containing all keywords, displaying results in order of ascending distance from selected geolocation|
|Trigger|Search button is clicked and sort by geolocation is selected|
|Precondition|User must be logged in|
|Postcondition|List of Problems containing all keywords, sorted by ascending distance from selected geolocation|
|Extends|[Use Case 14](#s1)|
|Constraints|1. Keywords must be a single word<br/> 2. Keywords cannot be larger than 100 characters|
|Basic Flow|1. Search icon in top bar is selected<br/> 2. Search box expands<br/> 3. Keywords are entered via a text-box<br/> 4. “Search” button is pressed<br/> 5. Sort by geolocation button is pressed<br/> 6. Geolocation is selected by dialog<br/> 7. Problems are retrieved<br/> 8. Problems are displayed with Use Case 2<br/>|
|Alternative Flow||
|Exceptions|_Geo-location cannot be found_<br/> 4.1 System notifies user that keyword cannot be found<br/> 4.2 Return to 3|


<a name="s3"></a>
<br/>
Use Case 18:

|Type|Description|
|----|-----------|
|Addresses User Stories|US 04.03.01|
|Name|Search Problems by Body Location|
|Actors|Patient, Care provider|
|Goal|Displays the list of problems associated with the logged in user containing all keywords, displaying results in order of ascending distance from selected body location|
|Trigger|Search button is clicked and sort by body part is selected|
|Precondition|User must be logged in|
|Postcondition|List of Problems containing all keywords, in order of ascending distance from selected body part|
|Extends|[Use Case 14](#s1)|
|Constraints|1. Keywords must be a single word<br/> 2. Keywords cannot be larger than 100 characters|
|Basic Flow|1. Search icon in top bar is selected<br/> 2. Search box expands<br/> 3. Keywords are entered via a text-box<br/> 4. “Search” button is pressed<br/> 5. Sort by body location button is pressed<br/> 6. Body location is selected by dialog<br/> 7. Problems are retrieved<br/> 8. Problems are displayed with Use Case 2<br/>|
|Alternative Flow||
|Exceptions|_Body Location cannot be found_<br/> 4.1 System notifies user that keyword cannot be found<br/> 4.2 Return to 3|

<a name="pa"></a>
<br/>
Use Case 19:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 06.01.01|
|Name|View Assigned Patients|
|Actors|Care Provider|
|Goal|Display list of assigned patients|
|Trigger|Sign in|
|Precondition|Must be a care provider|
|Postcondition|Care provider’s patients are displayed|
|Basic Flow|1. Care provider signs into app<br/> 2. System opens list of assigned patients|
|Alternative Flow||
|Exceptions||

<a name="cp1"></a>
<br/>
Use Case 20:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 07.01.01|
|Name|Add Assigned Patients|
|Actors|Care Provider|
|Goal|Add new patient to assigned patients|
|Trigger|"Add Patient" button|
|Precondition|Must be a care provider|
|Postcondition|Care provider assigned to patient|
|Basic Flow|1. Care provider selects add patient<br/> 2. System prompts user to add patient information<br/> 3. Care provider adds patients information and clicks submit<br/> 4. System adds patient to Care providers list of patients|
|Alternative Flow|3.1 Care Provider cancels addition of patient<br/> 3.2 Return to previous screen|
|Exceptions||

<a name="cp2"></a>
<br/>
Use Case 21:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 07.01.02|
|Name|Browse patients problems|
|Actors|Care Provider|
|Goal|View patients problems|
|Trigger|Select patient care provider wishes to browse|
|Precondition|Must be a care provider, must be an assigned patient|
|Postcondition|Patient’s problems are retrieved and displayed to the Care provider|
|Basic Flow|1. User selects patient they wish to browse<br/> 2. System displays patients attributes|
|Alternative Flow||
|Exceptions||

<a name="ob"></a>
<br/>
Use Case 22:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 08.01.01|
|Name|Add and Edit Problems Offline|
|Actors|Patient|
|Goal|Allow the user to update problems offline, and have these updates synchronized when user comes back online|
|Trigger|User selects "Edit Problems" button|
|Precondition|User must be offline, problem must exist|
|Postcondition|Problem is updated locally and waits for connectivity to update on database|
|Includes|[Use case 1](#tb1), [Use case 3](#tb3), [Use case 4](#tb4)|
|Basic Flow|1. System presents user with problems screen<br/> 2. User adds new problem or edits existing one<br/> 3. System stores changes locally and notifies user that the changes with be made once connectivity is regained|
|Alternative Flow||
|Exceptions|_System unable to sync data_<br/> 1.1 System notifies user that and error has occurred and that the problem they added/edited will not be updated in the database|

<a name="p1"></a>
<br/>
Use Case 23:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 02.06.01, US 09.01.01, US 09.01.02, US 09.03.01|
|Name|Add a Photo|
|Actors|Patients|
|Goal|Upload a photo to be attached to a specific record|
|Trigger|US 01.05.01 (Add a Record), button|
|Precondition|Record must exist|
|Postcondition|Photo is attached to specific record|
|Constraints|Maximum of 10 photos per record, maximum size of 65535 bytes|
|Basic Flow|1. User indicates they wish to add a photo<br/> 2. System prompts for photo selection<br/> 3. User selects photo to add<br/> 4. System adds photo|
|Alternative Flow||
|Exceptions|_User cancels_<br/> 3.1 User decides to cancel photo addition<br/> 3.2 Return to previous screen|

<a name="p2"></a>
<br/>
Use Case 24:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 09.02.01|
|Name|View Photos|
|Actors|Patients, Care Provider|
|Goal|View photos of a record|
|Trigger|Click on a record|
|Precondition|Record must be specified, photo must be added to specified record|
|Postcondition|Photo appears|
|Basic Flow|1. User indicates they wish to view a photo<br/> 2. System finds and displays photo<br/> 3. User exits photo|
|Alternative Flow||
|Exceptions||

<a name="gl1"></a>
<br/>
Use Case 25:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 02.03.01, 10.01.01 |
|Name|Add a Geo Location to Record|
|Actors|Patients|
|Goal|Patient can add new geolocation for a record|
|Trigger|User click on the displayed map|
|Precondition|Record must exist or currently editing a new record |
|Postcondition|Geo location is saved under chosen record|
|Basic Flow|1. User clicks on map<br/> 2. User adds a new pin for location<br/> 3. User choose to save<br/> 4. System brings user back to record view. |
|Alternative Flow||
|Exceptions|_Cancel adding location_<br/> 1.1  User does not want to add geolocation for record<br/> 1.2 user clicks on area out of the the map<br/> 1.3 Return to previous screen|

<a name="gl2"></a>
<br/>
Use Case 26:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 10.02.01, US 10.03.01|
|Name|View Geo Location for Record|
|Actors|Patients, Care Provider|
|Goal|Patient and Care Provider view history geolocation for records on a map.|
|Trigger|User click on currently existing record|
|Precondition|Record exists|
|Postcondition|Display the clickable pin with geo information|
|Constraints|The record must have a geo location|
|Basic Flow|1. User opens map in an existing record<br/> 2. User clicks on a pin to view detail<br/> 3. User clicks on back button<br/> 4. System brings user back to the record|
|Alternative Flow||
|Exceptions||

<a name="bl1"></a>
<br/>
Use Case 27:

|Type|Description|
|----|-----------|
|Addressed User Stories|US 02.04.01, 11.01.01, 11.02.01, 11.03.01, 11.06.01, 11.08.01, 11.09.01|
|Name|Add Body Location Photo(s)|
|Actors|Patient|
|Goal|Create a reference to body locations for photos|
|Trigger|"Add a photo" Button|
|Precondition|Photo must exist, record must exist|
|Postcondition|Photo has a saved body location|
|Constraints|Body location photos should be stored on device|
|Basic Flow|1. User decides to add  body location photo(s)<br/> 2. System prompts for body area<br/> 3. User picks body area on image<br/> 4. System prompts for image selection<br/> 5. User picks image<br/> 6. System allows user to specify where on the picture the problem is<br/> 7. User adds label<br/> 8. System registers photo|
|Alternative Flow||
|Exceptions||

<a name="bl2"></a>
<br/>
Use Case 28:

|Type|Description|
|----|-----------|
|Addressed User Stories|11.04.01|
|Name|See Body Location|
|Actors|Patient|
|Goal|When viewing a body location, pictures pertaining to that body location are displayed|
|Trigger|View location|
|Precondition|Record and body location must exist|
|Postcondition|Body-Location picture appears|
|Basic Flow|1. User selects body location (on drawing) to view images relating to that body part<br/> 2. System brings up all body location photos related to the selected part<br/> 3. User selects body location photo<br/> 4. System displays photo along with where the problem occurs on the photo|
|Alternative Flow||
|Exceptions||

<a name="bl3"></a>
<br/>
Use Case 29:

|Type|Description|
|----|-----------|
|Addressed User Stories|11.07.01|
|Name|Remove Body Location|
|Actors|Patient|
|Goal|Remove a body location photo|
|Trigger|Remove location|
|Precondition|Record and body location must exist|
|Postcondition|Body-Location picture is deleted|
|Basic Flow|1. User selects body location (on drawing) to view images relating to that body part<br/> 2. System brings up all body location photos related to the selected part<br/> 3. User indicates to remove body location photo.|
|Alternative Flow||
|Exceptions||