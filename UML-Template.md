## UML Template
[templates.pdf](templates.pdf)

# ● Use Case: Administrator Log in
### Name:
 Tomkhot bahava Log in
### Brief Description: 
This use case describes how an administrator logs into the Pregnant Girls Data Management System.
### Actor: Administrator
### Preconditions: The administrator has a valid username and password.
### Basic Flow:
1. The administrator launches the website.
2. The system displays the login page.
3. The administrator Logs in with their username and password.
4. The administrator clicks the "Login" button.
5. The system validates the entered credentials.
6. The system displays the main application window.
### Alternate Flows: None
### Exception Flows:
3a. The administrator enters an invalid username or password.
1. The system displays an error message indicating invalid credentials.
2. The use case resumes at step 2.
### Post Conditions: 
The administrator is logged into the system and can access the
available functionalities.
______________________________________________________________________
# ● Use Case: Enter New Case
### Name:
הוספה 
### Brief Description:
 Allows the administrator to enter details of a new pregnant girl case,
volunteer, or administrator into the system.
### Actors:
 Administrator
### Preconditions: 
The administrator is logged into the system.
### Basic Flow:
1. The administrator selects the "הוספת צעירה" option.
2. The system displays options to enter a new case, volunteer, or administrator.
3. The administrator selects the desired option (case, volunteer, or administrator).
4. The system displays a form to enter the relevant details.
5. The administrator enters the required details.
6. The administrator submits the form.
7. The system validates the entered data.
8. The system saves the new entry in the database.
9. The system displays a success message.
### Alternate Flows: 
None
### Exception Flows:
7a. The system detects invalid or incomplete data in the form.
1. The system displays an error message indicating the issues.
2. The use case resumes at step 2 to allow the administrator to correct the data.
### Post Conditions: 
The new pregnant girl case, volunteer, or administrator is recorded in
the system.
______________________________________________________________________
# ● Use Case: ADD NEW ADMIN
### Name:
 Manage User Profile
### Brief Description:
 Allows the administrator to add new users in the system.
### Actors:
 Administrator
### Preconditions: 
The administrator is logged into the system.
### Basic Flow:
1. The administrator selects the "הוספת מנהל חדש " option.
2. The system displays a list of user profiles.
3. The administrator selects a user profile to manage.
4. The system displays the user profile details.
5. The administrator modifies the user profile details as needed.
6. The administrator saves the changes.
7. The system updates the user profile in the database.
8. The system displays a success message.
9. The administrator can delete his account .
### Alternate Flows:
5a. The administrator chooses to create a new user profile.
1. The system displays a form to enter new user profile details.
2. The administrator enters the required details for the new user profile.
3. The administrator submits the form.
4. The system validates the data and saves the new profile in the database.
5. The system displays a success message.
6. The use case resumes at step 2.
### Exception Flows:
4a. The selected user profile does not exist.
1. The system displays an error message meaning the user profile is not
found.
2. The use case resumes at step 2.
### Post Conditions: 
The user profile is updated or a new user profile is created in the
system.
______________________________________________________________________
#  ● Use Case: Search for Information
### Name: 
 Search for Pregnant Girl, Volunteer, or frameworks
### Brief Description: 
Allows the administrator to search for information related to
pregnant girl cases, volunteers, or users by their phone number, name .
### Actors:
 Administrator
### Preconditions:
 The administrator is logged into the system, and there are cases,
volunteers, or users in the system.
### Basic Flow:
1. The administrator selects the "Search for Info" option.
2. The system displays a search interface.
3. The administrator selects the type of information to search for (pregnant girl
case, volunteer, or user).
4. The administrator enters the search criteria (phone number or name).
5. The administrator initiates the search.
6. The system searches the database based on the provided criteria.
7. The system displays the search results.
### Alternate Flows:
6a. No search results are found.
1. The system displays a message indicating no matching results.
2. The use case resumes at step 2 to allow the administrator to modify the
search criteria.
### Exception Flows:
 None
### Post Conditions:
 The administrator can view the search results for the specified
criteria.._____________________________________________________________
 # ●Use Case: Send Messages
### Name: 
Send Messages Between Users
### Brief Description: Allows a user to send messages to another user within the system.
### Actors:
 User
### Preconditions: 
The user is logged into the system, and there are other user profiles in
the system.
### Basic Flow:
1. The user selects the "הודעות" option.
2. The system displays a list of user profiles.
3. The user selects one recipient.
4. The system displays a message composition interface.
5. The user composes the message and sends it.
6. The system delivers the message to the selected recipients.
7. all the messages sent/received/favorite will appear , also the user can delete each or all messages .
### Alternate Flows:
 None
### Exception Flows:
2a. There are no user profiles in the system.
1. The system displays a message indicating no user profiles are available.
2. The use case terminates.
### Post Conditions: 
The message is sent to the selected recipients.
______________________________________________________________________
#  ● Use Case: View Statistics
### Name: 
View Pregnant Girl Case Statistics
### Brief Description:
 Allows the administrator to view statistics related to pregnant girl
cases / volunteers / framework.
### Actors: 
Administrator
### Preconditions: 
The administrator is logged into the system, and there are cases in the
system.
### Basic Flow:
1. The administrator selects the "View Statistics" option.
2. The system displays a list of available statistical reports
______________________________________________________________________
#  ● Use Case: View Reports
### Name:
 View Reports of Pregnant Girls / volunteers/frameworks
### Brief Description:
 Allows the administrator to view various reports related to pregnant
girls, volunteers , frameworks such as a list of girls from a specific location like Jerusalem.
### Actors:
 Administrator
### Preconditions:
 The administrator is logged into the system, and there are cases in the
system.
### Basic Flow:
1. The administrator selects the "View Reports" option.
2. The system displays a list of available reports.
3. The administrator selects a report type (e.g., girls from Jerusalem).
4. The system generates and displays the selected report.
5. The administrator reviews the report.
### Alternate Flows:
None
### Exception Flows:
4a. No data matches the selected report criteria.
1. The system displays a message indicating no matching data.
2. The use case terminates.
### Post Conditions:
 The administrator can view the selected report and analyze the data.
________________________________________________________________________________
 # ●Use Case: Join to the association
### Name: 
הצטרפות לעמותה
### Brief Description: Allows a admin to add a new admins
### Actors:
 User
### Preconditions: 
the admin 
### Basic Flow:
1. The user selects the "הודעות" option.
2. The system displays a list of user profiles.
3. The user selects one recipient.
4. The system displays a message composition interface.
5. The user composes the message and sends it.
6. The system delivers the message to the selected recipients.
7. all the messages sent/received/favorite will appear , also the user can delete each or all messages .
### Alternate Flows:
 None
### Exception Flows:
2a. There are no user profiles in the system.
1. The system displays a message indicating no user profiles are available.
2. The use case terminates.
### Post Conditions: 
The message is sent to the selected recipients.
