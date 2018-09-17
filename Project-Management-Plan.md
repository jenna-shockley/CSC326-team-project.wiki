# Project Management Plan

# Introduction

* Problem Statement: The iTrust2 system is an electronics health records system.  It currently allows patients and health care providers (HCP) to interact with each other.  It also has admin users that can add new users and have higher privilege than the other roles.  We would like to add a set of new enhancements to the iTrust2 system.  These enhancements include new user types, emergency health records, personal representatives, and lab procedures.  The new enhancements will make iTrust2 much more usable and complete.

* Goals & Benefits: 
The new code we write will be tested through both white box and system tests.  The system tests will be automated as well as written in our GitHub wiki and the white box tests will cover at least 70% of the code.  We will also write appropriate use cases per the given enhancements in order to grant the customer's wishes. The finished system will meet all of goals and will work to the customer's expectations.  The benefits are the customer will get what they want through our services. 
  * New User Types:  This enhancement allows emergency responders and lab techs to utilize iTrust2 functionality.  It is also necessary for the other enhancements to be implemented.
  * Emergency Health Records: This enhancement will allow HCPs to get health records swiftly when they have a patient in dire need. 
  * Personal Representatives: Personal representatives will give incapacitated patients a person to make decisions for them, since they will not be able to given that they are incapacitated.
  * Lab Procedures: This enhancement gives lab techs additional functionality and lets patients and HCPs see lab records in the iTrust2 system.
  * Updating Development Guide and Users Guide will be done so that the system can be used properly.

# Team Roles

## Iteration 0 Roles

* Team Leader: Bryan Arrington
* Development Leader: Cody Nesbitt
* Planning Leader: Noah Trimble
* Quality Assurance Leader/Process Leader: Jenna Shockley

## Iteration 1A Roles

* Team Leader: Jenna Shockley
* Development Leader: Bryan Arrington
* Planning Leader: Cody Nesbitt
* Quality Assurance Leader/Process Leader: Noah Trimble

## Iteration 1B Roles

* Team Leader: Noah Trimble
* Development Leader: Jenna Shockley
* Planning Leader: Bryan Arrington
* Quality Assurance Leader/Process Leader: Cody Nesbitt

## Iteration 2A Roles

* Team Leader: Cody Nesbitt
* Development Leader: Noah Trimble
* Planning Leader: Jenna Shockley
* Quality Assurance Leader/Process Leader: Bryan Arrington

## Iteration 2B Roles

* Team Leader: Bryan Arrington
* Development Leader: Cody Nesbitt
* Planning Leader: Noah Trimble
* Quality Assurance Leader/Process Leader: Jenna Shockley

# Process Plan

* Team Specific Processes
  * Using Discord for communication
  * Team meetings on Friday at noon at Hunt
  * Have 2 people review and approve each pull requests before merging
* GitHub Processes
  * Commit with an issue number
  * Push to your own branch
  * Never push directly to master
  * Only push to directly to development if it is a small fix
  * Label all issues
  * Keep a green ball on master
  * Make a bug report in the proper format when labeled as a bug

# Development Plan

## Iteration 0 Tasks

| Task                                                | Issue # | Owner   | Time Estimate | Actual Time |
|-----------------------------------------------------|--------:|---------|--------------:|------------:|
| Create project management plan | [#2](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/2) | Noah, Bryan | 1.5 hours | 1 hour |
| Create system tests | [#1](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/1) | Cody | 2 hours | 2 hours |
| Create requirements | [#3](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/3) | Jenna, Noah, Bryan | 3 hours | 3.5 hours |
| Github Setup | [#4](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/4) | Cody | 30 minutes | 30 minutes |

## Iteration 1A Tasks

| Task                                                | Issue # | Owner | Time Estimate | Actual Time |
|-----------------------------------------------------|--------:|-------|--------------:|------------:|
| Requirements and System Test Inspection | [#6](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/6)      | all | 30 minutes | 30 minutes |
| UML diagram | [#7](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/7) | Jenna, Noah | 2 hours | 3 hours |
| Wireframe | [#7](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/7) | Bryan | 1 hours | 1.5 hours |
| Cucumber Acceptance Features | [#8](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/8) | Cody | 1 hour | 1 hour |
| Front-end development for new user types | [#9](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/9)      | Bryan, Jenna | 3 hours | 3 hours |
| Back-end development for new user types | [#9](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/9)      | Noah, Cody | 3 hours | 0 hours |


## Iteration 1B Tasks

| Task                                                | Issue # | Owner | Time Estimate | Actual Time |
|-----------------------------------------------------|--------:|-------|--------------:|------------:|
| Design Inspection | [#10](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/10) | all | 30 minutes | 30 minutes  |
| Front-end development for UC16 | [#29](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/29) | Bryan  | 6 hours | 12 hours |
| Back-end development for UC16 | [#30](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/30) | Cody  | 6 hours | 6 hours |
| Front-end development for new user types | [#31](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/31)      | Jenna | 3 hours | 2 hours |
| Back-end development for new user types | [#32](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/32)      | Noah| 3 hours | 1 hour  |
| Automated Testing for new user types | [#33](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/33) | Noah | 2 hours | 1.5 hours |
| Automated Testing for UC16 | [#34](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/34) | Jenna, Noah | 4 hours | 2 hours |


## Iteration 2A Tasks

| Task                                                | Issue # | Owner | Time Estimate | Actual Time |
|-----------------------------------------------------|--------:|-------|--------------:|------------:|
| Code and Automated Test Inspection | [#12](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/12) | all | 30 minutes | 25 minutes |
| UML for UC15 | [#41](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/41) | Jenna | 2 hours | 1.5 hours |
| UML for UC17 | [#42](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/42) | Noah | 3 hours | 3 hours |
| Wireframes | [#43](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/43) | Bryan | 3 hours | 1.5 hours |
| Front-end development for UC16 | [#29](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/29) | Bryan | 3 hours | 3 hours |
| Automated tests for UC16 | [#34](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/34) | Jenna | 2 hours | 3 hours |
| API tests for UC16 | [#30](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/30) | Cody | 1 hour | 4 hours |
| Admin implementation for UC17 | [#44](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/44) | Cody | 3 hours | 1 hour |


## Iteration 2B Tasks

| Task                                                | Issue # | Owner | Time Estimate | Actual Time |
|-----------------------------------------------------|--------:|-------|--------------:|------------:|
| Design Inspection | [#16](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/16) | all | 30 minutes | 30 minutes  |
| Admin implementation for UC17 | [#44](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/44) | Cody | 3 hours | 3 hours |
| HCP/Patient implementation for UC17 | [#45](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/45) | Noah| 6 hours | 10 hours  |
| Labtech implementation for UC17 | [#46](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/46) | Bryan | 3 hours | 6 hours |
| UC15 implementation | [#47](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/47) | Jenna | 3 hours | 8 hours |
| HCP/Patient automated tests for UC17 | [#56](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/56) | Noah| 6 hours | 4.5 hours |
| Labtech automated testing for UC17 | [#60](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/60) | Bryan | 4 hours | 1 hour |
| Presentation Preparation | [#20](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/20) | all | 2 hours | 1 hour |

## Final Project Tasks

| Task                                                | Issue # | Owner | Time Estimate | Actual Time |
|-----------------------------------------------------|--------:|-------|--------------:|------------:|
| Deliver Product | [#18](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/18) | all | 5 hours | 7 hours  |
| Update System Test Plan | [#69](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/69) | all | 2 hours | 2 hours |
| Update UC16/UC17 Design | [#70](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/70) | Noah | 2 hours | 2 hours  |
| Update New Users/UC15 Design | [#71](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/71) | Jenna | 2 hours | 2 hours  |
| Update Guides | [#73](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/73) | all | 2 hours | 1 hour  |
| Bug Fixes | [Issues](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues?q=is%3Aopen+is%3Aissue+label%3Abug+label%3Aextra-credit) | all | 5 hours | 2 hours  |
| Admin automated tests for UC17 | [#58](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/58) | Cody | 4 hours | 4 hours |
| UC15 automated tests | [#59](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/59) | Jenna | 4 hours | 4 hours |

## Reflection Tasks

| Task                                                | Issue # | Owner | Time Estimate | Actual Time |
|-----------------------------------------------------|--------:|-------|--------------:|------------:|
| Make Reflection Document | [#21](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/issues/21) | all | 2 hours |  |

![Gantt Chart](https://github.ncsu.edu/engr-csc326-spring2018/csc326-TP-203-4/blob/Noah/GanttChart.JPG)