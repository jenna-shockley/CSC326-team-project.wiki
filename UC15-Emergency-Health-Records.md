![UC15 Diagram](https://media.github.ncsu.edu/user/6613/files/6a706d06-27e1-11e8-8698-4a2a64c77533)
## 15.1 Preconditions

An HCP or Emergency Responder is a registered user of the iTrust2 system (UC1). The user has authenticated in the system (UC2).

## 15.2 Main Flow

The user can search for a patient by their MID or their name [S1]. Upon selecting a patient [S2], a report should be generated showing the patient's:
* name
* age
* date of birth
* gender
* blood type
* a list of all short-term diagnoses for the patient within the last 60 days
* a list of all prescriptions the patient has recently received [S3].

## 15.3 Sub-flows

* [S1] The user searches for the patient using either their MID or their name [E1][E2][E3].
* [S2] If their are multiple patients with the same name, the user selects the desired patient from the list of possible patients.
* [S3] A report is generated showing the patient's name, age, date of birth, gender, blood type, a list of all diagnoses  codes for chronic diagnoses for the patient as well as short-term diagnoses within the last 60 days (displayed with the ICD-10 code and sorted by recent first, highlighting which are considered chronic), and a list of all prescriptions the patient has recently received (within the last 90 days); for each, display the NDC code and prescription name, again sorted with the most recent ones first.

## 15.4 Alternative Flows

* [E1] The system prompts the user to correct the format of the name or MID field because the input of that data field does not match that specified in Section 6.6.
* [E2] If a user enters an unrecognized MID number, the user is informed "No user found with provided MID number."
* [E3] If a user enters an unrecognized name, the user is informed "No user found with provided name."

## 15.5 Logging

|  Transaction Code  | Verbose  Description  | Logged In MID | Secondary MID |  Transaction Type | Patient |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1501  | Patient Record Viewed  | HCP or Emergency Responder | patient | View | Yes |

## 15.6 Data Format
| Field | Format |
| :---         |     :---:      |
| Name   | Up to 20 alpha characters and symbols -, ', and space |
| MID     | A valid MID for a user within the system |
## 15.7 Acceptance Scenarios
**Scenario 1:: Retrieve Valid User's Emergency Records Using Name** An existing Emergency Responder user enters an existing patient's name. A list of all patient's with that name appears and the user selects the desired patient. The emergency health record for the patient is generated.

**Scenario 2:: Retrieve Valid User's Emergency Records Using MID** An existing Emergency Responder user enters an existing patient's MID number. The emergency health record for the patient is generated.

**Scenario 3:: Retrieve Invalid User's Emergency Records Using MID** An existing Emergency Responder user enters an MID number for a patient that does not exist in the system. A message displays "No user found with provided MID number."

**Scenario 4:: Retrieve Invalid User's Emergency Records Using Name** An existing Emergency Responder user enters a name for a patient that does not exist in the system. A message displays "No user found with provided name."
