![UML](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/blob/master/UC17%20UML.jpg)

The design for UC17 can be broken down into two parts.  One part that shows how admins can add, edit, delete, and view new lab codes.  The other part is how other users in the system can use these lab codes when assigning lab procedures to office visits.

The design for the admin functionality of this use case heavily models the existing drug functionality.  Starting from the front end, we have added labCodes.html.  Similar to drugs.html, this interface allows admins to add, edit, view, and remove lab codes.  The layout and flow of the page will likely look very similar to drugs.html.  This page then calls API controller methods from another class we added called APILabCodeController.  We also added a method in AdminUserController to retrieve the form for any new/edited lab codes.

The new API controller and html create and edit a lab code using the LabCodeForm class, which stores basic information for any lab code.  The lab code information is then stored in the database via our new persistent class, LabCode.  This class also has methods for retrieving lab codes by LOINC, by ID, or retrieving all lab codes.

The design for how patients and HCPs interact with lab procedures models how they already interact with prescriptions and diagnoses.  Three existing html files, documentOfficeVisit, editOfficeVisit, and viewOfficeVisits will need to be edited to add lab procedure functionality.  A new section that can be used for adding or removing lab procedures will be added to documentOfficeVisit and editOfficeVisit, similar to the existing section for prescriptions.  The same section will added to viewOfficeVisits, but without the add/remove functionality.

These html files will use JavaScript to call methods in a new API class called APILabProcController for adding, deleting, and retrieving lab procedures.  Lab procedures will be added using another new form class, LabProcForm, which stores essential information for a lab procedure.  A new persistent class, LabProc, will also be added to store lab procedures in the database, as well as retrieve them from the database. 

Storing a lab procedure requires both a priority and a status, so enums will be made for both priority and status to be used by the LabProc class. An API method called getPriorities will also be added to the APIEnumController to retrieve priorities from the front-end.

OfficeVisitForm and OfficeVisit will need to be updated to store lists of lab procedures associated with an office visit.  The save method of OfficeVisit will be updated as well to ensure lab procedures are properly saved or deleted when an office visit is updated.

A new method in APIUserController called getLabTechs will be added so the front-end can retrieve a list of lab techs with the number of lab procedures currently assigned to each of them.

A new html page will need to be added for lab techs called labProcs.html.  This page will allow lab techs to view and edit lab procedures assigned to them.  It will use the APILabProcController, LabProcForm, and LabProc classes to get lab procedures for the lab tech signed in, and to edit any lab procedures.  We also need a method called labProc in LabTechController to retrieve this new page.

New transaction types were added for logging events from the use case.

We will also need to update layout.html so that lab techs can navigate to labProcs.html and admins can navigate to labCodes.html.

