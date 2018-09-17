![Diagram](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/blob/master/UC16%20Diagram.jpeg)

## 16.1 Preconditions
A patient or an HCP is a registered user of the iTrust2 system (UC1). The user has authenticated in the system (UC2).

## 16.2 Main Flow
A patient should be able to have multiple personal representatives, and one patient should be able to serve as the personal representative for multiple other patients. A patient should be able to declare their own personal representatives [S1][E1][E2], undeclare themselves as a personal representative (removing their status as someone else’s personal representative) [S2] and undeclare someone as their personal representative (removing someone else’s status as one of their personal representatives) [S3]. A patient should be able to view who they are a personal representative for and who are their personal representatives [S4]. A HCP should be able to declare personal representatives for a patient and view who a patient represents and is represented by [S5][E1][E2].

## 16.3 Sub-flows
* [S1] The patient declares their own personal representative by entering the name or MID of the patient [E1][E2][E3][E4].
* [S2] The patient undeclares themselves as a personal representative for another patient. 
* [S3] The patient undeclares someone as their personal representative.
* [S4] The patient views who they are a personal representative for and who they are represented by.
* [S5] A HCP declares personal representatives for a patient by entering the name or MID of the patient and views who a patient represents and is represented by [E1][E2][E3][E4].

## 16.4 Alternative Flows
* [E1] Only a patient may be a personal representative.
* [E2] The patient name or MID entered is not found in the system.
* [E3] A patient cannot represent and be represented by the same patient.
* [E4] A patient cannot represent themselves.

## 16.5 Logging
|  Transaction Code  | Verbose  Description  | Logged In MID | Secondary MID |  Transaction Type | Patient |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1601  | Patient PR Viewed by patient | patient | patient | View | Yes |
| 1602  | Patient PR Viewed by HCP | HCP | patient | View | No |
| 1603  | Patient Declared their PR  | patient| patient | Create | Yes |
| 1604  | Patient Undeclared their PR  | patient | patient | Delete | Yes |
| 1605  | Patient Undeclared themselves as a PR  | patient | patient | Delete | Yes |
| 1606  | Patient PR Declared by HCP  | HCP | patient | Create | Yes |

## 16.6 Data Format
| Field | Format |
| :---         |     :---:      |
| Name   | Up to 20 alpha characters and symbols -, ', and space |
| MID     | A valid MID for a user within the system |

## 16.7 Acceptance Scenarios
**Scenario 1:: A patient views their Personal Representative**
An existing patient views their personal representative information. Can see what patient is their personal representative, and which patient they are a personal representative for.

**Scenario 2:: A patient declares their Personal Representative**
An existing patient declares an existing patient to be their personal representative. This change is reflected on both patients accounts in the system. 

**Scenario 3:: A patient undeclares their Personal Representative**
An existing patient undeclares an existing patient from being their personal representative. This change is reflected on both patients accounts in the system.

**Scenario 4:: A patient undeclares themselves as a Personal Representative**
An existing patient undeclares themselves from being a personal representative for an existing patient. This change is reflected on both patients accounts in the system.

**Scenario 5:: A HCP views a patient's Personal Representative**
An existing HCP views the account of an existing patient and can see which existing patient is their personal representative, and which existing patient the patient being viewed represents.

**Scenario 6:: A HCP declares a patient's Personal Representative**
An existing HCP declares an existing patient's personal representative. This change is reflected on the accounts of both existing patients, the representer and the representee. 



