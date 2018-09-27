# Manual Tests

## Testing Log
| Date Run      | Tests Run     | Result | Testers | Links                           |
|---------------|---------------|--------|---------|---------------------------------|
| 15/8/18       | 19            |15/19   |tke29    |[Tom's Test Run Google Doc](https://docs.google.com/document/d/1UJSY_LdnAo5Lerqy0-Ne6AkWW7H4_z8Goyq1USJfulk/edit?usp=sharing)       
|16/08/18       | 18 (3.1 - 3.8)            |17/18   |dca87    |  [Dylan Manual Test 16/08] (https://docs.google.com/document/d/1tVWljzO-ANNS8lk2kfwsUFA162LTsKql3A4d0Mx_aII/edit?usp=sharing)       |       |
| 16/08/18  | All Sprint 6 AC's |6 Issues found        |tke29, ewi32| [Test run] (https://docs.google.com/document/d/1A4y2JNeg4nh_abpvcFZc5-MOZ3No31sSaHbwVt6nyd4/edit)     |
|20/9/18| All (30) | 15/30 |och26| [Manual test run 20 Sep](https://docs.google.com/document/d/1C3_G_z7-iYVpGBXUcqJ-NsfO_zJmgIQqIpIQBiyBUlE/edit?usp=sharing) |
|27/9/18|               |        | och26|[Manual test run 27 Sep](https://docs.google.com/document/d/1xvt2SiRtwqOSH5vEuuMoK6IP7ofQiz94MhkKaGb1Smk/edit?usp=sharing)   |
|               |               |        |         |       |


# Instructions for Manual Testers

## Testers Must:

- Run tests from an appropriate branch, preferably the development branch or either recently pulled from the development branch
- If a tester is confused whether a test passes or not, they must refer to the acceptance criteria first and then discuss with the developer about the confusion.
- Run tests with an unbiased opinion. If possible, the testers should not have worked on the branch previously. If so, they must communicate with other testers to ensure an unbiased test proceeds on tasks that they have worked on.
- If any bugs arise, or any criteria fails when testing, the testers must communicate with the team and log an issue immediately.

## 1) Client Profile

*  **First, log in as a clinician and add the medications Xanax and Valium, an illness to the medical history, and a procedure.**

### 1.1) Creating/Logging into a Client
On the landing page, click on the button labelled "Sign up". Fill in the required text fields "First name","Last name" and "Date of Birth" ("Middle name" is optional). Select "Create".
Log back out.
Click on the log in button and log into the account you have just created. 

##### Results
- [ ] You are now redirected to the view/edit client page where you can set any other attributes such as gender, region, and height, for example.

- [ ] You can see, but can't edit the date of death details.

### 1.2) Donating organs
Click on the "Donate organs" button on the left sidebar. You will now be redirected to register/deregister organs panel. To register an organ, select the checkbox so it shows a "tick" and the program will automatically register the organ that you selected. To deregister, un-tick the organs check box. The program will automatically deregister the organ that you un-ticked. Click Apply after ticking boxes.

##### Results
- [ ] If you click off and back on this page, the previously checked boxes remain checked.

- [ ] Unchecking boxes should also have these boxes now unchecked.

### 1.3) Medications

##### Results
- [ ] Clients are able to view their medications
- [ ] Clients can view drug interactions and active ingredients
- [ ] Clients cannot add, edit or delete the medications.

### 1.4) Medical History

##### Results
- [ ] Clients can view their medical history, for both current and past illnesses
- [ ] Clients cannot edit their medical history

### 1.5) Procedures

##### Results
- [ ] Clients can view their past and pending procedures
- [ ] Clients can click a button to view all details about a procedure
- [ ] Clients cannot edit any information about their procedures

### 1.5) Action History
Visiting the action history should display all the actions you have previously performed

##### Results
- [ ] All actions performed should be visible and informatively displayed in the action history table.

### 1.6) Image uploading
Clicking on add photo from the view client page should allow you to upload a png photo. After clicking 'OK' on the dialogue box, click the 'Delete' button to delete the image.
##### Results
- [ ] The image ratio is preserved
- [ ] The image displays straight after uploading it
- [ ] The image is deleted straight away

## 2) Clinician Profile

### 2.1) Logging into/Viewing a Clinician
Click on the staff login button and use the details

```
Staff Id = 0
password = clinician
```


Update the middle name to "test" and apply these changes
UNDO the action.
REDO the action 

##### Results
- [ ] The initial details are updated
- [ ] The default details are shown again once the UNDO button is pressed.
- [ ] The changed details are shown once the REDO button is pressed.

### 2.2) Searching/Filtering Client Profiles
Clicking on the Filters button should bring down a range of various filters. Sliding the age bar should narrow down the clients.

Clicking and choosing results from each combo-box/check-combo-box should also narrow the clients.

Searching for clients should also show appropriate clients names.

##### Results
- [ ] All Filtering should be executed and show a result within a reasonable time.
- [ ] Criteria matching the filters are shown from each filter used.

### 2.3) Viewing Client Profiles
Double clicking on a clients profile from the search clients page should open up their profile.
Editing their details and saving them should act in the same way as for a client.

##### Results
- [ ] The Date of death details **are editable**
- [ ] Clients details can be edited and saved.
- [ ] A country and hospital can be set.
- [ ] The client's name double clicked on shows that clients details.

### 2.4) Creating Client Profiles
A client profile should be able to be created from when being logged in as a clinician. Valid details entered should create the profile.

##### Results
- [ ] After creating the client, the client's profile is opened in a new window.
- [ ] I am not logged out of the clinician profile.

### 2.5) View/Edit Medications 
Open a Client and click Medications -> View Medications.
View Active ingredients in Valium. Add Xanax and view interactions. Move Xanax to past medications.

##### Results
- [ ] Auto-complete should provide options
- [ ] Medication should go into 'Current Medications' tab
- [ ] Medication should say 'stated using:' followed by today's date
- [ ] Active ingredients for Xanax should say Alprazolam
- [ ] Active ingredients for Valium should say Diazepam
- [ ] Interactions between Xanax and Valium should display large list
- [ ] Once moved into Past Medications, medication should say 'stopped using: ' followed 
      by today's date.


### 2.6) Transplant Requests

##### Results
- [ ] Clinicians can view the transplant requests
- [ ] Clinicians can filter the transplant requests table by regions, organs or a collection of both and multiple entities.
- [ ] When double-clicking on a row, a new window should open up and display the viewed client
- [ ] The clinician can also sort the table by alphabetical order in any column (e.g organs from a-z or z-a)


### 2.7) Organs To Donate

##### Results
- [ ] The clinician is able to view the organs to donate table
- [ ] Clinicians can filter the organs to donate table by regions, organs or a collection of both and with multiple entities.
- [ ] When double-clicking on a row, a new window should open up and display the viewed client
- [ ] The clinician can also sort the table by alphabetical order in any column (e.g organs from a-z or z-a)

### 2.8) History
All actions performed should be displayed in the history page.
##### Results
- [ ] Every action performed in the prior tests should appear in this table.

### 2.9)  Medical history

- [ ] Add an illness, and mark it as chronic/not chronic and cured/not cured.

### 2.10) Procedures
Prerequisite: Ensure the test client has at least one completed but unresolved transplant procedure
- [ ] When viewing the procedures page, the expected procedures are shown
- [ ] When no procedure is selected, the resolve transplant and delete buttons are disabled
- [ ] When any entry is selected, the delete button is enabled
- [ ] When a standard procedure is selected, the resolve transplant button is disabled
- [ ] When a pending transplant procedure is selected, the button is disabled
- [ ] When a past uncompleted transplant procedure is selected, the button is enabled
- [ ] Clicking this button resolves the transplant, and the button is now disabled


## 3) Admin Profile

### 3.1) Logging Into The Admin

##### Results
- [ ] The admin should be logged into their personal administrator account.
- [ ] Logging out of the admin should return to the landing page. Any other windows should also close


### 3.2) Loading Clients

##### Results
- [ ] An Admin is able to upload a file of clients in either a .csv or .json file format
- [ ] If an incorrectly formatted file is uploaded, appropriate error alerts are shown


### 3.3) Updating Settings (Changing Allowed Countries)
An admin should be able to set allowed countries from the settings page

##### Results
- [ ] The default allowed country should be set to NZ
- [ ] When allowed countries are updated, this change is reflected in the countries that clients may choose from on their profile page
- [ ] A clinician should not be able to edit the allowed countries


### 3.4) Creating Clinicians

##### Results
- [ ] An administrator should be able to create a clinician, with correct details filled in.
- [ ] The Administrator should also be able to delete this clinician
- [ ] Any other administrators should have access to view/edit the clinician's details


### 3.5) Creating Admins

##### Results
- [ ] An administrator should be able to create an admin, with correct details filled in.



### 3.6) Viewing The Staff List Page
When looking at the staff list page, all existing clinicians can be viewed. Trying to delete the default clinician (Staff Id 0) should not be allowed.
##### Results
- [ ] Both the default clinician and the newly created clinician should be shown in the table.
- [ ] Double clicking on either clinician should bring up their details in the same window.
- [ ] Trying to delete the default clinician shows an error message. 



### 3.7) Viewing History

##### Results
- [ ] The administrator has access to viewing the History


### 3.8) Using The CLI

##### Results
- [ ] The Admin can type in commands and execute actions, such as simple SQL queries
- [ ] Any commands that are executed in the CLI should be viewable in the GUI


### 3.9) Updating Transplant Programs
On the configuration page, an admin should be able to set which organs may be transplanted at each of the currently registered hospitals. 

#### Results
- [ ] The admin can view a hospitals organs program by navigating the configurations page and clicking on one of the hospitals under "Transplant Programs"
- [ ] Transplant programs for multiple hospitals can be updated, and this is applied when the "Apply" button is clicked (check by reloading the page)
- [ ] Double-clicking on a hospital should bring up its address and coordinates.

### 3.10) Distance between Receiver and Donor
On a deceased donating client, set a hospital. On a receiving client (with matching blood type and relevant age) set a different hospital.

#### Results
- [ ] Overview should show travel time from receiver to donor.
- [ ] Travel time should be based on the speed of the helicopter.


## 4) Touch screen
All these tests must be performed on a Windows touch screen. Some require multiple users and a touch screen that has support for at least four concurrent inputs.
These criteria are designed around a large screen multi user touch interface, but can be tested using a smaller interface.

### 4.1) Basic input
A user must be able to make basic inputs by tapping that have the same result as a mouse.
##### Results
- [ ] After starting the touch screen application, I can click the buttons and move to the Client login page
- [ ] After successfully logging in, the Dashboard is displayed showing the clinician useful information such as a Pie chart and recently deceased donors.
- [ ] I can select a deceased donor and am shown the view client page.
- [ ] I am able to use the simple single option select drop-downs.

### 4.2) On-screen keyboard
A user must be able to input into text fields using an on-screen keyboard.
##### Results
- [ ] When on a page containing a text box, when I tap on the touch input box, an on-screen keyboard appears
- [ ] When tapping on the on-screen keyboard, the respective inputs appear in the text box that was selected
- [ ] When I click off the text box, the keyboard disappears

### 4.3) Translate, rotate, resize
A user must be able to use multi-touch to modify the window.
##### Results
- [ ] When tap and holding on an empty portion of a window, when the finger has dragged the window follows the finger
- [ ] When one finger is already held on a window, holding a second allows you to rotate and resize the window as expected

### 4.4) Alerts
Alerts should not block all user interfaces.
##### Results
- [ ] From the login as staff screen, click login without entering a valid username. An alert should be shown.
- [ ] The alert shown should not block other users inputs

### 4.5) Multi-user inputs
Multiple users should be able to engage with the interface at one time.
This test requires a touch screen capable of at least four concurrent inputs.
To begin, open two Client windows while logged in as a staff member.
##### Results
- [ ] Both users can simultaneously drag windows using one finger each on a separate screen.
- [ ] As a user, when I open a submenu such as a drop-down combo box when the other user taps within their window it does not close my dropdown
- [ ] As two users, we can use separate on-screen keyboards for different text boxes at the same time

### 4.6) Quality of use
As a user, we want a reliable and expected experience, including things like resize limits and not allowing windows to be thrown off screen
##### Results
- [ ] When moving a window, it cannot be dragged or thrown all the way off screen. There is a limit that it cannot pass
- [ ] When closing a single window, it does not close all windows or the entire application
- [ ] When viewing a window, it is possible to clone the window such that the same view is recreated to pass to another user
- [ ] As a user, it is possible to easily pass the window to another user located somewhere else on the screen

### 4.7) Spiderweb
- [ ] When tapping on a receiver profile, their details are then displayed in a new window.
- [ ] Deceased donor should be centred in the middle of the spiderweb and be immovable.
- [ ] Overview of Deceased donor's details should be shown including age and current hospital.
- [ ] When tapping on the deceased donor, it will open their profile.
- [ ] All of donor's organs are shown on the spiderweb with coloured lines connecting them to the deceased donor's information.
- [ ] All of donor's organs are shown on the spiderweb with coloured lines connecting them to the potential recipients information, if and only if the potential recipients are visible.
- [ ] Lines should be coloured from red to green based on the time left on the organ till expiry.
- [ ] Organs should also have appropriate text stating how long is left until the organ has till expiry.
- [ ] When a organ is clicked on, a carousel should appear showing a collection of available donors
- [ ] User should be able to drag a non-expired organ onto a potential recipient to trigger a transplant request.
- [ ] User should not see any carousel if the organ is already transplanted or organ is expired.
- [ ] Once the user has dragged the organ over, there should be a dialogue confirmation box.
- [ ] When manually expiring an organ (triple clicking on it) the line connecting it should turn black
- [ ] All organs that are expired without being transplanted are not shown in the spiderweb
- [ ] Ensure that organs and other elements on the spiderweb move aside when colliding. Should test both colliding the elements manually, and using the flinging action to collide them.

### 4.8) Projection
- [ ]  Pressing on the projection icon on a pane should result in this pane being projected on a second monitor.
- [ ] If more than one window is open and a projection is already happening, when clicking the projection button on another pane, the projection should be replaced by this one, and the glow effect should only be on the projecting pane.
- [ ] Tapping on a glowing projection should result in the projection stopping as well as the glow
- [ ] The projection should cover the entire monitor it is projecting to.
- [ ] When navigating between pages the projection should also update to the currently viewed page (except for the spiderweb).


## 5) General Navigation
### 5.1) Desktop Application
Staff members and Clients should have the most intuitive navigational system for their requirements from the program. The navigation should be easy to learn and help the user figure out what they want to do.
##### Results

- [ ] When logging in as a clinician or admin, a generic menubar with file, edit, etc. will be displayed for the navigation.
- [ ] When logging in as a client, a hamburger should be shown which is used to pages to navigate to
- [ ] When the hamburger is open, when clicking anywhere on the page, the hamburgers drawer is closed.

### 5.1) Touch Application
The touch navigation should have the same functionality in comparison to the desktop version. It should make sense in comparison to other touch UIs yet feel unique to the program itself. It should also be as smooth as possible for the users. 
##### Results

- [ ] When loading the touch application, both the clinician and admin will have a hamburger loaded rather than a menubar.
- [ ] All of the buttons on the drawer menu will redirect the clinician/admin to the appropriate pages
- [ ] When entering the spiderweb from the hamburger drawer, the drawer will close.
- [ ] The user should be able to project a pane to other monitors.

### 5.2) Project 
A user should be able to project their current screen onto an exterior display by clicking the project button. The projection should be identical to the original, and appear correctly scaled for the screen.
- [ ] Clinician should navigate to screen that they want duplicated and plug in their external display
- [ ] Clinician should see the display button on this screen
- [ ] Once this button has been pressed, it should show on the button that it has been activated.
- [ ] Projection should be closed when active button is selected again.

