* 
* 
Requirements Specification:
Describe, using detailed textual use cases, the tasks for using the application. For easier reference (such as in planning), number the use cases. This information will likely evolve and should be maintained up-to-date in your team wiki throughout the project.

|Type|Description|
|----|-----------|
|ID| 01.01.01 |
|Name| Record a problem |
|Actors| Patient |
|Description| Patient record their problems, each denoted with a title, date started, and a brief description.|
|Related Use Cases| 01.01.02 |
|Trigger|  |
|Basic Flow| 1. Patient enter title, description<br> 2. Patient press record button 3. Record is saved in the system|
|Sub Flow| |
|Alternative/Exceptional Flow| |


|Type|Description|
|----|-----------|
|ID| 01.01.02 |
|Name| Record title length restriction |
|Actors| Patient |
|Description|  The maximum length of the task/record title to be at most 30 characters.|
|Related Use Cases| 01.01.01 |
|Trigger| When the user is entering the title, number of words reached 30 characters|
|Basic Flow| 1. The number of words in title reached 30 characters <br> 2. The textbox/EditText will prevent user from entering more character|
|Sub Flow| |
|Alternative/Exceptional Flow| |

|Type|Description|
|----|-----------|
|ID| 01.01.03 |
|Name| Record description length restriction |
|Actors| Patient |
|Description|The maximum length of the task description to be at most 300 characters.|
|Related Use Cases| 01.01.01 |
|Trigger| When the user is entering the description, and the number of words reached 300 characters|
|Basic Flow| 1. The number of words in description reached 30 characters <br> 2. The textbox/EditText will prevent user from entering more character|
|Sub Flow| |
|Alternative/Exceptional Flow| |

|Type|Description|
|----|-----------|
|ID| 01.02.01 |
|Name| See a list of problems |
|Actors| Patient |
|Description|Patients can see a list of their problems, with their titles, dates, and number of records.|
|Related Use Cases| 01.01.01 |
|Trigger| ??????|
|Basic Flow| 1.It show a listview of their problems, which include titles,dates and number of records|
|Sub Flow| |
|Alternative/Exceptional Flow| |

|Type|Description|
|----|-----------|
|ID| 01.03.01 |
|Name| Patient edit details of their problem |
|Actors| Patient |
|Description|Patient can edit the details for any one of their problems.|
|Related Use Cases| 01.02.01 |
|Trigger| ??????|
|Basic Flow| 1.???????|
|Sub Flow| |
|Alternative/Exceptional Flow| |


|Type|Description|
|----|-----------|
|ID| 01.04.01 |
|Name| Patient delete their problem |
|Actors| Patient |
|Description|Patient can delete a problem of theirs.|
|Related Use Cases| 01.02.01 |
|Trigger|Patient touch and hold the item in the listview|
|Basic Flow| 1.Display a list of options <br> 2.The patient chooses the "delete" option <br> 3. The problem is deleted from the database and removed from the list |
|Sub Flow| |
|Alternative/Exceptional Flow| |


|Type|Description|
|----|-----------|
|ID| 01.05.01 |
|Name| Add records to problem |
|Actors| Patient |
|Description|Patient can add records to one of their problems.|
|Related Use Cases| 01.01.01 , 01.02.01 |
|Trigger| Patient touch and hold the problem in the listview|
|Basic Flow| 1.Display a list of option <br> 2. The patient chooses the "add record" option <br> 3. Navigate user to 01.01.01, with no title needed|
|Sub Flow| |
|Alternative/Exceptional Flow| |

|Type|Description|
|----|-----------|
|ID| 01.06.01 |
|Actors| Patient|
|Description|Patient can add an existing picture to one of their problems.|
|Related Use Cases| 1.01.01 |
|Basic Flow| 1. Click on the add photo button <br> 2. A list of the patients photos on the device load <br> 3. The patient clicks the wanted photo and confirms. |
|Sub Flow| |
|Alternative/Exceptional Flow| |

|Type|Description|
|----|-----------|
|ID| 01.07.01 |
|Actors| Patient|
|Description| Patient can take a photo to add to one of their problems.| 
|Related Use Cases| 1.01.01, 1.06.01|
|Basic Flow| 1. Click take photo button. <br> 2. Camera is loaded <br> 3. The patient can take a photo and then confirm.|
|Sub Flow| |
|Alternative/Exceptional Flow| | 

|Type|Description|
|----|-----------|
|ID| 01.08.01 |
|Actors| User| 
|Description|The user can enter their username and password and enter the system.|
|Related Use Cases| None|
|Basic Flow| 1. User enters username in correct text box. <br> 2. User enters password in correct text box. <br> 3. User is navigated to a page that asks whether the user is a care provider or patient. |
|Sub Flow| |
|Alternative/Exceptional Flow| |

|Type|Description|
|----|-----------|
|ID| 01.08.02 |
|Actors| User|
|Description| Username and/or password is incorrect.| 
|Related Use Cases| 1.08.02 | 
|Trigger| The username and password combo does not match one related to an account.|
|Basic Flow| 1. The user will fail to sign in and be redirected to the sign-in page.|
|Sub Flow| |
|Alternative/Exceptional Flow| |

|Type|Description|
|----|-----------|
|ID| 01.08.03 |
|Actors| User|
|Description| Account with the username does not exist.|
|Related Use Cases| 1.08.01, 1.08.02|
|Trigger| The user enters in a username and password for an account that does not exist. |
|Basic Flow| 1. The user will fail to sign in and be redirected to the sign-in page.|
|Sub Flow| |
|Alternative/Exceptional Flow| |