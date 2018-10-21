* Done by William, Joey, and Yuezhou<br><br>
Requirements Specification:
Describe, using detailed textual use cases, the tasks for using the application. For easier reference (such as in planning), number the use cases. This information will likely evolve and should be maintained up-to-date in your team wiki throughout the project.

|Type|Description|
|----|-----------|
|ID| 01.01.01 |
|Name| Record a problem |
|Actors| Patient |
|Description| Patient records their problems, each denoted with a title, date started, and a brief description.|
|Related Use Cases| 01.01.02 |
|Pre-condition|Patient is logged in|
|Post-condition|Problem is created, and a record corresponding to it is created|
|Trigger| Patient presses the create record button on the home page |
|Basic Flow| 1. Program shows a body map <br> 2. Patient selects a point on the body map <br> 3. Patient presses continue <br> 4. A new screen is shown, allowing the user to enter a record title, problem name, description, images, and a geo location. The title is auto-filled based on the clicked body location but can be edited. <br> 5. Patient enters record title, problem name, description,geo location and images. <br> 6. Patient presses the save button <br> 7. The problem and record is saved in the server|
|Sub flow| 3.1. User press add ‘+’ on image <br>  3.12. A new intent is created, allowing user to choose image<br> 3.13. Image is included in the request|
|Exceptions| 1. Number of title characters hits max length (30 characters).<br> 2. Number of description characters hits max length (300 characters). <br>3. The patient have no internet access |
|Alternate Flow| E1. The textbox for title prevents the user from entering any more characters. <br> E2. The textbox for description prevents the user from entering any more characters. <br> E3. The request is saved in a temporary file <br> 1. App prompt a message “Record will be created once internet connection is established”<br> 2. User press “ok” <br> 3. Return user to main screen <br> 4. Application wait for internet connection <br> 5. Once internet established, record and problem is added to the server <br> 6. The temporary file will be deleted from user system.| 


|Type|Description|
|----|-----------|
|ID| 01.02.01 |
|Name| See a list of problems |
|Actors| Patient |
|Description|Patients can see a list of their problems, with their titles, dates, and number of records.|
|Related Use Cases| 01.01.01 |
|Pre-condition|Patient is logged in|
|Post-condition|Show a list of problems|
|Trigger| Click on history button in the navigation bar|
|Basic Flow| 1. System shows a list view of their problems, which includes titles, dates, and number of records in that problem. The list is sorted by the most recent date of a record for a problem in descending order.|

|Type|Description|
|----|-----------|
|ID| 01.03.01 |
|Name| Patient edit details of their problem |
|Actors| Patient |
|Description|Patient can edit the details for any one of their problems.|
|Related Use Cases| 01.02.01 |
|Pre-condition|Patient is logged in, and patient is viewing that particular record|
|Post-condition|Edited details for a record are stored in the system.|
|Trigger| User clicked on the edit button after selecting a record. |
|Basic Flow| 1. Patient selects the “modify” button. <br> 2. The record is loaded to the record creation screen, with record details already filled<br>3. Patient edits the detail from there.<br> 4. Patient clicks the “save” button <br> 5. The old record is modified to the details entered by the patient<br>6. <br>7.The application shows the edited record.|
|Exception| 1. Record does not meet all necessary requirements.|
|Alternate Flow| E1.1 System notifies user that the requirements are not all met and does not save to database. <br> E1.2 System redirects user to edit page, so the page does not change. |


|Type|Description|
|----|-----------|
|ID| 01.04.01 |
|Name| Patient delete their problem |
|Actors| Patient |
|Description|Patient can delete a problem of theirs.|
|Related Use Cases| 01.02.01 |
|Pre-condition| User is logged in and viewing the history of problems|
|Post-condition| Record is deleted from the database. |
|Trigger||
|Basic Flow| 1.The patient chooses the "delete" button next to the problem, the program will ask for confirmation<br> 2. The problem and its records are deleted from the database and removed from the list. <br>3. Display the updated history|

|Type|Description|
|----|-----------|
|ID| 01.05.01 |
|Name| Add records to problem |
|Actors| Patient |
|Description|Patient can add records to one of their problems.|
|Related Use Cases| 01.01.01 , 01.02.01 |
|Pre-condition|User is logged in and viewing the history of problems|
|Post-condition| A new record is added to the problem in the database.|
|Trigger||
|Basic Flow| 1. The patient chooses the "add record" option in the problem<br> 2. Navigate user to 01.01.01, with no title needed<br>3. Display the updated history, with count incremented by 1 in that problem|

|Type|Description|
|----|-----------|
|ID| 01.06.01 |
|Actors| Patient|
|Description|Patient can add an existing picture to one of their problems.|
|Related Use Cases| 1.01.01 |
|Pre-condition| User is logged in and creating or editing a problem.|
|Post-condition| Photo is added to record and stored in the system.|
|Basic Flow| 1. Click on the add photo button <br> 2. A list of the patients photos on the device load <br> 3. The patient clicks the wanted photo and confirms. |
|Exception| Photo too large (> 65536 bytes) | 
|Alternate Flow| 1. System fails to add photo. <br> 2. System notifies user that the photo is too large. <br> 3. System redirects to choose photo page. |

|Type|Description|
|----|-----------|
|ID| 01.07.01 |
|Actors| Patient|
|Description| Patient can take a photo to add to one of their problems.| 
|Related Use Cases| 1.01.01, 1.06.01|
|Pre-condition| User is logged in and creating or editing a problem.|
|Post-condition| System updates record by adding a picture. |
|Basic Flow| 1. Click take photo button. <br> 2. System loads the camera. <br> 3. The patient can take a photo and then confirm. <br> 4. The system saves the photo. <br> 5. The system loads the previous screen, the user may add more photos if they would like to|
|Exception| 1. Photo file size exceeds 65536 bytes. |
|Alternate Flow| E1.1 System notifies user that the photo is too big. <br> E1.2 System prompts user to choose another photo. |

|Type|Description|
|----|-----------|
|ID| 01.08.01 |
|Actors| User| 
|Description|The user can enter their username and password and enter the system.|
|Related Use Cases| None|
|Pre-condition| App is open.|
|Post-condition| User is logged in.|
|Basic Flow| 1. User enters username in correct text box. <br> 2. User enters password in correct text box. <br> 3. System navigates either to a page that asks whether the user is a care provider or patient (if the username is linked to an account with both) or directly to the short history page. |
|Exceptions| 1. Username and/or password is incorrect. <br> 2. Account does not exist. |
|Alternate Flow| E1.1 System notifies user that they entered an incorrect username and password. <br> E1.2 System redirects user to sign-in page. <br><br> E2.1 System notifies user that the account with the selected username does not exist. <br> E2.2 System redirects user to the sign-in page.|

|Type|Description|
|----|-----------|
|ID| 01.09.01 |
|Actors| User|
|Description| User wishes to create an account.|
|Related Use Cases| 1.08.01|
|Pre-condition| App is open and create account button is clicked.|
|Post-condition| Create account page is loaded.|
|Basic Flow| 1. User clicks on create account button. <br> 2. System redirects to the create account page.| 

|Type|Description|
|----|-----------|
|ID| 01.10.01 |
|Actors| User| 
|Description| User enters their info and creates an account.|
|Related Use Cases| 1.08.01, 1.09.01|
|Pre-condition| Create account page is loaded. |
|Post-condition| Account is added to the database.|
|Basic Flow| 1.User enters their username into the correct text box. <br> 2. User enters their full name into the correct text box. <br> 3. User enters their email into the correct text box. <br> 4. The user enters their phone number into the correct text box. <br> 5. The user enters their password into the correct text box. <br> The user selects whether they are a patient or care provider. <br> 6. The user clicks on the create button. <br> 7. System notifies user that the account was created successfully. <br> 8. System adds the account to the database. <br> 9. System redirects to the sign-in page. |
|Exceptions| 1. One of the 5 requirements (username, full name, email, phone number, password) are not provided. <br> 2. Account creation fails due to the account already existing. <br> 3. Account creation fails due to not meeting password requirements (at least 8 characters long, at least 1 small letter, 1 capital letter, and 1 symbol). <br> 4. Account creation fails due to not reaching username requirements (not at least 8 characters long).|
|Alternate Flow| E1.1 System notifies user that the requirements for account creation were not all entered. <br> E1.2 System redirects user to create account page. <br><br> E2.1 System notifies user that the account already exists. <br> E2.2 System redirects user to create account page. <br><br> E3.1 System notifies user that the requirements for the password were not met. <br> E3.2 System redirects user to create account page. <br><br> E4.1 System notifies user that the requirements for the username were not met. <br> E4.2 System redirects user to create account page. |

|Type|Description|
|----|-----------|
|ID| 02.01.01 |
|Name| See a list of problems |
|Actors| User|
|Description| A patient or care provider can view all the records for a given problem, including its title, description, photo, etc.|
|Related Use Cases| 01.02.01, 07.01.01|
|Pre-condition| User is logged in and clicked history button.|
|Post-condition| All records for a problem are listed. |
|Trigger|User click on the problem in 01.02.01 or 07.01.01| 
|Basic Flow| 1. It display a listview of record for the problem, and it include title,description,photo,etc of the record |

*
|Type|Description|
|----|-----------|
|ID| 02.03.01 |
|Name| Select location on record|
|Actors| Patient|
|Description|A records can have a geo-location.|
|Related Use Cases| 01.01.01 ,01.05.01|
|Pre-condition| User is logged in and |
|Post-condition||
|Trigger|The patient is creating/editing a record| 
|Basic Flow|1. User presses "set location" button <br> 2. System opens PlacePicker, and patient chooses a location <br> 3. System returns to application <br> 4. User clicks add/save button. <br> 5. System stores the information in the database. <br> 6. System navigates to next page. |


|Type|Description|
|----|-----------|
|ID| 02.04.01 |
|Name| Select body location on record|
|Actors| Patient|
|Description|All records can have a body-location.|
|Related Use Cases| 01.01.01 ,01.05.01|
|Pre-condition| User is logged in and select body location button clicked.|
|Post-condition| Body location added to record and stored in system.|
|Trigger|The patient is creating/editing a record| 
|Basic Flow|1. User choose a body location from the body map<br> 2. Press add/save button.|

|Type|Description|
|----|-----------|
|ID| 02.05.01 |
|Name| Set title and comment for record|
|Actors| Patient|
|Description|Patient records can have a title and comment.|
|Related Use Cases| 01.01.01 ,01.05.01|
|Pre-condition| User is logged in and creating or editing a record.|
|Post-condition| Title and comment for a record are stored in the system.|
|Trigger|The patient is creating/editing a record| 
|Basic Flow|1. User entered the title and comment<br> 2. Press add/save button.|
|Sub Flow| 1. User didn't enter title or comment (or both) <br> 2. The field that is not set are "Empty" by default|

|Type|Description|
|----|-----------|
|ID| 02.06.01 |
|Name|Same as 01.05.01|
|Actors| Patient|
|Description|As a patient, records can have a photo.|
|Related Use Cases| 01.01.01 ,01.05.01|
|Pre-condition| User is logged in and creating or editing a problem.|
|Post-condition| Photo is added to the record.|
|Trigger|The patient is creating/editing a record| 
|Basic Flow|1. User can press the camera icon and add in new photos<br> 2. Press add/save button.|
|Sub Flow| 1. User didn’t choose to add a photo <br> 2. The record will not have a photo associated with it.|


|Type|Description|
|----|-----------|
|ID| 02.07.01 |
|Name|Care provider add comment record|
|Actors| Care provider|
|Description|Care providers can add new comment records to a problem for their patients.|
|Related Use Cases| 02.01.01|
|Pre-condition| Care provider is logged in and viewing a problem.|
|Post-condition| Care provider’s comment is added to the record. |
|Trigger|The care provider is browsing the problem in 02.01.01| 
|Basic Flow|1.Care provider has to view a patient's profile. <br> 2. Care provider navigates to the problems tab. <br> 3. Care provider hovers and holds the problem <br> 2. Select "add comment record" <br>3. Enter the comment <br> 4. Press the add button, the comment will be added as well as the name of the care provider|

|Type|Description|
|----|-----------|
|ID| 02.08.01 |
|Name|Record have timestamp|
|Actors|Patient|
|Description| records have a timestamp.|
|Related Use Cases| 01.01.01 ,01.05.01|
|Pre-condition| User is logged in and adding a record.|
|Post-condition| Time of occurrence is stored in the record.|
|Trigger|User presses the add/save button after filling in information for the record| 
|Basic Flow|1. The system gets the current time <br> 2. Time is added to the record|


|Type|Description|
|----|-----------|
|ID| 02.09.01 |
|Name| Consistent photos|
|Actors|Patient|
|Description|As a patient, I want some method of helping me take consistent photos, so that when I show the doctor any progression such as the growth of a mole is evident.|
|Related Use Cases| 1.06.01, 10.7.01|
|Pre-condition| User logged in and editing/creating a record.|
|Post-condition| Photo added to record|
|Trigger| Add photo button. Or slide show trigger clicked| 
|Basic Flow|1. The user is allowed to take multiple pictures of an area. <br> 2. To demonstrate the process of the problem, the slideshow mode will gather all pictures pertaining to the problem and demonstrate them in a slideshow.|
|Alternative/Exceptional Flow| 1. If there are no pictures, then the slideshow feature will display a popup saying so|

|Type|Description|
|----|-----------|
|ID| 02.10.01 |
|Name|I have no idea what this means|
|Actors|Patient, Care provider|
|Description|A slideshow mode whereby photo records of a problem can be browsed by clicking.|
|Related Use Cases| 01.02.01, 07.01.01|
|Pre-condition| User logged in and viewing the history|
|Post-condition| User views a slideshow.|
|Trigger|The user is browsing the list of problem of the patient| 
|Basic Flow| 1. Touch and hold at the problem <br> 2. Select "Slideshows" <br> 3. Shows the first image in the problem <br> 4. User click the image <br> 5. Next Image is shown <br> 6. Repeat step 4,5 until the last image <br> 7. User returns to the a screen containing a list of problems of the patient|

*DISCUSS THIS WITH UI GROUP (NOT IN UI)*

|Type|Description|
|----|-----------|
|ID|  03.01.01|
|Name|Patient profile requirement|
|Actors|Patient|
|Description|Patient profile have unique userid and contact information.|
|Related Use Cases|01.09.01,01.10.01|
|Pre-condition| Userid and contact info must not already be in the database.|
|Post-condition| The user will granted a unique userid and contact information.|
|Trigger|| 
|Basic Flow|!!!!Same as 01.10.01|
|Sub Flow|  |
|Alternative/Exceptional Flow| |


|Type|Description|
|----|-----------|
|ID|03.01.03|
|Name|Contact info for patient|
|Actors|Patient|
|Description|Patients want the contact information to include an email address and a phone number.|
|Related Use Cases|01.09.01,01.10.01|
|Pre-condition| User logs in and edits patient information.|
|Post-condition| System updates to store the new information.|
|Trigger| User decides to create an account and fill in the data there or edit it later from an account tab.| 
|Basic Flow|1. User enters email address and phone number <br> 2.Create account button is pressed <br> 3. Contact is saved|

|Type|Description|
|----|-----------|
|ID|03.02.01|
|Name|Patient edit contact|
|Actors|Patient|
|Description|As a patient can edit the contact information in my profile.|
|Related Use Cases|...|
|Trigger|...| 
|Basic Flow|1. Patient click user button on main screen <br> 2. New screen is displayed, showing the contact of patient <br> 3. User can edit the info by clicking on the edit text <br> 4. Patient click "save" button <br> 5. Patient contact is saved|


|Type|Description|
|----|-----------|
|ID|03.03.01|
|Name|Display contact info corresponded to the user|
|Actors|Patient, Care provider |
|Description|Whenever a username is shown, be able to retrieve and see its corresponding contact information.|
|Related Use Cases||
|Trigger|When the user's account is clicked on| 
|Basic Flow|1.User click on a username of user A<br> 2. A new activity is created, showing the contact info for user A|

|Type|Description|
|----|-----------|
|ID| 04.01.01|
|Name|Search problem/record by keyword|
|Actors|Patient, care provider|
|Description|patient or care provider can specify a set of keywords, and search for all problems or records that contains all the keywords.|
|Related Use Cases|04.02.01|
|Pre-condition| User is logged in and on history page.|
|Post-condition| System displays all records with the search term.|
|Trigger| Entering a term in the search textbox on the history page.| 
|Basic Flow|1. User enters the keywords, each delimited by a comma <br> 2. User clicks the search button <br> 3. System displays a list of problem that contain the keywords or problem that have record contain the keywords|


|Type|Description|
|----|-----------|
|ID|04.02.01|
|Name|Search problem/record by geolocation|
|Actors|Patient, Care provider|
|Description|Patient or care provider can specify a set of keywords, and search for all problems or records that are near a particular Geo-location.|
|Related Use Cases|04.01.01|
|Pre-condition| User is logged in and on the map page.|
|Post-condition| System displays all records with the search location.|
|Trigger| Location entered into the search bar.| 
|Basic Flow|1. User click on the "map" button next to search bar <br> 2. GeoPicker is opened <br> 3.User pick a location and return back to application <br> 4. User clicks the search button <br> 5. Display a list of problem that contain the keywords or problem that have record contain the keywords, and they have to be within 1km of the location|

|Type|Description|
|----|-----------|
|ID| 04.03.01|
|Name|Search by body-location|
|Actors|Patient, Care-provider|
|Description|patient or care provider, I want to specify a set of keywords, and search for all problems or records that are near a particular body-location.|
|Related Use Cases|04.02.01,04.01.01|
|Pre-condition| User is logged in and creating/editing a record.|
|Post-condition| System stores the selected body part in the record.|
|Trigger| User clicks on add body part button.| 
|Basic Flow|1.User clicked on the "body" button next to the search bar <br> 2. A new activity is created showing an body part <br> 3. User chooses a body part <br> 4. User press continue <br> 5. Back to search/main screen <br> 6. User press search <br> 7. Display a list of problem that fit the other requirement in the search, and they have to indicate this body location|


|Type|Description|
|----|-----------|
|ID|04.04.01  |
|Name|Log Out|
|Actors|User|
|Description|The user can click on the user button in the bottom right corner of the screen to log out and be redirected to the sign in page. |
|Related Use Cases| 01.08.01|
|Pre-condition| User is logged in|
|Post-condition| System logs the user out and returns to the page shown upon opening the app.|
|Trigger|User button clicked| 
|Basic Flow|1. System logs the user out. <br> 2. System redirects to sign-in page.|


|Type|Description|
|----|-----------|
|ID| 04.05.01 |
|Name| Home page.|
|Actors| User|
|Description| Clicking on the home button redirects the user to the page with the short version of the history list and the create record button. |
|Related Use Cases| 02.01.01|
|Pre-condition| User is logged in.|
|Post-condition| System loads the first page shown upon logging in.|
|Trigger| Home button clicked | 
|Basic Flow| 1. System redirects to the first page shown after signing in.|


|Type|Description|
|----|-----------|
|ID| 04.06.01 |
|Name| History Button|
|Actors| User|
|Description| Clicking on the history button loads a page where the patient’s entire history can be viewed, searched, and edited. |
|Related Use Cases| 02.01.01|
|Pre-condition| User is logged in.|
|Post-condition| System loads the history page.|
|Trigger| History button clicked.| 
|Basic Flow| 1. System redirects to a more complicated history page, it will show all problems, associated records, as well as the details of said records.|

|Type|Description|
|----|-----------|
|ID|06.01.01 |
|Name|View list of patients|
|Actors|Care provider|
|Description|Care provider can view a list of patients|
|Related Use Cases||
|Trigger|Care provider clicks on the patients navigation bar| 
|Basic Flow| 1. The Care provider switches to the Patients navigation bar. <br>2. All patients of the care provider are provided in a list view.|
|Sub Flow|  |
|Alternative/Exceptional Flow| |

|Type|Description|
|----|-----------|
|ID|07.01.01 |
|Name|Assign patients|
|Actors|Care provider|
|Description|Care provider can add patients that they are assigned to.|
|Related Use Cases||
|Trigger|Care provider presses the Add Patients button on the home page| 
|Basic Flow|1. Care provider presses Add patients. <br>2. Care provider searches by the name or userid of a patient. <br> 3.Care provider clicks on a patient profile. <br> 4. Care provider then sends a request and message to the patient.|
|Sub Flow|  |
|Alternative/Exceptional Flow| |

|Type|Description|
|----|-----------|
|ID|07.01.02 |
|Name|View patients problem|
|Actors|Care provider|
|Description|Care provider can view assigned patients problem.|
|Related Use Cases|06.01.01|
|Trigger|Care provider clicks a patient's profile, only those that are assigned to them| 
|Basic Flow|1. Care provider clicks on the patients profile. <br> 2. The full problem history of the patient is then displayed as a list view.|
|Sub Flow|  |
|Alternative/Exceptional Flow| |

|Type|Description|
|----|-----------|
|ID|07.01.03 |
|Name|Comment on patient' problem|
|Actors|Care provider|
|Description|Care provider can add comment records to their patient' problem.|
|Related Use Cases||
|Trigger|Refer to Basic Flow of 07.01.02| 
|Basic Flow|1. Refer to steps in 07.01.02 <br>2. Care provider clicks on a specific problem and record. <br>3. The care provider can then add a comment to the record. <br> 4. The care provider can save the changes.|
|Sub Flow|  |
|Alternative/Exceptional Flow| |

*************************
|Type|Description|
|----|-----------|
|ID|08.01.01 |
|Name|Add/edit while offline|
|Actors|Patient|
|Description| Patient can add or edit problems and records while off the network, and have these changes synchronized once patient regain connectivity.|
|Related Use Cases||
|Trigger|Patient makes any changes to a record or creates a new one|
|Pre-condition|The patient is offline| 
|Basic Flow|1. Patient add/edit problem <br> 2. Program prompt a message "will be added once reconnected to server" <br> 3. Return patient to Program <br> 4.save the request in a file <br> 5. Wait for reconnection <br> 6. Send the request to the server <br> 7. Record create/modified in the server|


|Type|Description|
|----|-----------|
|ID|09.01.01 |
|Name|Attach photograph to an existing record|
|Actors|Patient|
|Description|Patient can attach one or more photographs as further viewable details to a record of their.|
|Related Use Cases||
|Trigger|User decides to add a new photo to an existing record.| 
|Pre-condition|Patient is logged in|
|Post-condition|Photo is attached to the record|
|Basic Flow|1. Touch and hold the record <br> 2. Choose attach photo option <br> 3. A new intent is created, letting patient choose a file<br> 4. User chooses an image <br> 5. The image is added to the record<br> 6. User return to the original screen|
|Sub Flow| |
|Alternative/Exceptional Flow||


| Type|Description|
|------|---------------| 
|ID| 10.01.01 |
|Name| AddGeoLocation|
|Actors| Patient||
|Description| When creating or editing a record, the patient can specify a location where the problem happened. |
|Related Use Cases| None |
|Pre-condition|Patient is logged in and creating or editing a record. Location services are enabled.|
|Post-condition| Geolocation is added to the record|
|Trigger| |
|Basic Flow| 1. System redirects to a map. <br> 2. User selects location on the map. <br> 3. User clicks confirm. <br> 4. System stores the location in the database. <br> 5. System redirects user to the previous page. |

| Type|Description|
|------|---------------| 
|ID| 10.01.02 |
|Name| ViewGeoLocation|
|Actors| Patient, Care Provider|
|Description| When viewing previous records, the user can view the location that the problem occurred.  |
|Related Use Cases| 10.01.01 | 
|Pre-condition| Patient is logged in and selected edit on a record|
|Post-condition| Geolocation has been added to an edited record|
|Trigger| Clicking on the view location button.|
|Basic Flow| 1. System redirects to a map. <br> 2. System displays the location specified on the record. |

| Type|Description|
|------|---------------| 
|ID| 10.01.03 |
|Name| ViewAllGeoLocation|
|Actors| Patient, Care Provider|
|Description| When viewing the history of problems, the user can see a map where all problems are marked on it. |
|Related Use Cases| 10.01.01, 10.01.02 |
|Pre-condition| User is logged in and on history page.|
|Post-condition| The list of all geolocations shown on a map for a patient’s problems.|
|Trigger| Clicking on the all locations button.|
|Basic Flow| 1. System redirects to a map. <br> 2. System searches for all geolocations on all problems for the patient. <br> 3. System shows the locations on the map. |

|Type|Description|
|----|-----------|
|ID|11.01.01 |
|Name|Attach photograph to an existed record|
|Actors|Patient|
|Description|Patient can attach one or more photographs as further viewable details to a record of their.|
|Related Use Cases||
|Trigger|| 
|Pre-condition|Patient is login|
|Post-condition|Photo is attached to the record|
|Basic Flow|1. Touch and hold at the record <br> 2. Choose attach photo option <br> 3. A new intent is created, letting patient choose a file<br> 4. User chooses an image <br> 5. The image is added to the record<br> 6. User is returned to the original screen|
|Sub Flow| |
|Alternative/Exceptional Flow||



Note:
US 09.01.02 is included as an alternative flow  of 09.01.01
US 08.01.01 is included as an exception,alternative flow of 01.01.01
