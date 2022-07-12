Prepared by:

Gerard Prats, Robert Randolph, Josh Friesner, and Theresa Sherman

07/08/2022

***

## OBJECTIVES AND TASKS


### Objectives


To verify the functionality of the API and front-end to make sure the they meet the MVP requirements. 
To make sure defects get detected and fixed before deployment.

### Tasks

We will perform Unit tests to verify service functionality. Selenium and Cucumber to verify user stories are met on the front end. Postman will be used to verify endpoints before front-end implementation. log4j for logging. 


***
## SCOPE

### General


The user stories we will focus on are as follows:
* Users can create a personal account and login.
* Users can register a dog to their account with their dogs information.
* Users can edit their personal information
* Users can edit their dog information
* Users can see their OWN information/dogs
* Users can delete their registered dog
- Users can schedule a day to drop their dog(s) off.
    - Users can request a service with their drop-off
- Users can see their current scheduled days
    - Users can cancel a scheduled day
- Owner can see all owners/dogs
* Owner checks-in the dog at the doggy-care (when the dog is physically there)
* Owner can checkout the dog


***
## TESTING STRATEGY

Once we have ran tests we will, as a team, update the use of our Test Cases document.
Unit Testing

Definition:

We will aim for a 70% coverage of our services. We will use Eclipse's coverage report to determine coverage.

Participants:

Everyone will participate.

Methodology:

JUnit, Mockito, and Selenium will be use to create the unit tests. Everyone will write test scripts for what they are working on.

System and Integration Testing

Definition:

Creating test cases to test user stories.

Participants:

Everyone will participate.

Methodology:

JUnit suite, Selenium and Cucumber.
