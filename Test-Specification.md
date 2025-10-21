# Tests
Unit tests has been made for the application. These tests cover the backend to make sure the services and controller are working propery. 

## Running the tests

`npm run test`

## Unit test results
<img width="982" height="374" alt="Screenshot from 2025-10-21 14-49-15" src="https://github.com/user-attachments/assets/deeb18f8-54bc-413e-a204-590f88ee0375" />


## Manual tests

### TC 1.1 General test 

Steps:

1. Visit the application website.
2. Check if there exists a form, an attendee list and an event list on the homepage.
3. Look for a button that says create new event.
4. Press the button and fill in the required field that show up.
5. Press create event.
6. Check on the home page if your event has been added to the list.

### Expected result

- An answer form exists that contains the following fields:
  - Name, Email, Password, Link, Date
- It is possible to see a list of attendees.


### Result

Requirement ID | Test ID | Description | Result
-- | -- | -- | --
FR1.1.1 | TC1.1  | Verify user can access an answer form and attendee list | PASS
FR1.1.2  | TC1.1 | Verify that attendee can be viewed in a list| PASS
FR1.1.3  | TC1.1  | Verify that it is possible to create new events | FAIL
FR1.2.1  | TC1.1  | Very that the correct fields exist on the answer form | PASS






## Validation




</body></html>