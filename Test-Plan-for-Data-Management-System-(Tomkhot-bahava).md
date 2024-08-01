## Test Case Name: Validate Israeli ID

**Description:** Ensure the system correctly validates Israeli ID numbers when creating girl and volunteer records.

**Preconditions:** User must be on the "Create Girl" or "Create Volunteer" form.

**Steps:**
1. Enter an invalid Israeli ID in the "ID" field.
2. Click the "Submit" button.

**Expected Result:** An error message is displayed indicating that the ID is invalid.

---

## Test Case Name: Validate Phone Number

**Description:** Ensure the system correctly validates phone numbers when creating girl, volunteer, and framework records.

**Preconditions:** User must be on the "Create Girl", "Create Volunteer", or "Create Framework" form.

**Steps:**
1. Enter an invalid phone number in the "Phone Number" field.
2. Click the "Submit" button.

**Expected Result:** An error message is displayed indicating that the phone number is invalid.

---

## Test Case Name: Search Functionality

**Description:** Ensure the search functionality works correctly for girls, volunteers, and frameworks by name or phone number.

**Preconditions:** User must be on the "Search" form.

**Steps:**
1. Enter a name or phone number in the search field.
2. Click the "Search" button.

**Expected Result:** The correct records matching the search criteria are displayed.

---

## Test Case Name: Query Interface

**Description:** Ensure the system can query and display a list of girls, volunteers, or frameworks based on specific criteria such as city, status, or role.

**Preconditions:** User must be on the "Query" form.

**Steps:**
1. Select a criterion, such as city (e.g., Jerusalem).
2. Click the "Search" button.

**Expected Result:** A list of girls, volunteers, or frameworks matching the selected criteria is displayed.

---

## Test Case Name: Validate Birth Date

**Description:** Ensure the system correctly validates that the birth date is not in the future when creating a girl or volunteer record.

**Preconditions:** User must be on the "Create Girl" or "Create Volunteer" form.

**Steps:**
1. Enter a future date in the "Birth Date" field.
2. Click the "Submit" button.

**Expected Result:** An error message is displayed indicating that the birth date cannot be in the future.

---

## Test Case Name: Validate Unique Phone Number

**Description:** Ensure the system correctly checks for unique phone numbers when creating girl, volunteer, and framework records.

**Preconditions:** User must be on the "Create Girl", "Create Volunteer", or "Create Framework" form.

**Steps:**
1. Enter a phone number that already exists in the system.
2. Click the "Submit" button.

**Expected Result:** An error message is displayed indicating that the phone number already exists in the system.

---

## Test Case Name: Display Error Messages

**Description:** Ensure the system displays appropriate error messages for invalid input data when creating a record.

**Preconditions:** User must be on the "Create Girl", "Create Volunteer", or "Create Framework" form.

**Steps:**
1. Enter invalid data in various fields.
2. Click the "Submit" button.

**Expected Result:** Error messages are displayed next to each invalid field.

---

## Test Case Name: Validate Non-Israeli ID Checkbox

**Description:** Ensure the system correctly enables/disables the ID field based on the non-Israeli ID checkbox.

**Preconditions:** User must be on the "Create Girl" form.

**Steps:**
1. Check the "Non-Israeli ID" checkbox.
2. Verify the "ID" field is disabled.
3. Uncheck the "Non-Israeli ID" checkbox.
4. Verify the "ID" field is enabled.

**Expected Result:** The "ID" field is correctly enabled/disabled based on the checkbox.

---

## Test Case Name: Validate Support Data

**Description:** Ensure the system correctly validates the support data fields when creating a support record for a girl.

**Preconditions:** User must be on the "Create Girl" form and have added a support record.

**Steps:**
1. Enter invalid data in the support record fields (e.g., end date before start date).
2. Click the "Submit" button.

**Expected Result:** Error messages are displayed for the invalid support data fields.

---

## Test Case Name: Display Success Message

**Description:** Ensure the system displays a success message when a girl, volunteer, or framework record is created successfully.

**Preconditions:** User must be on the "Create Girl", "Create Volunteer", or "Create Framework" form.

**Steps:**
1. Enter valid data in all required fields.
2. Click the "Submit" button.

**Expected Result:** A success message is displayed indicating the record was created successfully.

---

## Additional Test Cases Based on Provided Files:

### Test Case Name: Validate Admin Details Update

**Description:** Ensure the system correctly updates admin details.

**Preconditions:** User must be on the "Edit Details" form.

**Steps:**
1. Update the name, phone, and email fields with valid data.
2. Click the "Update" button.

**Expected Result:** The system displays a success message indicating that the details were updated successfully.

---

### Test Case Name: Login Functionality

**Description:** Ensure the login functionality works correctly.

**Preconditions:** User must be on the "Login" form.

**Steps:**
1. Enter a valid email and password.
2. Click the "Login" button.

**Expected Result:** The user is logged in successfully and redirected to the home page. If the password has not been changed, a reminder is displayed.

---

### Test Case Name: Admin Addition

**Description:** Ensure the system correctly adds a new admin.

**Preconditions:** User must be on the "Admin Details" form.

**Steps:**
1. Enter a name, email, and phone number for the new admin.
2. Click the "Add New Admin" button.

**Expected Result:** The system displays a success message indicating that the admin was added successfully, and the new admin appears in the admin list.

---

### Test Case Name: Messaging Functionality

**Description:** Ensure the messaging functionality works correctly.

**Preconditions:** User must be on the "Messaging" form.

**Steps:**
1. Select a recipient from the list.
2. Enter a message.
3. Click the "Send" button.

**Expected Result:** The message is sent successfully, and a notification is sent to the recipient.

---

### Test Case Name: Notification Display

**Description:** Ensure the notifications are displayed correctly.

**Preconditions:** User must be on the "Notifications" form.

**Steps:**
1. Click the notification icon to open the notification window.
2. Verify that notifications are displayed correctly.

**Expected Result:** All notifications are displayed correctly, and the user can delete individual notifications or all notifications.

---

### Test Case Name: Documentation Management

**Description:** Ensure the system correctly manages documentation records.

**Preconditions:** User must be on the "Documentation" section of the "Create Girl" form.

**Steps:**
1. Add a new documentation record.
2. Edit an existing documentation record.
3. Delete a documentation record.
4. Mention an admin in a documentation record.

**Expected Result:** Documentation records are added, edited, and deleted correctly. Mentions are notified appropriately.

