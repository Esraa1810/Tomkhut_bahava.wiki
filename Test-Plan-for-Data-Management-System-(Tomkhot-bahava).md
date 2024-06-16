 
## **Test Case Name: Validate Israeli ID**
**Description:** Ensure the system correctly validates Israeli ID numbers when creating girl and volunteer records.

**Preconditions:** User must be on the "Create Girl" or "Create Volunteer" form.

**Steps:**

Enter an invalid Israeli ID in the "ID" field.
Click the "Submit" button.
Expected Result: An error message is displayed indicating that the ID is invalid.
 
## **Test Case Name: Validate Phone Number**
**Description:** Ensure the system correctly validates phone numbers when creating girl, volunteer, and framework records.

**Preconditions:** User must be on the "Create Girl", "Create Volunteer", or "Create Framework" form.

**Steps:**

Enter an invalid phone number in the "Phone Number" field.
Click the "Submit" button.
Expected Result: An error message is displayed indicating that the phone number is invalid.
 
## **Test Case Name: Search Functionality****
**Description:** Ensure the search functionality works correctly for girls, volunteers, and frameworks by name or phone number.

**Preconditions:** User must be on the "Search" form.

**Steps:**

Enter a name or phone number in the search field.
Click the "Search" button.
Expected Result: The correct records matching the search criteria are displayed.
 
## **Test Case Name: Query Interface****
**Description:** Ensure the system can query and display a list of girls, volunteers, or frameworks based on specific criteria such as city, status, or role.

**Preconditions:** User must be on the "Query" form.

Steps:

Select a criterion, such as city (e.g., Jerusalem).
Click the "Search" button.
Expected Result: A list of girls, volunteers, or frameworks matching the selected criteria is displayed.

## **Test Case Name: Validate Birth Date****
**Description:** Ensure the system correctly validates that the birth date is not in the future when creating a girl or volunteer record.

**Preconditions:** User must be on the "Create Girl" or "Create Volunteer" form.

**Steps:**

Enter a future date in the "Birth Date" field.
Click the "Submit" button.
Expected Result: An error message is displayed indicating that the birth date cannot be in the future.

## **Test Case Name: Validate Unique Phone Number****
**Description:** Ensure the system correctly checks for unique phone numbers when creating girl, volunteer, and framework records.

**Preconditions:** User must be on the "Create Girl", "Create Volunteer", or "Create Framework" form.

**Steps:**

Enter a phone number that already exists in the system.
Click the "Submit" button.
Expected Result: An error message is displayed indicating that the phone number already exists in the system.

## **Test Case Name: Display Error Messages****
**Description: **Ensure the system displays appropriate error messages for invalid input data when creating a record.

**Preconditions:** User must be on the "Create Girl", "Create Volunteer", or "Create Framework" form.

**Steps:**

Enter invalid data in various fields.
Click the "Submit" button.
Expected Result: Error messages are displayed next to each invalid field.
 
## **Test Case Name: Validate Non-Israeli ID Checkbox****
**Description:** Ensure the system correctly enables/disables the ID field based on the non-Israeli ID checkbox.

**Preconditions:** User must be on the "Create Girl" form.

**Steps:**

Check the "Non-Israeli ID" checkbox.
Verify the "ID" field is disabled.
Uncheck the "Non-Israeli ID" checkbox.
Verify the "ID" field is enabled.
Expected Result: The "ID" field is correctly enabled/disabled based on the checkbox.
 
## **Test Case Name: Validate Support Data****
**Description:** Ensure the system correctly validates the support data fields when creating a support record for a girl.

**Preconditions:** User must be on the "Create Girl" form and have added a support record.

**Steps:**

Enter invalid data in the support record fields (e.g., end date before start date).
Click the "Submit" button.
Expected Result: Error messages are displayed for the invalid support data fields.

## **Test Case Name: Display Success Message****
**Description:** Ensure the system displays a success message when a girl, volunteer, or framework record is created successfully.

**Preconditions:** User must be on the "Create Girl", "Create Volunteer", or "Create Framework" form.

**Steps:**

Enter valid data in all required fields.
Click the "Submit" button.
Expected Result: A success message is displayed indicating the record was created successfully .