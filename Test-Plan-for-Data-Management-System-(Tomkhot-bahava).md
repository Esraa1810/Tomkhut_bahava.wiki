# Test Cases

## 1. Validate Israeli ID

**Description:** Ensure the system correctly validates Israeli ID numbers when creating girl and volunteer records.

**Preconditions:** User must be on the "Create Girl" or "Create Volunteer" form.

**Steps:**
1. Enter an invalid Israeli ID in the "ID" field.
2. Click the "Submit" button.

**Expected Result:** An error message is displayed indicating that the ID is invalid.

---

## 2. Validate Phone Number

**Description:** Ensure the system correctly validates phone numbers when creating girl, volunteer, and framework records.

**Preconditions:** User must be on the "Create Girl", "Create Volunteer", or "Create Framework" form.

**Steps:**
1. Enter an invalid phone number in the "Phone Number" field.
2. Click the "Submit" button.

**Expected Result:** An error message is displayed indicating that the phone number is invalid.

---

## 3. Search Functionality

**Description:** Ensure the search functionality works correctly for girls, volunteers, and frameworks by name or phone number.

**Preconditions:** User must be on the "Search" form.

**Steps:**
1. Enter a name or phone number in the search field.
2. Click the "Search" button.

**Expected Result:** The correct records matching the search criteria are displayed.

---

## 4. Query Interface

**Description:** Ensure the system can query and display a list of girls, volunteers, or frameworks based on specific criteria such as city, status, or role.

**Preconditions:** User must be on the "Query" form.

**Steps:**
1. Select a criterion, such as city (e.g., Jerusalem).
2. Click the "Search" button.

**Expected Result:** A list of girls, volunteers, or frameworks matching the selected criteria is displayed.

---

## 5. Validate Birth Date

**Description:** Ensure the system correctly validates that the birth date is not in the future when creating a girl or volunteer record.

**Preconditions:** User must be on the "Create Girl" or "Create Volunteer" form.

**Steps:**
1. Enter a future date in the "Birth Date" field.
2. Click the "Submit" button.

**Expected Result:** An error message is displayed indicating that the birth date cannot be in the future.

---

## 6. Display Error Messages

**Description:** Ensure the system displays appropriate error messages for invalid input data when creating a record.

**Preconditions:** User must be on the "Create Girl", "Create Volunteer", or "Create Framework" form.

**Steps:**
1. Enter invalid data in various fields.
2. Click the "Submit" button.

**Expected Result:** Error messages are displayed next to each invalid field.

---

## 7. Validate Non-Israeli ID Checkbox

**Description:** Ensure the system correctly enables/disables the ID field based on the non-Israeli ID checkbox.

**Preconditions:** User must be on the "Create Girl" form.

**Steps:**
1. Check the "Non-Israeli ID" checkbox.
2. Verify the "ID" field is disabled.
3. Uncheck the "Non-Israeli ID" checkbox.
4. Verify the "ID" field is enabled.

**Expected Result:** The "ID" field is correctly enabled/disabled based on the checkbox.

---

## 8. Validate Admin Details Update

**Description:** Ensure the system correctly updates admin details.

**Preconditions:** User must be on the "Edit Details" form.

**Steps:**
1. Update the name, phone, and email fields with valid data.
2. Click the "Update" button.

**Expected Result:** The system displays a success message indicating that the details were updated successfully.

---

## 9. Login Functionality

**Description:** Ensure the login functionality works correctly.

**Preconditions:** User must be on the "Login" form.

**Steps:**
1. Enter a valid email and password.
2. Click the "Login" button.

**Expected Result:** The user is logged in successfully and redirected to the home page. If the password has not been changed, a reminder is displayed.

---

## 10. Admin Addition

**Description:** Ensure the system correctly adds a new admin.

**Preconditions:** User must be on the "Admin Details" form.

**Steps:**
1. Enter a name, email, and phone number for the new admin.
2. Click the "Add New Admin" button.

**Expected Result:** The system displays a success message indicating that the admin was added successfully, and the new admin appears in the admin list.

---
