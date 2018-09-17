![UC1 Diagram](https://media.github.ncsu.edu/user/6613/files/799a027e-27e6-11e8-9856-3133379d172b)
## 1.1 Preconditions
The iTrust2 Admin has authenticated themselves in the iTrust2 Medical Records system UC3.

## 1.2 Main Flow
The admin selects the option to create a user [S1] or delete a user [S2]. A success message is displayed and the action is logged.

## 1.3 Sub-flows
* [S1]: An Admin enters a user name, a password, confirm password, the role, and if the user is enabled (or active) in the system. The Admin presses the button to add the user [E1][E2]. The user name serves as the User's Medical ID (MID). The possible roles are:
    * Patient
    * Health Care Provider (HCP)
    * Admin
    * Emergency Responder
    * Lab Tech
* [S2]: An Admin selects a user from the list of possible users, confirms the delete, and presses the button to delete the user.
## 1.4 Alternative Flows
* [E1] The system prompts the Admin to correct the format of a required data field because the input of that data field does not match that specified in Section 1.6.
* [E2] The password and repeated password must match or an error is displayed.
## 1.5 Logging
|  Transaction Code  | Verbose  Description  | Logged In MID | Secondary MID |  Transaction Type | Patient Viewable |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 100 | New user created | Admin | User | Create | No |
| 101 | View user | Admin | User | View | No |
| 102 | View users | Admin | N/A | View | No |
| 103 | Delete user | Admin | User | Delete | No |
| 104 | Update user | Admin | User | Edit | No |
## 1.6 Data Format
| Field | Format |
| :---         |     :---:      |
| User Name | Between 6 and 20 alpha characters and symbols - or _ |
| Password | Between 6 and 20 characters |
| Repeated password | Between 6 and 20 characters |
## 1.7 Acceptance Scenarios
**Scenario 1:: Create Valid Lab Tech** An existing admin user enters a valid user name, a valid password, valid confirm password, the role which is Lab Tech, and if the user is enabled (or active) in the system. They then press the button to add the user and the lab tech is added to the system.

**Scenario 2:: Delete Valid Lab Tech** An existing admin user selects an existing lab tech from the list and clicks delete. The lab tech is removed from the system.

**Scenario 3:: Create Valid Emergency Responder** An existing admin user enters a valid user name, a valid password, valid confirm password, the role which is Emergency Responder, and if the user is enabled (or active) in the system. They then press the button to add the user and the Emergency Responder is added to the system.

**Scenario 4:: Create Invalid Emergency Responder** An existing admin user enters a invalid user name such as "@!#7896", a valid password, valid confirm password, the role which is Emergency Responder, and if the user is enabled (or active) in the system. They then press the button to add the user. A message appears stating that the format for the user name is invalid.