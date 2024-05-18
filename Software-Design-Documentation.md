## The association's brief description

It is an association that provides guidance and guidance to girls and young women in risky situations in the fields of pregnancy
and the birth This includes emotional support, relevant information, and guidance in the processes of pregnancy, childbirth, and the use of medications in a safe and responsible manner. The association may also provide services such as counseling on parenting plans, access to relevant resources, and referrals to additional services in the community. In addition, the association may provide training and educational workshops on topics related to pregnancy, childbirth, and care of small children

## Requirements

### > Functional Requirements

* The system supports sending messages between users.

* Creating reports and analyzes on the activities of the volunteers and the young girls.

* The system supports generating statistical data, and generating graphs according to queries.

* The system supports at least two users (association users).

### > Non-Functional Requirements
* Automatic logout: The system's requirement to automatically logout after a certain time (half an hour) of inactivity can be important for preventing access to unauthorized information and improving information security.

* Sending a reminder: this requirement may refer to the ability to send automatic reminders to women who are pregnant near the date of her birth (two weeks before). The goal is to help women organize and prepare for finding work and going to the hospital at the right time for them


## UML Diagram

![UseCaseDiagram6](https://github.com/Esraa1810/Tomkhut_bahava/assets/88514323/4b34f970-b7ab-445e-9614-f01e94050c55)

## UML Template
[templates.pdf](templates.pdf)

**###  ● Use Case: Administrator Log in**
Name: Tomkhot bahava Log in
Brief Description: This use case describes how an administrator logs into the Pregnant
Girls Data Management System.
Actor: Administrator
Preconditions: The administrator has a valid username and password.
Basic Flow:
1. The administrator launches the website.
2. The system displays the login page.
3. The administrator Logs in with their username and password.
4. The administrator clicks the "Login" button.
5. The system validates the entered credentials.
6. The system displays the main application window.
Alternate Flows: None
Exception Flows:
3a. The administrator enters an invalid username or password.
1. The system displays an error message indicating invalid credentials.
2. The use case resumes at step 2.
Post Conditions: The administrator is logged into the system and can access the
available functionalities.
______________________________________________________________________
**### ● Use Case: Enter New Case**
Name: Enter pregnant girl case, Volunteer, or Administrator
Brief Description: Allows the administrator to enter details of a new pregnant girl case,
volunteer, or administrator into the system.
Actors: Administrator
Preconditions: The administrator is logged into the system.
Basic Flow:
1. The administrator selects the "Enter New Case" option.
2. The system displays options to enter a new case, volunteer, or administrator.
3. The administrator selects the desired option (case, volunteer, or administrator).
4. The system displays a form to enter the relevant details.
5. The administrator enters the required details.
6. The administrator submits the form.
7. The system validates the entered data.
8. The system saves the new entry in the database.
9. The system displays a success message.
Alternate Flows: None
Exception Flows:
7a. The system detects invalid or incomplete data in the form.
1. The system displays an error message indicating the issues.
2. The use case resumes at step 2 to allow the administrator to correct the data.
Post Conditions: The new pregnant girl case, volunteer, or administrator is recorded in
the system.
______________________________________________________________________
**### ● Use Case: Manage User Profile**
Name: Manage User Profile
Brief Description: Allows the administrator to manage user profiles in the system.
Actors: Administrator
Preconditions: The administrator is logged into the system.
Basic Flow:
1. The administrator selects the "Manage User Profile" option.
2. The system displays a list of user profiles.
3. The administrator selects a user profile to manage.
4. The system displays the user profile details.
5. The administrator modifies the user profile details as needed.
6. The administrator saves the changes.
7. The system updates the user profile in the database.
8. The system displays a success message.
Alternate Flows:
5a. The administrator chooses to create a new user profile.
1. The system displays a form to enter new user profile details.
2. The administrator enters the required details for the new user profile.
3. The administrator submits the form.
4. The system validates the data and saves the new profile in the database.
5. The system displays a success message.
6. The use case resumes at step 2.
Exception Flows:
4a. The selected user profile does not exist.
1. The system displays an error message meaning the user profile is not
found.
2. The use case resumes at step 2.
Post Conditions: The user profile is updated or a new user profile is created in the
system.
______________________________________________________________________
**### ● Use Case: Search for Information**
Name: : Search for Pregnant Girl Case, Volunteer, or User Information
Brief Description: Allows the administrator to search for information related to
pregnant girl cases, volunteers, or users by their ID or name.
Actors: Administrator
Preconditions: The administrator is logged into the system, and there are cases,
volunteers, or users in the system.
Basic Flow:
1. The administrator selects the "Search for Info" option.
2. The system displays a search interface.
3. The administrator selects the type of information to search for (pregnant girl
case, volunteer, or user).
4. The administrator enters the search criteria (ID or name).
5. The administrator initiates the search.
6. The system searches the database based on the provided criteria.
7. The system displays the search results.
Alternate Flows:
6a. No search results are found.
1. The system displays a message indicating no matching results.
2. The use case resumes at step 2 to allow the administrator to modify the
search criteria.
Exception Flows: None
Post Conditions: The administrator can view the search results for the specified
criteria.
______________________________________________________________________
**### ● Use Case: View Archived Cases**
Name: View Archived Pregnant Girl Cases
Brief Description: Allows the administrator to view archived pregnant girl cases. By
selecting a name from the list, the administrator can access detailed information about
that case.
Actors: Administrator
Preconditions: The administrator is logged into the system, and there are archived
cases in the system.
Basic Flow:
1. The administrator selects the "View Archived Cases" option.
2. The system displays a list of archived cases, showing the names of the
girls whose cases have ended.
3. The administrator selects a name from the list.
4. The system displays the detailed data page of the selected case.
Alternate Flows: None
Exception Flows:
2a. There are no archived cases in the system.
1. The system displays a message indicating no archived cases are
available.
2. The use case terminates.
Post Conditions: The administrator can view the details of the archived pregnant girl
cases by selecting names from the list.
______________________________________________________________________
**### ● Use Case: Send Messages**
Name: Send Messages Between Users
Brief Description: Allows a user to send messages to another user within the system.
Actors: User
Preconditions: The user is logged into the system, and there are other user profiles in
the system.
Basic Flow:
1. The user selects the "Send Messages" option.
2. The system displays a list of user profiles.
3. The user selects one or more recipients.
4. The system displays a message composition interface.
5. The user composes the message and sends it.
6. The system delivers the message to the selected recipients.
7. The system displays a success message.
Alternate Flows: None
Exception Flows:
2a. There are no user profiles in the system.
1. The system displays a message indicating no user profiles are available.
2. The use case terminates.
Post Conditions: The message is sent to the selected recipients.
______________________________________________________________________
**### ● Use Case: View Statistics**
Name: View Pregnant Girl Case Statistics
Brief Description: Allows the administrator to view statistics related to pregnant girl
cases.
Actors: Administrator
Preconditions: The administrator is logged into the system, and there are cases in the
system.
Basic Flow:
1. The administrator selects the "View Statistics" option.
2. The system displays a list of available statistical reports.
● Use Case: View Reports
Name: View Reports of Pregnant Girls
Brief Description: Allows the administrator to view various reports related to pregnant
girls, such as a list of girls from a specific location like Jerusalem.
Actors: Administrator
Preconditions: The administrator is logged into the system, and there are cases in the
system.
Basic Flow:
1. The administrator selects the "View Reports" option.
2. The system displays a list of available reports.
3. The administrator selects a report type (e.g., girls from Jerusalem).
4. The system generates and displays the selected report.
5. The administrator reviews the report.
Alternate Flows: None
Exception Flows:
4a. No data matches the selected report criteria.
1. The system displays a message indicating no matching data.
2. The use case terminates.
Post Conditions: The administrator can view the selected report and analyze the data.


## critical path 
[View the Project Specification Document (PDF)](https://github.com/Esraa1810/Tomkhut_bahava/blob/main/Critical%20Path%20Tomkhot%20Bahava%20.pdf)

* ![Screenshot 2024-05-18 165144](https://github.com/Esraa1810/Tomkhut_bahava/assets/88514323/52ee98e7-469d-4be7-b8c3-104a3c43cde8)
* ![Screenshot 2024-05-18 165159](https://github.com/Esraa1810/Tomkhut_bahava/assets/88514323/bb87a5ca-31c3-4fd0-a2f5-789b91755408)
* ![WhatsApp Image 2024-05-18 at 16 22 37](https://github.com/Esraa1810/Tomkhut_bahava/assets/88514323/f399ac5b-ec2f-4acc-9584-47a375a38216)


