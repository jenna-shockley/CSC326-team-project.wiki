![UML Diagram](https://media.github.ncsu.edu/user/6613/files/38d33d62-43c2-11e8-86b3-35df9899efca)

When adding the new user roles of lab tech and emergency responder to the iTrust2 system, our design focuses on incorporating the code written for all users and personnel while adding a few things to create the new roles. First, we will have to update Role.java in the enums package with the two new roles, which will then be used by User.java. We will need to add two methods in this class, which will get all the responders and get all the lab techs for any future functionality where we may need to list them.

After creating the roles, we need to create two index.html pages for each new role to create their landing pages. These will be used in each roles controller class: ResponderController.java and LabTechController.java. These respective controller classes are where we can store any functionality that is required of a specific role and not of a generic user. We will also have to update layout.html to create the dropdown menus for each new user in the nav bar.

APIUserController.java gets users, updates them, and creates them. We will have to update this class to include functionality for the new roles.

The generic functionality for user to view and edit the demographics is already written for personnel in the UserController.java class. We just have to update the authorization to include lab techs and emergency responders for each method.

The AdminUserController.java class is what is currently being used by the admin to add and delete a user in the system. We will use this existing code for both of our new roles since they are both user types. In this class, we will have to update the method addUserSubmit() with the new roles. This will give the admin the ability to create and delete lab techs and emergency responders.

A limitation of this design is that it does not currently give lab techs and emergency responders any other functionality beyond a generic user. However, we are including the ability to add functionality later by adding classes that don't have much in them at the moment, such as the controllers, so that we can go and add more functionality to the specific roles later.