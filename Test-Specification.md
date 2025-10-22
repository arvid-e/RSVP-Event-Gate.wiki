# Tests
This application is covered by unit tests and manual tests to make sure the core requirements are covered and that the backend is functioning properly. 

# Unit tests
Unit tests has been made for the application. These tests are made using **Vitest** and cover the backend to make sure the services, controller and routes are working propery. 

## Running the tests

`npm run test`

## Unit test results
<img width="982" height="374" alt="Screenshot from 2025-10-21 14-49-15" src="https://github.com/user-attachments/assets/deeb18f8-54bc-413e-a204-590f88ee0375" />


# Manual tests

### TC 1.1 Form submission

Requirements:
- FR-1.1.1: A sign-up form can be used to submit for attendees.
- FR-1.1.2: It MUST be possible to see all attendees in a list.
- FR-1.2.1: The sign-up form MUST contain fields for Email, password, name, links and date.
- FR-2.1.1: The sign-up form MUST validate that the Email format is correct using the common-string-validator module.
- FR-2.1.2: Feedback MUST be displayed showing when the Email field is valid or not valid.
- FR-2.2.1: The sign-up form MUST validate that the username format is correct using the common-string-validator module.
- FR-2.2.2: Feedback MUST be displayed showing when the username field is valid or not valid.
- FR-2.3.1: The sign-up form MUST validate that the date format is correct using the common-string-validator module, for the generated form date.
- FR-2.4.1: The sign-up form MUST validate that the URL's added are valid using the common-string-validator module.
- FR-2.4.2: It MUST be possible to tell the difference when the url is valid or not valid.
- FR-2.5.2: The sign-up form MUST validate that the password is safe enough using the common-string-validator module.
- FR-2.5.3: It MUST be possible to tell the difference when the password is valid or not valid.


Steps:

1. Visit the application website.
2. Try to submit the form without filling it in.
3. Fill in one field and try to submit the form.
4. Fill in all the fields so that they are valid.
5. Submit the form.
6. Refresh the page.
7. Find your entry in the attendance list.

### Expected result

- An answer form exists that contains the following fields:
  - Name, Email, Password, Link, Date
- The submit button cannot be pressed if the form is not filled in with valid fields.
- When filling in a field it gives instant feedback if its valid or not, showing green or red.
- The submit button can be pressed when all fields are valid.
- When the form is submitted and page refresh, the entry can be found in the attendance list.

### TC 1.2 Reset the event

Requirements:
- FR-1.1.3: It MUST be possible be reset the event and make a new one.


Steps:
1. Take note of the event name.
2. If the attendance list doens't have any attendees, submit one.
3. Click the reset button.
4. Fill in a new name.
5. Press confirm on the popup warning.
6. Check if the event name has changed.
7. Check if the attendee list if empty.

### Expected result
- Event name changes successfully when choosing a new one.
- The attendee list gets emptied on event reset.



### TC 1.3 Answer edit using password

Requirements:
- FR-2.5.1: A password can be used to edit a submitted form.

Steps:
1. Make a new form submission if you don't have one.
2. Find your name in the attendee list.
3. Click on the edit button on your entry.
4. Fill in new information.
5. Press done.
6. Check if the information has changed.

### Expected result
- There is an edit button on your entry.
- The information changed on pressing edit, filling new info and pressing done.

### TC 2.1 Data persistency

Requirements:
- FR-3.1.1: The answers MUST be saved persistently.

Steps:
1. Visit the RSVP Event Gate website.
2. Make an attendance submission.
3. Confirm your entry in the attendee list.
4. Open another browser in incognito mode and visit the website.
5. Confirm your entry in the attendee list.


### Expected result
- The entry in the attendee list should still be there on other devices and browers.
- Make sure the data is not just saved in the browser.


### Result

Requirement ID | Test ID | Result
-- | -- | -- 
FR1.1.1  | TC1.1  | PASS
FR1.1.2  | TC1.1  | PASS
FR1.1.3  | TC1.2  | PASS
FR1.2.1  | TC1.1  | PASS
FR2.1.1  | TC1.1  | PASS
FR2.1.2  | TC1.1  | PASS
FR2.2.1  | TC1.1  | PASS
FR2.2.2  | TC1.1  | PASS
FR2.3.1  | TC1.1  | PASS
FR2.4.1  | TC1.1  | PASS
FR2.4.2  | TC1.1  | PASS
FR2.5.1  | TC1.3  | FAIL
FR2.5.2  | TC1.1  | PASS
FR2.5.3  | TC1.1  | PASS
FR2.6.1  | TC1.1  | PASS
FR2.5.2  | TC1.1  | PASS
FR3.1.1  | TC2.1  | PASS
FR4.1.1  | TC1.1  | PASS



</body></html>