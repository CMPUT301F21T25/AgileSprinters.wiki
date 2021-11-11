
## Team Members


| Member Name        | CCID     | Email                 |
| ------------------ | -------- | --------------------- |
| Leen Alzebdeh      | alzebdeh | alzebdeh@ualberta.ca  |
| Riyaben Patel      | riyaben  | riyaben@ualberta.ca   |
| Sai Rasazna Ajerla | ajerla   | ajerla@ualberta.ca    |
| Hari Bheesetti     | hbheeset | hbheeset@ualberta.ca  |
| Gurick Kooner      | kooner   | kooner@ualberta.ca    |
| Hannah Desmarais   | hdesmara | hdesmara@ualberta.ca  | 

### Roles of Each Member (Half-way checkpoint)
* Leen: Create, test and integrate log in activity, write wiki.
* Riyaben: create, test and integrate calendar's activity and all the files related to it.
* Sai: create, test and integrate the calendar's activity and all the files related to it..
* Hari: create, test and integrate register activity, create base code for the project's classes, Database setup for authentication and the firebase database, integrate the database in the code, merge everyone's code so it works without any issues and create issues and the project board.
* Gurick: create, test and integrate the home activity and all the files related to it.
* Hannah: create, test and integrate the home activity and all the files related to it..

## Weekly Goals and Meetings
**Week 1** (starting Oct 4): plan out the structure of the program, including classes/ activities. Plan out the app's layout in Figma and stories' priorities and risk.
> Meeting on Oct 7, 2021 to accomplish the set goals.

**Week 2** (starting Oct 11): Finish the app's story board, finish CRC cards, everyone creates their branch.
> Meeting on Oct 12, 2021 after the assigned lab's presentation to accomplish the set goals.

**Week 3** (starting Oct 18): Create base code for classes, connect the program to a firebase database, everyone starts developing their assigned class/ activity.
> Meeting on Oct 22, 2021 to accomplish the set goals and to decide on the method of authentication.\
> Meeting on Oct 23, 2021 to fix errors in log in and register (Hari and Leen), create home (Hari, Hannah and Gurick) and create Calendar (Sai and Riyaben). Hannah will work on user stories 01.01.01 (add habit), 01.02.01 (plan for days of week), 01.06.01 (limits on title and reason size), and 01.08.01 (view list of habits). Gurick will be creating the navbar and the UI for Home. Sai and Riya will be creating the UI for the calendar. Sai will work on user story 01.07.01 (see what habits for that day) as well as working with Riya on 02.01.01 (denote habit event completed as planned), and 02.02.01 (habit event optional comment up to 20 characters). Leen and Hari will be working on the user story US 03.01.01, as well as the authentication database.

**Week 4** (starting Oct 25): Merge classes/ activities and test each class.
> Meeting on Oct 28, 2021 to fix integration/ merge issues for home and log in. Hannah will be working on 01.05.01 (delete habit), 01.03.01 (view habit), and 01.04.01 (edit habit). Sai and Riya will be working on 02.04.01 (view habit event), 02.05.01 (edit habit event), 02.06.01 (delete habit event). Hari will be working on setting up the firebase database and integrating the database with the code(For habit and habit events).

**Week 5** (starting Nov 1st): Integration with database/ finishing deliverables for halfway checkpoint
> Meeting on Nov 1st, 2021. Discuss database set up and changes made concerning UI. Hannah and Gurick will be creating test cases for Home. Hannah is finalizing user stories, editing the listView to work with the database in home, and providing javadoc comments to code. Hari is integrating user stories for add, edit, and delete for habit to work with the database. Leen is writing testcases for login and providing javadoc comments for login. Leen and Gurick are editing crc cards. Sai and Riya are redoing the UI for calendar as well as writing test cases for calendar and including javadoc comments in their code. Everyone will be helping and contributing to finish remaining deliverables before Friday. Hari will work on merging everyone's code and testing for the Register activity and fix the project board according to the given feed back.

## **Project Milestones**
1. Project 1 Deliverables:
   1. [Team Members List](https://github.com/CMPUT301F21T25/AgileSprinters/blob/main/doc/team.txt)
2. Project 2 Deliverables:
   1. [User Interface Mockeup](https://github.com/CMPUT301F21T25/AgileSprinters/blob/main/doc/UI_Mockup.pdf)
   2. [Storyboard Summary](https://github.com/CMPUT301F21T25/AgileSprinters/blob/main/doc/Story%20Summary.%20pdf.pdf)
   3. [Read Me](https://github.com/CMPUT301F21T25/AgileSprinters/tree/main/doc#readme)
   4. [CRC cards](https://github.com/CMPUT301F21T25/AgileSprinters/blob/main/doc/CRC%20cards.pdf)
   5. [Product Backlog](https://github.com/CMPUT301F21T25/AgileSprinters/projects/1)
3. Project 3 Deliverables:
   1. Feedback, mainly in regards to github tools and CRC cards, was addressed
   2. UML for the project [here](https://github.com/CMPUT301F21T25/AgileSprinters/blob/main/doc/UML.png)
   3. All the code was documented and classes were tested

## Notes about the program:
- There is a bug in the viewEditHabitFragment. If a user presses buttons for the days of the week and then presses cancel, the changes do not get made to the habit or the database but if the same object is the list is pressed again, the buttons are still coloured with the buttons pressed before hitting cancel. This will be fixed by the final checkpoint.
- There is no logout button currently so if a user is logged in, we need to clear cache and storage everytime we need either use the Register or Login page.
- The ID signature in the database for both Habit Id and Habit event Id is currently the same, so there is very slim chance of a habit having the same id as the Habit event.
- Currently, we cannot add a Habit event on a day it is not already scheduled, We plan on implementing this in the future.
- Currently, the app doesn't display any user info.
- The Forum button and notification button currently are not connected to anything, since in our half checkpoint does not include these features.
- All of the issues mentioned above will be addressed in the near future.
- We tried to get the github actions to work but we kept getting the missing gradle file error while building. We will try to address this with a TA during the next lab.
-  Sign out and delete user are features to be added by the final checkpoint


## CRC Cards
They are found [here](https://github.com/CMPUT301F21T25/AgileSprinters/blob/main/doc/CRC%20cards.pdf)

## UML
They are found [here](https://github.com/CMPUT301F21T25/AgileSprinters/blob/main/doc/UML.png)

## How to use the app
### Log In, Register Screen
On first-time use, the user will be presented with the login page. If the user already has signed up, they may simply input their email and password and press "Sign in". If they do not have an account they will have to press register which will take them to a signup page. From here they must insert their email, a password of their choice, and their first and last name. After inputting the data, they can click "CREATE ACCOUNT" to begin using the app. After either signing in or registering, the user will be taken to the home screen.
<br> 
### Home Screen
On this screen, the user will see their user id, followers, following, a list of their habits (if any), a floating action bar, and a navigation bar on the bottom. **For the halfway checkpoint, the user id will not have anything displayed and followers and following will both have values of 0.** 
To add a habit, the user may press the floating action button with a plus, which will take them to the addHabitFragment. 
* From here the user may input data for the title and reason of the habit as text. 
* To select a privacy setting they may press the dropdown list to select a privacy setting (will be public by default). 
* To select a start date, the user can press the editText which displays "MM/DD/YYYY." By clicking this, it will bring up a dialog with a calendar. Once the user clicks a date and presses ok, it will send and format the date to be month/day/year and fill the editText with that string. 
* Next, the user must choose the days of the week by clicking on the button labeled with its respective date. After entering all the data the user may press "ADD" to add the habit to their list.
* If any of the fields are left blank or weekdays and dates are not picked, clicking "ADD" will result in the dialog staying open and error messages popping up. Once properly added, the new habit will be shown on the home screen along with any previous habits. 
* **For now, the habit will only show the start date, title, and privacy setting of the habit.** By the final checkpoint, buttons for social options and tags for habits will be added. From here, the user may click a habit to view it. <br>
<p>
Upon clicking a habit in the list, the viewEditHabitFragment will open. Here a user can see a dialog very similar to add habit except that all the fields and buttons are set according to the information the habit already has and the date started is fixed (as per the instructions from the lecture). The user can choose to change any of these values in the same way they set them when adding a habit except for the date started. After editing, the user may press "Save Changes" to save any of the new values entered or "Cancel" to return to home. As with adding a habit, if "Save Changes" is clicked and a field has been made blank, the dialog will not close, and error messages will pop up. After editing, the changed habit will appear on the home screen. </p>
<p>
A user may also choose to delete a habit by long clicking a habit in the list. After a long click on a habit, the deleteHabitFragment will open. Here the dialog will ask if the user would like to delete the habit and the user may choose either "Yes" or "No." Clicking "No" will take the user back to the home screen without making any changes. Clicking "Yes" will delete the habit from the list and any corresponding habit events created from the calendar. To get to the calendar, the user may click the calendar icon in the navigation bar.</p>

### Calendar Screen
To access the calendar page, click on the calendar icon, which is the second icon from the left. The screen is divided into two halves here. 
<br>
* The first half of the screen indicates the habits that are planned out during the day. Assume, for example, that a habit such as "running" is planned for M W F beginning November 1. If the current date is November 3 and it is a Wednesday, "Running" will be listed as a "To Do task" on the first half of the screen. The user can add a completed event by tapping on this to-do habit. **For the halfway checkpoint, the event only requires the input of comment and duration.** The comment is optional, therefore the user can omit it, but the duration is required.<br>
* The user can add a completed event for the current day. These completed events are now shown in the second half of the screen. They either appear with the comment or simply by their habit title. These events can be viewed, modified, or deleted at any time. To do so, the user must first tap on the event to which they want to make changes. The user will then be prompted with a pop-up asking for the updates.<br>
<p> To edit an event, the user can change the information in the fields as desired and then click Save. The user can delete an event by using the delete button. </p>
<p>The user would be unable to create/add completed events for the past or future but they can view/edit events from the past. To do so, the user can go to the bottom of the screen and press the "view past events" button. This displays a calendar, and the user may select the day they want to view. After entering a date, the user can see which habits were actually planned for that day as well as which events were performed.</p>

### Other Screens
The Forum button and notification button currently are not connected to anything, since in our half checkpoint does not include these features.