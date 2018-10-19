
| Type|Description|
|------|---------------| 
|ID| 10.01.01 |
|Name| AddGeoLocation|
|Actors| Patient||
|Description| When creating or editing a record, the patient can specify a location that the problem happened. |
|Related Use Cases| None |
|Pre-condition|Patient is login|
|Post-condition||
|Trigger| |
|Basic Flow| 1. System redirects to a map. <br> 2. User selects location on the map. <br> 3. User clicks confirm. <br> 4. System stores the location in the database. <br> 5. System redirects user to the previous page. |

| Type|Description|
|------|---------------| 
|ID| 10.01.02 |
|Name| ViewGeoLocation|
|Actors| Patient, Care Provider|
|Description| When viewing previous records, the user can view the location that the problem occurred.  |
|Related Use Cases| 10.01.01 | 
|Pre-condition||
|Post-condition||
|Trigger| Clicking on the view location button.|
|Basic Flow| 1. System redirects to a map. <br> 2. System displays the location specified on the record. |

| Type|Description|
|------|---------------| 
|ID| 10.01.03 |
|Name| ViewAllGeoLocation|
|Actors| Patient, Care Provider|
|Description| When creating or editing a record, the patient can specify a location that the problem happened. |
|Related Use Cases| 10.01.01, 10.01.02 |
|Pre-condition||
|Post-condition||
|Trigger| Clicking on the add location button.|
|Basic Flow| 1. System redirects to a map. <br> 2. User selects location on the map. <br> 3. User clicks confirm. <br> 4. System stores the location in the database. <br> 5. System redirects user to the previous page. |
|


Requirements Specification:
Describe, using detailed textual use cases, the tasks for using the application. For easier reference (such as in planning), number the use cases. This information will likely evolve and should be maintained up-to-date in your team wiki throughout the project.

|Type|Description|
|----|-----------|
|ID| 01.01.01 |
|Name| Record a problem |
|Actors| Patient |
|Description| Patient record their problems, each denoted with a title, date started, and a brief description.|
|Related Use Cases| 01.01.02 |
|Pre-condition|Patient is login|
|Post-condition|Problem is created, and a record corresponding to it is created|
|Trigger| Patient press create record button on the main screen |
|Basic Flow| 1. Program show an body image <br> 2. Patient select a point on body location <br> 3. Patient press continue <br> 4. A new screen is shown, allowing user to enter record title, problem name, description, and images, geo location <br> 5. Patient enter record title, problem name, description,geo location and images. <br> 6. Patient press record button <br> 7. The problem and record is saved in the server|
|Sub flow| 3.1. User press add ‘+’ on image <br>  3.12. A new intent is created, allowing user to choose image<br> 3.13. Image is included in the request
|Exceptions| 1. Number of title characters hits max length (30 characters). <br> 2. Number of description characters hits max length (300 characters). <br>3. The patient have no internet access |
|Alternate Flow| E1. The textbox for title prevents the user from entering any more characters. <br>
E2. The textbox for description prevents the user from entering any more characters. 
<br>E3. The request is saved in a temporary file <br>   1. App prompt a message “Record will be created once internet connection is established”<br>  2. User press “ok” <br>   3. Return user to main screen<br>   4. Application wait for internet connection <br>  5. Once internet established, record and problem is added to the server <br>   6. The temporary file will be deleted from user system.| 

*
|Type|Description|
|----|-----------|
|ID| 01.02.01 |
|Name| See a list of problems |
|Actors| Patient |
|Description|Patients can see a list of their problems, with their titles, dates, and number of records.|
|Related Use Cases| 01.01.01 |
|Pre-condition|Patient is login|
|Post-condition|Show a list of problems|
|Trigger| Click on history button|
|Basic Flow| 1. Application It show a listview of their problems, which includes titles, dates, and number of records.|

|Type|Description|
|----|-----------|
|ID| 01.03.01 |
|Name| Patient edit details of their problem |
|Actors| Patient |
|Description|Patient can edit the details for any one of their problems.|
|Related Use Cases| 01.02.01 |
|Pre-condition|Patient is login, and patient is viewing that particular record|
|Post-condition||
|Trigger|. |
|Basic Flow| 1. Patient selects the “modify” button. <br> 2. The record is loaded to the record creation screen, with record detail already filled<br>3. Patient edit the detail from there<br> 4. Patient click “save” button <br> 5. The old record is deleted base<br>6. This “new”/modify record is added to the database.<br>7.The application shows the edited record.|
|Exception| 1. Record does not meet all necessary requirements.|
|Alternate Flow| E1.1 System notifies user that the requirements are not all met and does not save to database. <br> E1.2 System redirects user to edit page. |


|Type|Description|
|----|-----------|
|ID| 01.04.01 |
|Name| Patient delete their problem |
|Actors| Patient |
|Description|Patient can delete a problem of theirs.|
|Related Use Cases| 01.02.01 |
|Pre-condition||
|Post-condition||
|Trigger|Patient touch and hold the item in the listview|
|Basic Flow| 1.Display a list of options <br> 2.The patient chooses the "delete" option <br> 3. The problem is deleted from the database and removed from the list. |

|Type|Description|
|----|-----------|
|ID| 01.05.01 |
|Name| Add records to problem |
|Actors| Patient |
|Description|Patient can add records to one of their problems.|
|Related Use Cases| 01.01.01 , 01.02.01 |
|Pre-condition||
|Post-condition||
|Trigger| Patient touch and hold the problem in the listview|
|Basic Flow| 1.Display a list of option <br> 2. The patient chooses the "add record" option <br> 3. Navigate user to 01.01.01, with no title needed|

|Type|Description|
|----|-----------|
|ID| 01.06.01 |
|Actors| Patient|
|Description|Patient can add an existing picture to one of their problems.|
|Related Use Cases| 1.01.01 |
|Pre-condition||
|Post-condition||
|Basic Flow| 1. Click on the add photo button <br> 2. A list of the patients photos on the device load <br> 3. The patient clicks the wanted photo and confirms. |
|Exception| Photo too large (> 65536 bytes) | 
|Alternate Flow| 1. System fails to add photo. <br> 2. System notifies user that the photo is too large. <br> 3. System redirects to choose photo page. |


|Type|Description|
|----|-----------|
|ID| 01.07.01 |
|Actors| Patient|
|Description| Patient can take a photo to add to one of their problems.| 
|Related Use Cases| 1.01.01, 1.06.01|
|Pre-condition||
|Post-condition||
|Basic Flow| 1. Click take photo button. <br> 2. System loads the camera. <br> 3. The patient can take a photo and then confirm. <br> 4. The system saves the photo. <br> 5. The system loads the previous screen.|
|Exception| 1. Photo file size exceeds 65536 bytes. |
|Alternate Flow| E1.1 System notifies user that the photo is too big. <br> E1.2 System prompts user to choose another photo. |

|Type|Description|
|----|-----------|
|ID| 01.08.01 |
|Actors| User| 
|Description|The user can enter their username and password and enter the system.|
|Related Use Cases| None|
|Pre-condition||
|Post-condition||
|Basic Flow| 1. User enters username in correct text box. <br> 2. User enters password in correct text box. <br> 3. System navigates either to a page that asks whether the user is a care provider or patient (if the username is linked to an account with both) or directly to the short history page. |
|Exceptions| 1. Username and/or password is incorrect. <br> 2. Account does not exist. |
|Alternate Flow| E1.1 System notifies user that they entered an incorrect username and password. <br> E1.2 System redirects user to sign-in page. <br><br> E2.1 System notifies user that the account with the selected username does not exist. <br> E2.2 System redirects user to the sign-in page.|

|Type|Description|
|----|-----------|
|ID| 01.09.01 |
|Actors| User|
|Description| User wishes to create an account.|
|Related Use Cases| 1.08.01|
|Pre-condition||
|Post-condition||
|Basic Flow| 1. User clicks on create account button. <br> 2. System redirects to the create account page.| 

|Type|Description|
|----|-----------|
|ID| 01.10.01 |
|Actors| User| 
|Description| User enters their info and creates an account.|
|Related Use Cases| 1.08.01, 1.09.01|
|Pre-condition||
|Post-condition||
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
|Pre-condition||
|Post-condition||
|Trigger|User click on the problem in 01.02.01 or 07.01.01| 
|Basic Flow| 1. It display a listview of record for the problem, and it include title,description,photo,etc of the record |

*
|Type|Description|
|----|-----------|
|ID| 02.02.01 |
|Name| Add records to problem (Patient) |
|Actors| Patient|
|Description| Patient can add records to problems.|
|Related Use Cases| 01.02.01|
|Pre-condition||
|Post-condition||
|Trigger|User touch and hold at the problem in 01.02.01 for a seconds.| 
|Basic Flow| ??????? Same as 01.05.01|

|Type|Description|
|----|-----------|
|ID| 02.03.01 |
|Name| Select location on record|
|Actors| Patient|
|Description|A records can have a geo-location.|
|Related Use Cases| 01.01.01 ,01.05.01|
|Pre-condition||
|Post-condition||
|Trigger|The patient is creating/editing a record| 
|Basic Flow|1. User presses "set location" button <br> 2. System opens PlacePicker, and patient chooses a location <br> 3. System returns to application <br> 4. User clicks add/save button. <br> 5. System stores the information in the database. <br> 6. System navigates to next page. |


|Type|Description|
|----|-----------|
|ID| 02.04.01 |
|Name| Select body location on record|
|Actors| Patient|
|Description|A records can have a body-location.|
|Related Use Cases| 01.01.01 ,01.05.01|
|Pre-condition||
|Post-condition||
|Trigger|The patient is creating/editing a record| 
|Basic Flow|1. User choose a body location from spinner <br> 2. Press add/save button.|

|Type|Description|
|----|-----------|
|ID| 02.05.01 |
|Name| Set title and comment for record|
|Actors| Patient|
|Description|Patient records can have a title and comment.|
|Related Use Cases| 01.01.01 ,01.05.01|
|Pre-condition||
|Post-condition||
|Trigger|The patient is creating/editing a record| 
|Basic Flow|1. User entered the title and comment<br> 2. Press add/save button.|
|Sub Flow| 1. User didnt enter title or content (or both) <br> 2. The field that is not set are "Empty" by default|

|Type|Description|
|----|-----------|
|ID| 02.06.01 |
|Name|Same as 01.05.01|
|Actors| Patient|
|Description|As a patient, records can have a photo.|
|Related Use Cases| 01.01.01 ,01.05.01|
|Pre-condition||
|Post-condition||
|Trigger|The patient is creating/editing a record| 
|Basic Flow|1. User entered the title and comment<br> 2. Press add/save button.|
|Sub Flow| 1. User didnt enter title or content (or both) <br> 2. The field that is not set are "Empty" by default|


|Type|Description|
|----|-----------|
|ID| 02.07.01 |
|Name|Care provider add comment record|
|Actors| Care provider|
|Description|Care providers can add new comment records to a problem for their patients.|
|Related Use Cases| 02.01.01|
|Pre-condition||
|Post-condition||
|Trigger|The care provider is browsing the problem in 02.01.01| 
|Basic Flow|1.Touch and hold the problem <br> 2. Select "add comment record" <br>3. Enter the comment <br> 4. Press add button|

|Type|Description|
|----|-----------|
|ID| 02.08.01 |
|Name|Record have timetamp|
|Actors|Patient|
|Description| records have a timestamp.|
|Related Use Cases| 01.01.01 ,01.05.01|
|Pre-condition||
|Post-condition||
|Trigger|User press the add/save button after filling in information for the record| 
|Basic Flow|1. The system get the current time <br> 2. Time is added to the record|

*
|Type|Description|
|----|-----------|
|ID| 02.09.01 |
|Name|I have no idea what this means|
|Actors|Patient|
|Description|As a patient, I want some method of helping me take consistent photos, so that when I show the doctor any progression such as the growth of a mole is evident.|
|Related Use Cases| |
|Pre-condition||
|Post-condition||
|Trigger|| 
|Basic Flow||
|Sub Flow|  |
|Alternative/Exceptional Flow| |

*
|Type|Description|
|----|-----------|
|ID| 02.10.01 |
|Name|I have no idea what this means|
|Actors|Patient, Care provider|
|Description|A slideshow mode whereby photo records of a problem can be browsed by clicking.|
|Related Use Cases| 01.02.01, 07.01.01|
|Pre-condition||
|Post-condition||
|Trigger|The user is browsing the list of problem of the patient| 
|Basic Flow|1. Touch and hold at the problem <br> 2. Select "Slideshows" <br> 3. Shows the first image in the problem 
<br> 4. User click the image <br> 5. Next Image is shown <br> 6. Repeat step 4,5 until the last image
<br> 7. user return the screen that a list of problem of the patient|

*
|Type|Description|
|----|-----------|
|ID|  03.01.01|
|Name|Patient profile requirement|
|Actors|Patient|
|Description|Patient  profile have unique userid and contact information.|
|Related Use Cases|01.09.01,01.10.01|
|Pre-condition||
|Post-condition||
|Trigger|| 
|Basic Flow|!!!!Same as 01.10.01|
|Sub Flow|  |
|Alternative/Exceptional Flow| |

*
|Type|Description|
|----|-----------|
|ID|  03.01.02|
|Name|Patient userid requirement|
|Actors|Patient|
|Description|Patient userid to be at least 8 characters.|
|Related Use Cases|01.09.01,01.10.01|
 |Pre-condition||
|Post-condition||
|Trigger|The userid patient enter during the patient creation screen reached 8 character| 
|Basic Flow|1.The textfield/edittext will prevent the user from entering more character|

|Type|Description|
|----|-----------|
|ID|03.01.03|
|Name|Contact info for patient|
|Actors|Patient|
|Description|Patient want the contact information to include an email address and a phone number.|
|Related Use Cases|01.09.01,01.10.01|
|Pre-condition||
|Post-condition||
|Trigger|| 
|Basic Flow|1. User enter email address and phone number <br> 2.Create account button is pressed <br> 3. Contact is saved|

|Type|Description|
|----|-----------|
|ID|03.02.01|
|Name|Patient edit contact|
|Actors|Patient|
|Description|As a patient can edit the contact information in my profile.|
|Related Use Cases||
|Trigger|| 
|Basic Flow|1. Patient click user button on main screen <br> 2. New screen is displayed, showing the contact of patient
<br> 3. User can edit the info by clicking on the edit text <br> 4. Patient click "save" button <br> 5. Patient contact is saved|


|Type|Description|
|----|-----------|
|ID|03.03.01|
|Name|Display contact info corresponded to the user|
|Actors|Patient, Care provider |
|Description|Whenever a username is shown, be able to retrieve and see its corresponding contact information.|
|Related Use Cases||
|Trigger|| 
|Basic Flow|1.User click on a username of user A<br> 2. A new activity is created, showing the contact info for user A|

|Type|Description|
|----|-----------|
|ID| 04.01.01|
|Name|Search problem/record by keyword|
|Actors|Patient, care provider|
|Description|patient or care provider can specify a set of keywords, and search for all problems or records that contains all the keywords.|
|Related Use Cases|04.02.01|
|Trigger|| 
|Basic Flow|1. User enter the keywords, each delimited by space <br> 2. User click the search button 
<br> 3. Display a list of problem that contain the keywords or problem that have record contain the keywords|


|Type|Description|
|----|-----------|
|ID|04.02.01|
|Name|Search problem/record by geolocation|
|Actors|Patient, Care provider|
|Description|Patient or care provider can specify a set of keywords, and search for all problems or records that are near a particular Geo-location.|
|Related Use Cases|04.01.01|
|Trigger|| 
|Basic Flow|1. User click on the "map" button next to search bar<br> 2. GeoPicker is opened <br>
<br>3.User pick a location and return back to application <br> 4. User click search button <br>5. Display a list of problem that contain the keywords or problem that have record contain the keywords, and they have to be near 1km of the location|

|Type|Description|
|----|-----------|
|ID|US 04.03.01|
|Name|Search by body-location|
|Actors|Patient, Care-provider|
|Description|patient or care provider, I want to specify a set of keywords, and search for all problems or records that are near a particular body-location.|
|Related Use Cases|04.02.01,04.01.01|
|Trigger|| 
|Basic Flow|1.User clicked on the "body" button next to the search bar <br> 2. A new activity is created showing an body part <br> 3. User chooses a body part <br> 4. user press continune <br> 5. Back to search/main screen <br>
6. User press search <br> 7. Display a list of problem that fit the other requirement in the search, and they have to indicate this body location|


|Type|Description|
|----|-----------|
|ID|04.04.01  |
|Name|Log Out|
|Actors|User|
|Description|The user can click on the user button in the bottom right corner of the screen to log out and be redirected to the sign in page. |
|Related Use Cases| 01.08.01|
|Trigger|User button clicked| 
|Basic Flow|1. System logs the user out. <br> 2. System redirects to sign-in page.|


|Type|Description|
|----|-----------|
|ID| 04.05.01 |
|Name| Home page.|
|Actors| User|
|Description| Clicking on the home button redirects the user to the page with the short version of the history list and the create record button. |
|Related Use Cases| 02.01.01|
|Trigger| Home button clicked | 
|Basic Flow| 1. System redirects to the first page shown after signing in.|


|Type|Description|
|----|-----------|
|ID| 04.06.01 |
|Name| History Button|
|Actors| User|
|Description| Clicking on the history button loads a page where the patients entire history can be viewed, searched, and edited. |
|Related Use Cases| 02.01.01|
|Trigger| History button clicked.| 
|Basic Flow| 1. System redirects to a more complicated history page.|

|Type|Description|
|----|-----------|
|ID|06.01.01 |
|Name|View list of patients|
|Actors|Care provider|
|Description|Care provider can view a list of patient|
|Related Use Cases||
|Trigger|| 
|Basic Flow||
|Sub Flow|  |
|Alternative/Exceptional Flow| |

|Type|Description|
|----|-----------|
|ID|07.01.01 |
|Name|Assign patients|
|Actors|Care provider|
|Description|Care provider can add patients that they are assigned to.|
|Related Use Cases||
|Trigger|| 
|Basic Flow||
|Sub Flow|  |
|Alternative/Exceptional Flow| |

|Type|Description|
|----|-----------|
|ID|07.01.02 |
|Name|View patients problem|
|Actors|Care provider|
|Description|Care provider can view assigned patients problem.|
|Related Use Cases|06.01.01|
|Trigger|| 
|Basic Flow||
|Sub Flow|  |
|Alternative/Exceptional Flow| |

|Type|Description|
|----|-----------|
|ID|07.01.03 |
|Name|Comment on patient' problem|
|Actors|Care provider|
|Description|Care provider can add comment records to their patient' problem.|
|Related Use Cases||
|Trigger|| 
|Basic Flow||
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
|Trigger||
|Pre-condition|The patient is offline| 
|Basic Flow|1. Patient add/edit problem <br> 2. Program prompt a message "will be added once reconnected to server"<br> 3. Return patient to Program <br> 4.save the request in a file <br> 5. Wait for reconnection <br>
6. Send the request to the server <br> 7. Record create/modified in the server|
|Sub Flow|  |
|Alternative/Exceptional Flow| |

|Type|Description|
|----|-----------|
|ID|09.01.01 |
|Name|Attach photograph to an existed record|
|Actors|Patient|
|Description|Patient can attach one or more photographs as further viewable details to a record of their.|
|Related Use Cases||
|Trigger|| 
|Pre-condition|Patient is login|
|Post-condition|Photo is attached to the record|
|Basic Flow|1. Touch and hold at the record <br> 2. Choose attach photo option <br> 3. A new intent is created, letting patient choose a file<br> 4. user chooses an image <br> 5. The image is added to the record<br> 6. user return to the original screen|
|Sub Flow| |
|Alternative/Exceptional Flow|1. Show  |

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
|Basic Flow|1. Touch and hold at the record <br> 2. Choose attach photo option <br> 3. A new intent is created, letting patient choose a file<br> 4. user chooses an image <br> 5. The image is added to the record<br> 6. user return to the original screen|
|Sub Flow| |
|Alternative/Exceptional Flow|1. Show  |



Note:
US 09.01.02 is included as an alternative flow  of 09.01.01
US 08.01.01 is included as an exception,alternative flow of 01.01.01
