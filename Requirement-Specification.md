# 1. Introduction
## 1.1 Purpose
Provide a service for sending invites to events and collect information about the attendees.
## 1.2 Intended Audience
* Event organizers.
## 1.3 Intended Use
Used by event organizers to send out invites to guests to collect information and to know how many will attend the event.
## 1.4 Product Scope
### Validation
* **Real-Time Validation**
  * The fields in the form should all be validated instantly using the common-string-validator module.
* **Disabled submit button**
  * The submit button should be disabled when not all fields are valid.
* **Visual feedback**
  * Instant visual feedback should be provided to be able to see when a field is valid or not using colors.

#### Functionality
* Data persistance using MongoDB.
* Form for signing up for an event.
* Display list of attendees for an event.
* Display information about the attendees.

### Out of Scope
* User accounts
* Sending Emails
* Multi-Event management
* Search filtering

## 1.5 Definitions and Acronyms
* **RSVP**
  * Abbreviation for the French phrase "Répondez s'il vous plaît," which translates to "Please respond."

# 2. Overall Description
## 2.1 User Needs
* Fields in the sign-up form are easy to read and understand.
* Provides obvious feedback when a field is valid or not.
* Can easily tell if the whole form is valid and the submit button can be pressed.

## 2.2 Assumptions and Dependencies
The RSVP Event Gate application will depend on the module **common-string-validator** for the validation of the fields in the sign-up form.

# 3. System Features and Requirements
## 3.1 Functional Requirements

### 1. Core Requirements


**1.1. General Requirements**
FR-1.1.1: A sign-up form for attendees MUST exist.  
FR-1.1.2: It MUST be possible for the event organizer to see all attendees in a list.
FR-1.1.2: It MUST be possible for the event organizer be able to create new event invitations.

**1.2. Form Requirements
FR-1.2.1: The sign-up form MUST contain fields for Email, password, name, links and attendance.  


### 2. Validation Requirements 

**2.1. Email Validation**  
FR-2.1.1: The sign-up form MUST validate that the Email format is correct using the common-string-validator module.  
FR-2.1.2: Feedback MUST be displayed showing when the Email field is valid or not valid.

**2.2. Username Validation**  
FR-2.2.1: The sign-up form MUST validate that the username format is correct using the common-string-validator module. 
FR-2.2.2: Feedback MUST be displayed showing when the username field is valid or not valid.

**2.3. Date Validation**  
FR-2.3.1: The sign-up form MUST validate that the date format is correct using the common-string-validator module, for the generated form date.  

**2.4. URL Validation**  
FR-2.4.1: The sign-up form MUST validate that the URL's added are valid using the common-string-validator module. 
FR-2.4.2: It MUST be possible to tell the difference when the url is valid or not valid.  

**2.5. Password Validation**  
FR-2.5.1: The sign-up form MUST validate that the password is safe enough using the common-string-validator module. 
FR-2.5.2: It MUST be possible to tell the difference when the password is valid or not valid. 

**2.5. Form Validation**  
FR-2.1.2: The sign-up form CANNOT be submitted if at least one field is not valid.  
FR-2.1.3: It MUST be possible to tell the difference when all fields are valid or not valid.  

### 3. Data Persistence Requirements
FR-3.1.1: The System MUST initialize a MongoDB connection upon application load.  
FR-3.1.2: The System MUST save successfully validated RSVP data to the 'rsvps' collection.

## 3.2 Non-Functional Requirements
## 3.2.1 Performance (e.g., "95% of requests shall return in under 2 seconds")
## 3.2.2 Security

## 3.2.3 Usability, Reliability, Compliance
## 3.3 External Interface Requirements
## 3.3.1 Performance Requirements
## 3.3.2 Safety Requirements
## 3.3.3 Security Requirements
## 3.3.4 Software Quality Attributes
## 3.3.5 Business Rules  
## 3.4 System Features

## 4. Other Requirements
## 4.1 Legal and Regulatory Requirements
