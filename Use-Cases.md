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