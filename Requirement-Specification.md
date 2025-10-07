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
## 3.1.1 Numbered and Described
## 3.1.2 EARS format: "When [event], the system shall [response]")
## 3.1.3 Include Specification by Example or BDD format (e.g., Gherkin)
## 3.2 Non-Functional Requirements
## 3.2.1 Performance (e.g., "95% of requests shall return in under 2 seconds")
## 3.2.2 Security (e.g., "Only authenticated users can access admin API")
## 3.2.3 Usability, Reliability, Compliance
## 3.3 External Interface Requirements
## 3.3.1 Performance Requirements
## 3.3.2 Safety Requirements
## 3.3.3 Security Requirements
## 3.3.4 Software Quality Attributes
## 3.3.5 Business Rules  
## 3.4 System Features

## 4. Other Requirements
## 4.1 Database Requirements
## 4.2 Legal and Regulatory Requirements
## 4.3 Internationalization and Localization
## 4.4 Risk Management (FMEA Matrix)

# 5. Appendices

## 5.1 Glossary
## 5.2 Use Cases and Diagrams
## 5.3 To Be Determined (TBD) List