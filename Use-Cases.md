* Done by William, Joey 
* Edited and revised by William, Joey, Jack, Tianqi, and Yuezhou
* Hyperlinking done by William
* Final revisions by William

Requirements Specification:
Describe, using detailed textual use cases, the tasks for using the application. For easier reference (such as in planning), number the use cases. This information will likely evolve and should be maintained up-to-date in your team wiki throughout the project.

# 1
|Type|Description|
|----|-----------|
|ID| 01.01.01 |
|Related User Stories| US 01.01.01, US 01.01.02, US 01.01.03, US 02.03.01, US 02.04.01, US 02.05.01, US 02.06.01, US 02.08.01, US 02.09.01, US 09.01.01, US 09.01.02, US 09.02.01, US 09.03.01, US 10.01.01, US 10.02.01, US 10.03.01, US 11.01.01, US 11.02.01, US 11.03.01, US 11.04.01|
|Name| Record a problem |
|Actors| Patient |
|Description| Patient record their problems, each denoted with a title, date started, and a brief description.|
|Related Use Cases|[08.01.01](#34), [01.06.01](#7)|
|Pre-condition|Patient is logged in|
|Post-condition|Problem is created, and a record corresponding to it is created|
|Trigger| Patient press create record button on the main screen |
|Basic Flow| 1. Program show an body image (front,back) <br> 2. Patient select a point on body location <br> 3. Patient press continue <br> 4. A new screen is shown, allowing user to enter record title, problem name, description, and images, geolocation <br> 5. Patient enters record title, problem name, description,geo location and images. <br> 6. Patient press the record button <br> 7. The problem and record is saved in the server|
|Sub flow|3.1. User press add ‘+’ on image <br>  3.12. A new activity is created (some image picker), allowing user to choose image from directory<br> 3.13 User choose an image<br> 3.14 The system return to the creation screen<br> 3.13. Image is included in the request<br> 3.2. User presses "set location" button <br> 3.21. System opens PlacePicker, and patient chooses a location <br> 3.22 System returns to application <br> 3.23. Geo-location is included in the request.|
|Exceptions| 1. Number of title characters hits max length (30 characters, US 01.01.02).<br> 2. Number of description characters hits max length (300 characters, US 01.01.03). <br>3. The patient has no internet access<br>4. User press “+” on image, but this record already have 10 image.<br>5.See 01.06.01 |
|Alternate Flow| E1. The textbox for title prevents the user from entering any more characters. <br> E2. The textbox for description prevents the user from entering any more characters. <br>E3. The request is saved in a temporary file <br>   1. App prompt a message “Record will be created once internet connection is established”<br>  2. User press “ok” <br>   3. Return user to main screen<br>   4. Application wait for internet connection <br>  5. Once internet established, record and problem is added to the server <br>   6. The temporary file will be deleted from user system.<br>E4. The corresponding subflow 3.1  wont execute| 

# 2
|Type|Description|
|----|-----------|
|ID| 01.01.02|
|Refer to exceptional flow of [01.01.01](#1)|

# 3
|Type|Description|
|----|-----------|
|ID| 01.02.01 |
|Related User Stories| US 01.02.01 |
|Name| See a list of problems |
|Actors| Patient |
|Description|Patients can see a list of their problems, with their titles, dates, and number of records.|
|Related Use Cases| None|
|Pre-condition|Patient is logged in|
|Post-condition|Show a list of problems|
|Trigger| Select history button|
|Basic Flow| 1. System shows a listview of their problems, which includes titles, dates, and number of records in that problem.|

# 4
|Type|Description|
|----|-----------|
|ID| 01.03.01 |
|Related User Stories| US 01.03.01 |
|Name| Patient edit details of their problem |
|Actors| Patient |
|Description|Patient can edit the details for any one of their problems.|
|Related Use Cases| [02.01.01](#10), [01.01.01](#1), [04.01.01](#23), [08.01.01](#34)|
|Pre-condition|Patient is logged in, and patient is viewing a list of records|
|Post-condition|Edited details for a record are stored in the system.|
|Basic Flow| 1.Patient Select the problem<br>2. Patient selects the “modify” button. <br> 3. The record is loaded to the record creation screen, with record detail already filled<br>4. Patient edit the detail from there<br> 5. Patient Select “save” button <br> 6. The old record is deleted from database<br>7. This “new”/modify record is added to the database.<br>8.The application shows the edited record.|
|Exception| 1. Record does not have any details in it (photo/comments)<br>2. For offline use, see 08.01.01.|
|Alternate Flow|E1. Step 6 in basic flow won't execute until details is added.|

# 5
|Type|Description|
|----|-----------|
|ID| 01.04.01 |
|Related User Stories| US 01.04.01 | 
|Name| Patient can delete their problems |
|Actors| Patient |
|Description|Patient can delete a problem of theirs.|
|Related Use Cases| [01.02.01](#3), [08.01.01](#34) |
|Pre-condition| User is logged in and viewing the history of problems|
|Post-condition| Record is deleted from the database. |
|Basic Flow| 1.The patient chooses the "delete" button next to the problem<br> 2. The problem and its records are deleted from the database and removed from the list. <br>3. Display the updated history|
|Exception|See 08.01.01|

# 6
|Type|Description|
|----|-----------|
|ID| 01.05.01 |
|Related User Stories| US 01.05.01, US 02.02.01 |
|Name| Add records to problem |
|Actors| Patient |
|Description|Patient can add records to one of their problems.|
|Related Use Cases| [01.01.01](#1), [01.02.01](#3), [08.01.01](#34)|
|Pre-condition|User is logged in and viewing the history of problems|
|Post-condition| A new record is added to the problem in the database.|
|Trigger||
|Basic Flow| 1.. The patient chooses the "add record" option in the problem<br> 2. Navigate user to 01.01.01, where they can select a specific problem to add records to<br>3. Display the updated history, with count incremented by 1 in that problem|
|Exception|See 08.01.01 |

# 7
|Type|Description|
|----|-----------|
|ID| 01.06.01 |
|Related User Stories| US 01.05.01, US 02.06.01|
|Name| Add picture to record|
|Actors| Patient|
|Description|Patient can add an existing picture to one of their problems.|
|Related Use Cases| [1.01.01](#1) |
|Pre-condition| User is logged in and creating or editing a problem.|
|Post-condition| Photo is added to create/edit request.|
|Basic Flow|1. User press add ‘+’ on image <br>2. A new activity is created (some image picker), allowing user to choose image from directory<br>3 User choose an image<br>4 The system return to the creation screen<br>5. Image is included in the request|
|Exception| 1.Photo too large (> 65536 bytes) | 
|Alternate Flow| E1. System fails to add photo. <br> Return to the creation screen.|

# 8
|Type|Description|
|----|-----------|
|ID| 01.08.01 |
|Related User Stories| US 03.01.01|
|Actors| User| 
|Description|The user can enter their username and password and enter the system.|
|Related Use Cases| None|
|Precondition| App is open, and user at login page|
|Post-condition| User is logged in.|
|Basic Flow| 1. User enters username in correct text box. <br> 2. User enters password in correct text box. <br> 3. System navigates either to a page that asks whether the user is a care provider or patient (if the username is linked to an account with both) or directly to the short history page. |
|Exceptions| 1. Username and/or password is incorrect. <br> 2. Account does not exist. |
|Alternate Flow| E1.1 System notifies user that they entered an incorrect username and password. <br> E1.2 System redirects user to sign-in page. <br><br> E2.1 System notifies user that the account with the selected username does not exist. <br> E2.2 System redirects user to the sign-in page.|

# 9
|Type|Description|
|----|-----------|
|ID| 01.10.01 |
|Related User Stories| US 03.01.01, US 03.01.02|
|Name| Create account|
|Actors| User| 
|Description| User enters their info and creates an account.|
|Related Use Cases| [1.08.01](#8)|
|Pre-condition| User at login page |
|Post-condition| Account is added to the database.|
|Trigger| User Selects on “create account” button. |
|Basic Flow| 1.User enters their username into the correct text box. <br> 2. User enters their full name into the correct text box. <br> 3. User enters their email into the correct text box. <br> 4. The user enters their phone number into the correct text box. <br> 5. The user enters their password into the correct text box. <br> The user selects whether they are a patient or care provider. <br> 6. The user Selects on the create button. <br> 7. System notifies user that the account was created successfully. <br> 8. System adds the account to the database. <br> 9. System redirects to the sign-in page. |
|Exceptions| 1. One of the 5 requirements (username, full name, email, phone number, password) are not provided. <br> 2. Account creation fails due to the account already existing. <br> 3. Account creation fails due to not meeting password requirements (at least 8 characters long, at least 1 small letter, 1 capital letter, and 1 symbol). <br> 4. Account creation fails due to not reaching username requirements (not at least 8 characters long).<br>5.. Account creation fails due to username is not unique|
|Alternate Flow| E1.1 System notifies user that the requirements for account creation were not all entered. <br> E1.2 System redirects user to create account page. <br><br> E2.1 System notifies user that the account already exists. <br> E2.2 System redirects user to create account page. <br><br> E3.1 System notifies user that the requirements for the password were not met. <br> E3.2 System redirects user to create account page. <br><br> E4.1 System notifies user that the requirements for the username were not met. <br> E4.2 System redirects user to create account page.<br>E5. 1.System notify user username already exist <br> 2.Remain on the same page |

# 10
|Type|Description|
|----|-----------|
|ID| 02.01.01 |
|Related User Stories| US 02.01.01|
|Name| See a list of record for a problem |
|Actors| Care provider, patient|
|Description| A patient or care provider can view all the records for a given problem, including its title, description, photo, etc.|
|Related Use Cases| [01.02.01](#3), [07.01.02](#32)|
|Pre-condition|User is logged in and user is currently browsing their list of problems|
|Post-condition|Display a list of records for a user’s problem|
|Trigger|User Selects on the problem in 01.02.01 or 07.01.02| 
|Basic Flow| 1. User Select “view” on a problem <br>2.System display a listview of record for the problem, and it include title,description,photo,etc of the record |

# 11
|Type|Description|
|----|-----------|
|ID| 02.02.01 |
|Identical to [01.05.01](#6)|

# 12
|Type|Description|
|----|-----------|
|ID| 02.03.01 |
|Refer to subflow of [01.01.01](#1)|

# 13
|Type|Description|
|----|-----------|
|ID| 02.04.01 |
|Refer to main flow of [01.01.01](#1)|

# 14
|Type|Description|
|----|-----------|
|ID| 02.05.01 |
|Refer to main flow of [01.01.01](#1)|

# 15
|Type|Description|
|----|-----------|
|ID| 02.06.01 |
|Refer to main flow of [01.01.01](#1)|

# 16
|Type|Description|
|----|-----------|
|ID| 02.07.01 |
|Related User Stories| US 02.07.01 |
|Name|Care provider add comment record|
|Actors| Care provider|
|Description|Care providers can add new comment records to a problem for their patients.|
|Related Use Cases| [02.01.01](#10)|
|Pre-condition| Care provider is logged in and viewing a problem (viewing a list of record under the problem).|
|Post-condition| Care provider’s comment is added to the record. |
|Basic Flow|1.Select "add comment" <br>3. Enter the comment <br> 4. Press add button<br>5. A comment is added to the problem|

# 17
|Type|Description|
|----|-----------|
|ID| 02.08.01 |
|Related User Stories| US 02.08.01|
|Name|Record have timestamp|
|Actors|Patient|
|Description| records have a timestamp.|
|Related Use Cases| [01.01.01](#1), [01.05.01](#6)|
|Pre-condition| User is logged in and adding a record.|
|Post-condition| Time of occurence is stored in the record.|
|Trigger|User press the add/save button after filling in information for the record| 
|Basic Flow|1. The system get the current time <br> 2. Time is added to the record|

# 18
|Type|Description|
|----|-----------|
|ID| 02.09.01 |
|Related User Stories| US 02.09.01|
|Name|Multiple photo|
|Actors|Patient|
|Description|As a patient, I want some method of helping me take consistent photos, so that when I show the doctor any progression such as the growth of a mole is evident.|
|Related Use Case| [01.01.01](#1), [02.10.01](#19)|
|Refer to 01.01.01, 02.10.01 on taking multiple photos|

# 19
|Type|Description|
|----|-----------|
|ID| 02.10.01 |
|Related User Stories| US 02.10.01 |
|Name|Animate problem|
|Actors|Patient, Care provider|
|Description|A slideshow mode whereby photo records of a problem can be browsed by Selecting.|
|Related Use Cases| [01.02.01](#3)|
|Pre-condition| User logged in and viewing a list of problem|
|Post-condition| User views a slideshow.|
|Trigger|| 
|Basic Flow|1.User Select a problem<br>2. Move the slider to enable "Slideshows"<br> 3. Shows the first image in the problem , and show a list/bar of all the images below<br> 4. User Select an image from the list/bar <br> 5. That Image is shown <br> 6. user return the screen that a list of problem of the patient|

# 20
|Type|Description|
|----|-----------|
|ID|03.01.01 |
|Refer to the process of creating a profile from [01.10.01](#9)|

# 21
|Type|Description|
|----|-----------|
|ID|03.02.01 |
|Related User Stories| US 03.02.01|
|Name|Edit contact|
|Actors|User|
|Description|The user can Select the user button in the bottom right corner of the screen to view and edit contact information. |
|Related Use Cases| [01.08.01](#8)|
|Pre-condition| User is logged in, and on main screen|
|Post-condition| System moves to a page that displays contact information for the currently logged in user.|
|Trigger|Select the user button| 
|Basic Flow|1. System loads contact information page. <br> 2. System displays current contact information for the current user. <br> 3. User edits the contact info and saves it.|
|Exception| For offline use, see 08.01.01.<br>1. Contact info is empty before user Select “save”|
|Alternate Flow|E1. Step 3 in basic flow is not executed, until the contact info is filled|

# 22
|Type|Description|
|----|-----------|
|ID|03.03.01|
|Related User Stories| US 03.01.01, US 03.03.01|
|Name|Display contact info corresponded to the user|
|Actors|Patient, Care provider |
|Description|Whenever a username is shown, be able to retrieve and see its corresponding contact information.|
|Related Use Cases| [03.02.01](#21), [06.01.01](#29)|
|Pre-condition| User logged in, and see a username and avatar.|
|Post-condition| It opens the contact information page of the target user|
|Trigger|Select the target user’s avatar| 
|Basic Flow|1.User Select a profile picture of “user A”<br> 2. A new activity is created, showing the contact info for “user A”|

# 47
|Type|Description|
|----|-----------|
|ID|03.04.01|
|Related User Stories| US 03.01.01, US 03.04.01|
|Name|Security doesn't require password|
|Actors|Patient, Care provider |
|Description|Accounts do not require a password and security features are hidden from user|
|Related Use Cases| [03.01.01](#20)|
|Pre-condition| User has an account|
|Post-condition| The user has a secure account with no password|
|Trigger| | 
|Basic Flow|1.Account is signed into.|

# 48
|Type|Description|
|----|-----------|
|ID|03.05.01|
|Related User Stories| US 03.01.01, US 03.05.01|
|Name|Accounts can be used on multiple devices|
|Actors|Patient, Care provider |
|Description|Accounts can be accessed by multiple devices at the same time|
|Related Use Cases| [03.01.01](#20), [03.04.01](#47)|
|Pre-condition| User has an account|
|Post-condition| The user is using their account on multiple devices|
|Trigger| | 
|Basic Flow|1.Account is used on multiple devices.|

# 49
|Type|Description|
|----|-----------|
|ID|03.06.01|
|Related User Stories| US 03.01.01, US 03.06.01|
|Name|Secure way for care provider to add patient (QR code)|
|Actors|Patient, Care provider |
|Description|Care providers can add patients using a code system|
|Related Use Cases||
|Pre-condition| User has an account|
|Post-condition| Care provider adds the patient|
|Trigger| | 
|Basic Flow|1.Patient provides secure item (QR code) <br> 2. Care provider scans code <br> 3. System adds patient to care provider's list of patients|

# 50
|Type|Description|
|----|-----------|
|ID|03.07.01|
|Related User Stories| US 03.01.01, US 03.06.01, US 03.07.01|
|Name|Patient can use a system to add themselves to another device|
|Actors|Patient|
|Description|Patients can scan a QR code to add their account to another device.|
|Related Use Cases| [03.01.01](#20), [03.06.01](#49)|
|Pre-condition| User has an account|
|Post-condition| User adds their account to another device.|
|Trigger| | 
|Basic Flow|1.Patient loads QR code. <br> 2. Patient scans QR code. <br> 3. Patient adds account to another device.|

# 23
|Type|Description|
|----|-----------|
|ID| 04.01.01|
|Related User Stories| US 04.01.01|
|Name|Search problem/record by keyword|
|Actors|Patient, care provider|
|Description|patient or care provider can specify a set of keywords, and search for all problems or records that contains all the keywords.|
|Related Use Cases| [04.02.01](#24), [04.03.01](#25)|
|Pre-condition| User is logged in’.|
|Post-condition| System displays all records with the search term|
|Trigger| Press search in the bottom bar.| 
|Basic Flow|1. System display a list of problem/record filter by search menu (default to be no filter)<br>User enter the details, and keyword (of the problem, record title, description, etc)<br> 2. User Selects the search button <br> 3. System displays a list of problem that contain the keywords or problem that have record contain the keywords|

# 24
|Type|Description|
|----|-----------|
|ID|04.02.01|
|Related User Stories| US 04.02.01|
|Name|Search problem/record by geolocation|
|Actors|Patient, Care provider|
|Description|Patient or care provider can specify a set of keywords, and search for all problems or records that are near a particular Geo-location.|
|Related Use Cases| [04.01.01](#23)|
|Pre-condition| User is logged in and in the search page(04.01.01)”.|
|Post-condition| System displays all records with the search location  of “user a”.|
|Trigger| Location entered into the search bar.| 
|Basic Flow|1. User Select the "map" option next to search bar<br>2.Keyword properties include geolocation<br>3.User enter some geolocation keyword(Ex. University) in search<br> 4. User Select search button <br> 5. Display a list of problem that contain the keywords or problem that have record contain the keywords, and they have to be near 1km of the location|

# 25
|Type|Description|
|----|-----------|
|ID| 04.03.01|
|Related User Stories| US 04.03.01|
|Name|Search by body-location|
|Actors|Patient, Care-provider|
|Description|patient or care provider, I want to specify a set of keywords, and search for all problems or records that are near a particular body-location.|
|Related Use Cases| [04.02.01](#24), [04.01.01](#23)|
|Pre-condition| User is logged in and in the search page(04.01.01)|
|Post-condition| System show record of the selected body part in the record.|
|Trigger| User Selects on add body part button.| 
|Basic Flow|1.User Selected on the "body" option next to the search bar <br> 2.Keyword properties include body location<br>3.User enter some body location keyword(Ex.arm) in search<br> 4. User press search <br> 5. Display a list of problem that fit the other requirement in the search, and they have to indicate this body location|



# 26
|Type|Description|
|----|-----------|
|ID|04.04.02  |
|Related User Stories| None |
|Name|Log out|
|Actors|User|
|Description|The user can Select the log out button to log out. |
|Related Use Cases| [01.08.01](#8)|
|Pre-condition| User is logged in and on the user page.|
|Post-condition| User log out.|
|Trigger|Log out button Selected.| 
|Basic Flow|1. User Selects on the log out button. <br> 2. System logs the user out and redirects to the sign-in page.|

# 27
|Type|Description|
|----|-----------|
|ID| 04.05.01 |
|Related User Stories| None|
|Name| Home page.|
|Actors| User|
|Description| Selecting on the home button redirects the user to the page with the short version of the history list and the create record button. |
|Related Use Cases| [02.01.01](#10)|
|Pre-condition| User is logged in.|
|Post-condition| System loads the first page shown upon logging in.|
|Trigger| Home button Selected | 
|Basic Flow| 1. System redirects to the first page shown after signing in.|

# 28
|Type|Description|
|----|-----------|
|ID| 04.06.01 |
|Related User Stories| US 01.02.01, US 01.03.01, US 04.01.01, US 04.02.01, US 04.03.01 | 
|Name| History Button|
|Actors| User|
|Description| Selecting on the history button loads a page where the patient’s entire history can be viewed, searched, and edited. |
|Related Use Cases| [02.01.01](#10)|
|Pre-condition| User is logged in.|
|Post-condition| System loads the history page.|
|Trigger| History button Selected.| 
|Basic Flow| 1. System redirects to a more complicated history page.|

# 29
|Type|Description|
|----|-----------|
|ID|06.01.01 |
|Related User Stories| US 06.01.01 |
|Name|View list of assigned patients|
|Actors|Care provider|
|Description|Care provider can view a list of assigned patient|
|Related Use Cases| None|
|Pre-condition| Care provider is signed in.|
|Post-condition| Care provider can see a list of their patients.|
|Trigger| View my patients button.| 
|Basic Flow|1. Care provider Selects view my patients button. <br> 2. System redirects to a page that shows a list of all the care provider’s patients. |

# 30
|Type|Description|
|----|-----------|
|ID|06.02.01 |
|Related User Stories| US 06.02.01, US 07.01.01|
|Name|View list of all patients|
|Actors|Care provider|
|Description| Care provider can view a list of all patients|
|Related Use Cases| [07.01.01](#31) |
|Pre-condition| Care provider is signed in. The patient has accepted the care provider’s request|
|Post-condition| Care provider can see a list of all patients.|
|Trigger| User Selects on the view all patients button.|
|Basic Flow| 1. Care provider Selects on view all patients button. <br> 2. System loads a page that lists all possible patients.|

# 31
|Type|Description|
|----|-----------|
|ID|07.01.01 |
|Related User Stories| US 07.01.01|
|Name|Assign patients|
|Actors|Care provider|
|Description|Care provider can add patients that they are assigned to.|
|Related Use Cases| [06.01.01](#29), [06.02.01](#30) |
|Trigger| Selecting on a patient’s name in the all patients list and requesting to add them.| 
|Pre-condition| User is signed in and browsing a list of all patients.|
|Post-condition| A request will be sent to the selected patient.|
|Basic Flow|1.Care provider Select a patient<br>2. System display the contact info of the patient, a text field, and a button<br>3. Care provider enter the request message in the text field<br>4. Care provider press “send request”, and may add in an additional comment<br>5.Return to the previous screen<br>6.A request is sent to the patient<br>7.Patient press the request button in the main menu<br>8.System display a list of care provider that submit an request<br>9.Patient Select a care provider<br>10.Display the contact info and request message from the doctor<br>11.user can press accept/reject<br>12. If patient press accept, the patient is assigned to the care provider. Else, ignore. |

# 32
|Type|Description|
|----|-----------|
|ID|07.01.02 |
|Related User Stories| US 07.01.02|
|Name|View patients problem|
|Actors|Care provider|
|Description|Care provider can view assigned patients problem.|
|Related Use Cases| [06.01.01](#29), [01.01.01](#1), [07.01.01](#31)|
|Trigger|Selecting on patients name in the list.| 
|Pre-condition| Care provider is logged in and has assigned patients.|
|Post-condition| Care provider can view all problems for a selected patient.|
|Basic Flow|1. Care provider selects the patient they wish to view from a list. <br> 2. System loads a page that lists all of the selected patient’s problems. |


# 33
**********
|Type|Description|
|----|-----------|
|ID|07.01.03 |
|Related User Stories| US 07.01.03|
|Name|Comment on patient's problem|
|Actors|Care provider|
|Description|Care provider can add comment records to their patient' problem.|
|Related Use Cases| [07.01.02](#32), [07.01.01](#31) |
|Pre-condition| Care provider is logged in and viewing a problem for their patient.|
|Post-condition| Comment added to a patient’s problem.|
|Trigger| Selecting on the add comment button. | 
|Basic Flow| 1. Care provider Selects on add comment button. <br> 2. System loads a page with a textbox and save button. <br> 3. Care provider enters the desired comment text and Selects save. <br> 4. System saves the comment to the patient’s problem and redirects to previous page.|

# 34
*************************
|Type|Description|
|----|-----------|
|ID|08.01.01 |
|Related User Stories| US 08.01.01|
|Name|Add/edit while offline|
|Actors|Patient|
|Description| Patient can add or edit problems and records while off the network, and have these changes synchronized once patient regain connectivity.|
|Related Use Cases|[01.01.01](#1), [01.03.01](#4)|
|Pre-condition|The patient is offline, and is logged in| 
|Basic Flow|1. Patient add/edit problem, and Select “submit/save”<br> 2. Program prompt a message telling user the changes will be added later. (Ex. "This record will be added once connected to server") <br> 3. Return patient to the previous screen <br> 4.System save the request in a temporary file <br> 5. Wait for reconnection <br> 6. Send the request to the server <br> 7. Record create/modified in the server<br>8.The temporary file is removed from the system|

#35
|Type|Description|
|----|-----------|
|ID|09.01.01 |
|Related User Stories| US 09.01.01, US 09.01.02, US 09.02.01, US 09.03.01|
|Name|Attach photograph to an existed record|
|Actors|Patient|
|Description|Patient can attach one or more photographs as further viewable details to a record of their.|
|Related Use Cases|[01.03.01](#4), [02.06.01](#15), [01.05.01](#6)|
|Trigger|| 
|Pre-condition|Patient is login, and editing the record|
|Post-condition|Photo is attached to the record|
|Basic Flow|1. Choose attach photo option <br> 3. A new intent is created, letting patient choose a file<br> 4. user chooses an image <br> 5. The image is added to the record<br> 6. user return to the original screen|
|Sub Flow| |
|Alternative/Exceptional Flow| No connectivity: refer to 01.01.01. Image File too large: refer to 01.06.01. Adding more than 10 photographs: user will no longer be allowed to add photos.|

# 36
|Type|Description|
|----|-----------|
|ID|09.01.02 |
|Refer to the alternate flow of [09.01.01](#35), check “Adding more than 10 photographs” |

# 37
|Type|Description|
|----|-----------|
|ID|09.02.01 |
|Refer to flow of [07.01.03](#33)|

# 38
|Type|Description|
|----|-----------|
|ID|09.03.01 |
|Refer to alternate flow of [01.06.01](#7)|

# 39
| Type|Description|
|------|---------------| 
|ID| 10.01.01 |
|Refer to basic flow of [01.01.01](#1)|

# 40
| Type|Description|
|------|---------------| 
|ID| 10.01.02 |
|Name| ViewGeoLocation|
|Actors| Patient, Care Provider|
|Description| When viewing previous records, the user can view the location that the problem occurred.  |
|Related Use Cases| [10.01.01](#39), [02.03.01](#12), [01.05.01](#6) | 
|Pre-condition| Patient is logged in and viewing a record|
|Post-condition| Geolocation has been added to an edited record|
|Trigger| Viewing a record's details.|
|Basic Flow| 1. User press “Geolocation information” <br> 2.System get the geolocation for the record.<br> 3. System display a map with a point indicating the record geo-location. <br> 4.User press return button in the android/tablet<br>4. Back to viewing the record. |

# 41
| Type|Description|
|------|---------------| 
|ID| 10.01.03 |
|Name| ViewAllGeoLocation|
|Actors| Patient, Care Provider|
|Description| When viewing the history of problems, the user can see a map where all problems are marked on it. |
|Related Use Cases| [10.01.01](#39), [10.01.02](#40), [02.03.01](#12), [01.05.01](#6) |
|Pre-condition| User is logged in and on browsing history of problems.|
|Post-condition| All geo locations shown on a map for a patient’s problems.|
|Trigger| |
|Basic Flow| 1. User press “Records Map” <br>2. System redirects to a map. <br> 2. System searches for all geolocations on all problems for the patient. <br> 3. System shows the locations on the map. |

# 42
|Type|Description|
|----|-----------|
|ID|11.01.01 |
|Related User Stories| US 01.01.01, US 01.05.01, US 02.06.01, US 02.09.01, US 02.02.01, US 01.06.01|
|Name|Attach photograph to an existed record|
|Actors|Patient|
|Description|Patient can attach one or more photographs as further viewable details to their record.|
|Related Use Cases|[01.01.01](#1), [01.05.01](#6), [02.06.01](#15), [02.09.01](#18), [02.02.01](#11), [01.06.01](#7)|
|Trigger| User Selects the camera icon when creating or updating a record | 
|Pre-condition|Patient is logged in, and editing/creating a record|
|Post-condition|Photo is attached to the record|
|Basic Flow|1. Choose attach photo option <br> 3. A new intent is created, letting patient choose a file, or take a picture<br> 4. User chooses either option <br> 5. The image is added to the record<br> 6. User return to the original screen|
|Sub Flow| |
|Alternative/Exceptional Flow|1. Refer to [01.06.01](#7)|

# 43
|Type|Description|
|----|-----------|
|ID|11.02.01 |
|Refer to the process of creating a problem from [01.01.01](#1)|

# 44
|Type|Description|
|----|-----------|
|ID|11.03.01 |
|Refer to the process of creating a problem from [01.01.01](#1)|

# 45
|Type|Description|
|----|-----------|
|ID|11.04.01 |
|Refer to the process of creating a problem from [01.01.01](#1)|

# 51
| Type|Description|
|------|---------------| 
|ID| 11.05.01 |
|Related User Stories| US 01.01.01, US 11.01.01|
|Name| ChooseAvailableBodyLocations|
|Actors| Patient|
|Description| When creating a record, the patient wishes to select a body location |
|Related Use Cases| [01.01.01](#1), [11.01.01](#42)|
|Pre-condition| User is logged in and creating a record.|
|Post-condition| Body location is added to a record or photograph.|
|Trigger| Create record button selected|
|Basic Flow| 1. User selects body location from dropdown menu. <br>2. System adds body location to record/photo. |

# 52
| Type|Description|
|------|---------------| 
|ID| 11.06.01 |
|Related User Stories| US 01.01.01, US 11.01.01, US 11.05.01|
|Name| AddBodyLocationPhotos|
|Actors| Patient|
|Description| When creating a record, the patient wishes to select a body location |
|Related Use Cases| [01.01.01](#1), [11.01.01](#42), [11.05.01](#51)|
|Pre-condition| User is logged in and adding a photo.|
|Post-condition| Body location photo added.|
|Trigger| Attach photo button selected|
|Basic Flow| 1. User selects add a photo. <br> 2. System redirects to add a photo page. <br> 3.User selects body location from dropdown menu. <br>4. System adds body location to record/photo. |

# 53
| Type|Description|
|------|---------------| 
|ID| 11.07.01 |
|Related User Stories| US 01.01.01, US 11.01.01, US 11.05.01, US 11.06.01|
|Name| Remove Body Location Photo|
|Actors| Patient|
|Description| Patient wishes to remove a body location photo.|
|Related Use Cases| [01.01.01](#1), [11.01.01](#42), [11.05.01](#51), [11.06.01](#52)|
|Pre-condition| User is logged in and viewing a record.|
|Post-condition| Body location photo is removed from a record.|
|Trigger| Delete photo button clicked|
|Basic Flow| 1. User selects body location photo from record. <br> 2. User selects delete button. <br> 3. System removes body location photo. |

# 54
| Type|Description|
|------|---------------| 
|ID| 11.08.01 |
|Related User Stories| US 01.01.01, US 11.01.01, US 11.05.01, US 11.06.01, US 11.07.01, US 11.08.01|
|Name| Add label to body location photos.|
|Actors| Patient|
|Description| When creating/viewing a record, the patient wishes to add a label to a body location photo.|
|Related Use Cases| [01.01.01](#1), [11.01.01](#42), [11.05.01](#51), [11.06.01](#52), [11.07.01](#53)|
|Pre-condition| User is logged in and creating/viewing a record.|
|Post-condition| Label is added to body location photo.|
|Trigger| Add label button clicked|
|Basic Flow| 1. User enters label in text box and selects enter. <br>2. System adds label to body location photo.|

# 55
| Type|Description|
|------|---------------| 
|ID| 11.09.01 |
|Related User Stories| US 01.01.01, US 11.01.01, US 11.05.01, US 11.06.01, US 11.07.01, US 11.08.01, US 11.09.01|
|Name| Store body location photos locally and remotely.|
|Actors| Patient|
|Description| When adding a photo, the patient wishes them to be stored locally and remotely.|
|Related Use Cases| [01.01.01](#1), [11.01.01](#42), [11.05.01](#51), [11.06.01](#52), [11.07.01](#53), [11.08.01](#54)|
|Pre-condition| User is logged in and creating a record.|
|Post-condition| Photo is stored locally and remotely.|
|Trigger| Add photo button clicked|
|Basic Flow| 1. User takes photo and selects submit. <br>2. System adds stores photo locally and remotely.|

# 46
|Type|Description|
|----|-----------|
|ID|12.01.01 |
|Related User Stories| 12.01.01|
|Name| ElasticSearch hosts application|
|Actors|Sysadmin|
|Description| Elastic search software hosts the application.|
|Related Use Cases|None|
|Trigger|None| 
|Basic Flow|1. System accesses elastic search upon loading the application. |





Note: <br>
US 01.01.02 is included as an exceptional flow of US 01.01.01 <br>
US 02.02.01 is removed because it is identical to 01.05.01 <br>
US 02.03.01 is included in 01.01.01 <br>
US 02.04.01 is removed because it is included in 01.01.01 <br>
US 02.05.01 is included in 01.01.01 <br>
US 10.01.01 is removed because it is included in 01.01.01 <br>

US 03.01.01 is removed because it is a exception of 01.10.01 <br>
US 03.01.02, 03.01.03 is removed because it is body flow of 01.10.01 <br>
US 09.01.02 is included as an alternative flow  of 09.01.01 <br>
US 09.03.01 is included as alternative flow of   01.06.01 <br>
US 08.01.01 is included as an exception,alternative flow of 01.01.01 <br>
US 07.01.03 is same as US 02.07.01 <br>
US 10.01.01 is same as 02.03.01 <br>
E1 indicate exceptional flow for exception 1, etc

