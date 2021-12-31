# _The Exam Results Project_

**Note**: This project is dedicated to non-technical users that are eager to learn how to create a simple automation in UiPath Studio.

## **Prerequisites**

For this project you need to have the following applications installed on your machine:

•	UiPath Studio version 2021.4.3 or higher;

•	UiPath.Excel.Activities 2.10.4 or higher installed in your UiPath Studio application;

**Tip**: Click the **Manage Packages** icon , then click **All Packages**, and search for **UiPath.Excel.Activities** package to install or update the application.

•	Excel Add-In tool installed in UiPath Studio. For more information, see [https://docs.uipath.com/installation-and-upgrade/docs/excel-add-in](https://docs.uipath.com/installation-and-upgrade/docs/excel-add-in)


## **Project description**

The “Exam Results” project is meant to automate the process of informing students about their grade status for a school subject. The project uses a pre-existing Excel file and the data from the file to send emails to students. The activities in the automation check if a student passed or failed their final exam, and then sends them either a congratulating email or a consoling one. 

In order for the project to work, you will need to download the “StudentGradingFinals” Excel file from the **GitHub repository**. 

**Tip**: Make sure you remember the file’s path on your machine!

## **Workflow Activities**
### 1.	Create a process

a.      Open UiPath Studio. 

b.	Click the **Process** icon under the **New Project** panel. 
This activity offers you a blank process to work on. After clicking the **Process **icon, a **New blank process** tab appears. 

c.	Fill in the Name of the project (**Name**), choose a location for the project to be stored at (**Location**), and give it an accurate description (**Description**). 

d.	Click **Create**. 

### 2. Define a Flowchart activity

After the new project has opened, create a main workflow. This will be the entry point of your project, through which all other potential workflows will be executed. 



a.	Click **Open Main Workflow**. (see: _Figure 1_). 
 
![Figure 1](https://github.com/antoniapetrescu/RPA-Automation/blob/main/UserGuide_Wiki_Images/mainworkflow.png)


b.	After clicking **Open Main Workflow**, a **Drop Activity Here** text appears in the main workflow, next to a **+** sign. 

**Note**: The **+** sign is where you drag and drop any activities that you want to use in your workflow. You can search and drag activities from the **Activities Panel**. The **Activities Panel** is located on the left side of the screen. 

c.	Given the purpose of our project, the first activity you are going to use is **Flowchart**. 

**Note**: A flowchart workflow is a process that offers the possibility of creating multiple branch operators. 

d.	Search for the **Flowchart** activity in the **Search Activities** bar displayed in the **Activities Panel**.

e.	Change the name of the flowchart to make it relevant. In order to rename an activity, right-click that activity and select **Rename**. 

**Tip**: For this exercise, you can rename the flowchart as “Informing Students about their Final Exam Results”. 


### 3.	Define a Sequence activity

You must perform this task to output data about students.

a.	Search for the **Sequence** activity in the **Activities Panel**.

b.	Drag and drop the activity anywhere inside the **Flowchart** activity.

c.	**Rename** the sequence as “Outputting Student Data”. 

d.	Connect the **START** button to the **Outputting Student Data** sequence activity. (see  _Figure 2_)

 ![Figure 2](https://github.com/antoniapetrescu/RPA-Automation/blob/main/UserGuide_Wiki_Images/flowchart%20connect.png)

### 4.	Define an Excel Process Scope activity 

Our project needs to read Excel files and output their data into datatable variables. For this task, you must use the **UiPath.Excel.Activities ** package.

a.	Search for **Excel Process Scope** activity.
 
b.	Drag and drop the activity onto the **Outputting Student Data** sequence activity. The **Excel Process Scope** activity opens the Excel files.

### 5.	Define a Use Excel File file activity – Integrate Microsoft Excel with Studio

You must perform this task to integrate Microsoft Excel with UiPath Studio. The Use Excel File activity lets you select an excel file and integrate the Excel application with UiPath Studio.



a.	Drag and drop the **Use Excel File** onto the Do sequence. 

b.	In the **body** of the activity paste the “StudentGradingFinals” Excel file path.

c.	Click the **Browse for file** icon and choose the **Excel file**.

d.	In the **reference** field, type the name by which you want to reference the Excel file. For this example, use “ExcelFile” to name your file.

### 6.	Define a Read Range activity 

You must perform this task to output information on students. The **Read Range** activity reads a value from a given Excel file and outputs it as a datatable.



a.	**Rename** the last **Do** sequence as “Extract students and send them emails”. 

b.	Drag and drop a **Read Range** activity onto the sequence. 

c.	**Rename** the **Read Range** activity as “Outputting the excel file into a datatable”. 

d.	In the body of the activity, in the **Range** field, click **Plus (+)**, then **ExcelFile**, and select **Sheet 1 (Sheet)**. 

e.	Choose the **Has Headers** and **Visible rows only** options. 

f.	Place your cursor in the **Save to** field and press **CTRL+K** on your keyboard to create a variable.

g.	**Name** the variable “dt_StudentDetails” and press **Enter** on your keyboard. 

h.	Drag and drop another **Read Range **activity and **rename** it “Outputting First Name”.

i.	In the **Range** field, click **Plus (+)**, then click **Excel File**, and select **Indicate in excel**. 

j.	In Microsoft Excel, select the entire **First Name** column. 

k.	Click **Confirm** (see: _Figure 3_).

 ![Figure 3](https://github.com/antoniapetrescu/RPA-Automation/blob/main/UserGuide_Wiki_Images/Excel%20UiPath%20Integration.png)


The **Range** field should read this: **ExcelFile.Sheet("Sheet1").Range("B1:B10")**.

l.	Check the **Has Header** and **Visible rows only **options.

m.	Place your cursor in the **Save to** field and press **CTRL+K** on your keyboard to create a variable.

n.	 **Name** the variable “dt_FirstName” and press **Enter** on your keyboard. 

o.	Drag and drop another **Read Range** activity and **rename** it “Outputting Last Name”. 

p.	In the **Range** field, **click Plus (+)**, then click **Excel File**, and select **Indicate in excel**. 

q.	In Microsoft Excel, select the entire **First Name** column. 

r.	Click **Confirm**. The Range field should read this: **ExcelFile.Sheet("Sheet1").Range("C1:C10")**. 

s.	Check the **Has Header** and **Visible rows only** options.

t.	Place your cursor in the **Save to** field and press **CTRL+K** on your keyboard to create a variable.

u.	**Name** the variable “dt_LastName” and press **Enter** on your keyboard. 

### 7.	Define a For Each Row in Data Table activity – Get students’ grade status

You must perform this task to get students’ grade statuses. The **For Each Row in Data Table** activity loops each row of a datatable and executes a given action on each row.



a.	Drag and drop a **For Each Row in Data Table** activity after the **Outputting Last Name** activity. 

b.	**Rename** it as "Get grade statuses". 

c.	In the **ForEach** field type a generic name for the datatable row. For this exercise, let’s type “StatusRow”. 

d.	Type the **dt_StudentDetails** variable in the **In** field.

### 8.	Define an Assign activity 

You must perform this task to convert a Datatable variable into a String variable.



a.	Drag and drop an **Assign** activity onto the Body of the **Get grade statuses** activity.

b.	On the left side of the **Equal (=)**, press **CTRL+K** on your keyboard to create a variable, and then type "GradeStatus".

c.	On the right side of the **Equal (=)**, type “StatusRow.toString”, to convert a Datatable variable to a type String.

### 9.	Define a Flow Decision activity

You must perform this task to place a condition for sending congratulating or consoling emails to students. 



a.	Go back to the **Informing Students about the Final Exam Results** flowchart. 

b.	Drag and drop a **Flow Decision** activity after the **Outputting Student Data** sequence. 

c.	In the **Properties Panel** of the activity, in the **Condition** field, type “GradeStatus.Equals(“Passed”)”. 

**Tip**: This **Flow Decision** activity creates 2 separate activities, when the **GradeStatus** variable will be equal to 1. “Passed” or 2. “Failed”. 

### 10.	Define the True branch

You must perform this task to loop through the email addresses of students that passed the exam.



a.	Drag and drop a **For each row in a data table** activity and place it anywhere in the **Flowchart** activity. 

b.	**Rename** the activity as “Looping through each email address and checking if they passed”.

c.	In the **ForEach** field, type a generic reference for the row, such as: “EmailAddressRow”.

d.	Into the **In** field, type “dt_StudentDetails”. 

### 11.	Send the congratulating Outlook e-mail

You must perform this task to finally automate the sending of the congratulating email to students who passed their final exam. 



a.	Drag and drop a **Send Outlook Mail Message** activity into the body of the **Looping through each email address and checking if they passed** activity.

b.	**Rename** the activity as "Send congratulating Outlook Mail Message". 

c.	In the **Properties Panel**, type into the **Body** field: {“Congratulations" + dt_FirstName.toString + dt_LastName.ToString + ", you have passed your final exam!”}.

d.	Type into the **Subject** field: "Final Exam Grade Status". 

e.	Type in your own outlook email address in the **Account** field: ex. => “michael.meyers@blablauniversity.com”.

f.	Type in the **Receiver** field: “EmailAddressRow.ToString”. 

### 12.	Define the False branch

You must perform this task to loop through the email addresses of students who failed their final exam.



a.	Drag and drop a **For each row in a data table** activity and place it anywhere in the **Flowchart** activity.

b.	**Rename** the activity as “Looping through each email address and checking if they failed”.

c.	In the **ForEach** field, type a generic reference for the row, such as: “EmailAddressRow”.

d.	In the **In** field, type “dt_StudentDetails”. 

### 13.	Send the consoling Outlook e-mail 

You must perform this task to finally automate the sending of the consoling email to students who failed their final exam. 



a.	Drag and drop a **Send Outlook Mail Message** activity into the body of the **Looping through each email address and checking if they failed** activity.

b.	**Rename** the activity as "Send consoling Outlook Mail Message".

c.	In the **Properties Panel**, type into the **Body** field: {“Unfortunately" + dt_FirstName.ToString + dt_LastName.ToString +", you have failed your final exam. You will have to retake the exam. But don't worry, your assigned professor will mentor you in passing the exam!”}.

d.	Type into the **Subject** field: "Final Exam Grade Status".

e.	 Type in your own outlook email address in the **Account** field: example => “michael.meyers@blablauniversity.com”.

f.	Type “EmailAddressRow.ToString” in the **To** field. 


## Feedback and questions

* If you want to check the UiPath automation specific to this user guide, you can request it at antonia7petrescu@gmail.com. 

* Last, but not least, if you have questions or feedback on this mini UiPath Studio User Guide, drop me a note at antonia.petrescu7@gmail.com. You can also consult the full UiPath Studio documentation on https://docs.uipath.com/. 

