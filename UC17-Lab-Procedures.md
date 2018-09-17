![Diagram](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/blob/master/UC17Diagram.jpg)

## 17.1 Preconditions

The iTrust2 user has authenticated themselves in iTrust2 (UC2).

## 17.2 Main Flow

An admin must be able to create [S1], edit [S2], and delete [S3] lab procedure codes that are supported by the system.

When documenting an office visit (UC7), a HCP can select zero or more lab procedures to add to the visit [S4].  A HCP should be able to delete any lab procedure on one of their office visits until it has been marked as In Progress or Completed by the assigned Lab Tech [S5].  When viewing an office visit by a HCP, all associated lab procedures must be displayed [S6].

A Lab Tech should be able to view any lab procedures assigned to them [S7]. A Lab Tech should be able to update the status when they start working on it [S8], and upon Completing a procedure, edit the comments upon it [S9]. A Lab Tech should be able to assign any lab procedure currently assigned to them to another Lab Tech [S10].

When viewing an office visit by a patient, all associated lab procedures must be displayed [S11].

## 17.3 Sub-flows

* [S1] The admin enters information about the lab procedure code and presses the Submit button [E1].  A message confirms successful creation of the lab procedure code.
  * LOINC Code
  * Long Common Name
  * Component
  * Property
  * Method
* [S2] The admin views an existing lab procedure code.  He/she changes any information about the lab procedure code and presses the Submit button [E1].  A message confirms successful updating of the lab procedure code.
* [S3] The admin selects a lab procedure code to be removed and clicks the Remove button.
* [S4] The HCP selects zero or more lab procedures to add to an office visit while documenting an office visit.  To select a lab procedure the HCP selects the code of the procedure to add, and enters some additional information along with it [E2].  When selecting a Lab Tech to assign to the procedure, the HCP is shown how many procedures the Lab Tech currently has assigned to him/her.
  * Priority (from 1 to 4, with 1 as the highest priority)
  * Comments on the procedure
  * Lab Tech assigned to it
* [S5] The HCP deselects a lab procedure to remove in an office visit and clicks the Submit button [E3].
* [S6] The HCP views an office visit.  All associated lab procedures are displayed.  The following information is displayed with each lab procedure:
  * LOINC Code
  * Lab Tech
  * Priority
  * Comments
  * Status
* [S7] The Lab Tech views all lab procedures assigned to them.
* [S8] The Lab Tech selects a lab procedure assigned to them.  The Lab Tech updates the status to In Progress or Completed and clicks Submit.
* [S9] The Lab Tech selects a lab procedure with a Completed status.  The Lab Tech edits the comments on it and clicks Submit [E4].
* [S10] The Lab Tech selects a lab procedure assigned to them.  The Lab Tech assigns the procedure to another Lab Tech from a list of Lab Techs and clicks Submit.
* [S11] The Patient views an office visit.  All associated lab procedures are displayed.  The following information is displayed with each lab procedure:
  * LOINC Code
  * Priority
  * Date
  * Comments
  * Status

## 17.4 Alternative Flows

* [E1] The system prompts the admin to correct the input data format because it did not match acceptable data formats listed in Section 17.6.
* [E2] The system prompts the HCP to correct the input data format because it did not match acceptable data formats listed in Section 17.6.
* [E3] The system prompts the HCP to choose another lab procedure because the lab procedure cannot be marked as In Progress or Completed if it is to be deleted.
* [E4] The system prompts the Lab Tech to choose another lab procedure because the lab procedure must be marked as Completed in order to edit the comments on it. 

## 17.5 Logging

|  Transaction Code  | Verbose  Description  | Logged In MID | Secondary MID |  Transaction Type | Patient Viewable |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1701  | Add Lab Procedure Code  | Administrator | None | Create | No |
| 1702  | Edit Lab Procedure Code  | Administrator | None | Edit | No |
| 1703  | Delete Lab Procedure Code  | Administrator | None | Delete | No |
| 1704  | View Lab Procedure Codes  | Administrator | None | View | No |
| 1705  | Add Lab Procedure To Office Visit  | HCP | Lab Tech | Create | Yes |
| 1706  | Remove Lab Procedure From Office Visit | HCP | Lab Tech | Delete | Yes |
| 1707  | View Assigned Lab Procedure | Lab Tech | HCP | View | No |
| 1708  | Edit Assigned Lab Procedure | Lab Tech | HCP | Edit | No |

## 17.6 Data Format

| Field | Format |
| :---         |     :---:      |
| LOINC Code | 5 digits, a dash, 1 digit |
| Long Common Name | Up to 100 characters |
| Component | Up to 50 characters |
| Property | Up to 10 characters |
| Method | Up to 50 characters |
| Priority | Single integer from 1 to 4 |
| Comments | Up to 1024 characters |
| Status | "Not Started", "In Progress", or "Completed" |

## 17.7 Acceptance Scenarios

**Scenario 1:: Create New Lab Procedure Code** An existing admin clicks on the Lab Procedure tab and selects Create New Lab Procedure Code.  The admin fills in each field with valid data and clicks Submit.  A message is displayed saying "Lab Procedure Code successfully created."

**Scenario 2:: Edit Lab Procedure Code** An existing admin clicks on the Lab Procedure tab and selects Edit Lab Procedure Code.  The admin selects the lab procedure code he/she wants to edit from a list.  The admin fills in each field he/she wants to change with valid data and clicks Submit.  A message is displayed saying "Lab Procedure Code successfully updated."

**Scenario 3:: Delete Lab Procedure Code** An existing admin clicks on the Lab Procedure tab and selects Delete Lab Procedure Code.  The admin selects the lab procedure code he/she wants to delete from a list and clicks Remove. A message is displayed saying "Lab Procedure Code successfully removed."

**Scenario 4:: Add Lab Procedure To Office Visit** An existing HCP clicks on the Office Visits tab and selects Create Office Visit.  The HCP enters all the office visit information and selects a lab procedure code from the list of lab procedure codes.  He/she then enters a priority and comment for the lab procedure code selected.  He/she also selects a Lab Tech to assign the lab procedure to from a list of Lab Techs.  The HCP clicks Submit.  A message is displayed saying "Office Visit successfully created."

**Scenario 5:: Remove Lab Procedure From Office Visit** An existing HCP clicks on the Office Visits tab and selects Edit Office Visit.  The HCP selects an office visit from the list that has a lab procedure.  The HCP deselects a lab procedure that is In Progress or Completed and clicks Submit. A message is displayed saying "Office Visit successfully updated."

**Scenario 6:: Edit Assigned Lab Procedure** An existing Lab Tech clicks on the Lab Procedure tab and selects Edit Lab Procedure.  The Lab Tech selects a Lab Procedure from the list of Lab Procedures.  The Lab Tech selects another Lab Tech from a list of Lab Techs to assign the Lab Procedure to and clicks submit. A message is displayed saying "Lab Procedure successfully updated."