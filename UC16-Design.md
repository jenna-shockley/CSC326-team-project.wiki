![UML](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/blob/master/Updated%20UC16%20UML.jpg)

Most of the existing code in iTrust2 will not be touched when adding personal representatives since they are simply patients, which already exist in the system.  The classes that we will touch will provide functionality for attaching and detaching personal representatives to and from patients.  

Starting from the front end, we will have to update layout.html to add a new drop-down menu for adding/removing/viewing personal representatives on both the patient's page and the HCP's page.  A patient user can view, add, and remove personal representatives, and a HCP can view and add personal representatives to patients.  Functionality for adding, removing, and viewing personal representatives will be on two html pages, one for patient and one for hcp.

The pages added in the view will interact with the model via an existing API class called APIPatientController.  New methods were created to retrieve personal representatives for a patient and patients represented by a patient, add a personal representative if given a name or MID, and remove a personal representative as either a health care provider or a patient.  These methods will interact directly with the Patient class to actually manipulate the database.

A couple of changes needed to be made to the existing Patient class.  One change was to add sets of personal representatives of the Patient object and patients represented by the Patient object. These sets will be stored using a ManyToMany mapping in the database to prevent redundancy. Another change was to add a static method to get a patient by their first and last name.  The sets will be used to keep track of personal representatives for each patient and the method will help with retrieval of patients.  There will be methods for updating and retrieving the new sets.

The last change we made to the design for this use case was adding new transaction types to the TransactionType enum for logging purposes.

A limitation of this current design is having separate methods get manipulating/retrieving personal representatives depending on the user.