## Deployment Steps

### Phase 1 (Local)

The DCSUPP portal is a functioning app that includes private information (such as UTOR information, grades etc. that should not be displayed publicly). Please do not push iterations with known bugs or security leaks for deployment. 

1. Remove all console.log() statements in all Javascript Files.

2. Do not all push any migrations that will remove or destroy a database column. (We cannot risk deleting entire columns of user or project information. It is better to keep redundant and unused columns than to risk accidentally deleting an important column)

3. Please run the Angular.JS End-to-End test case to ensure the new iteration does not break any of the older functionalities. (In addition, add some End-To-End test cases for new functionalities)

### Phase 2 (Heroku)

4. Test the local functionalities on the Heroku Environment. The Heroku environment is very similar to the CDF server. There are some functions that work properly in the development environment but breaks in the deployment environment. 

### Phase 3 (CDF Deployment)

5. Before asking CDF to push a new app version, please tag the version and record any changes. The development branch should be in sync with the remote version and the master branch is the current working version under development.

6. Ask CDF to run the Angular.JS End-to-End test. Testing the app on deployment is extremely bothersome for all parties. (We need to ask the administrator to replicate the bug, then ask the CDF admin to provide the exact Active Record error)

## CDF Deployment Instructions

This part of the wiki should be written in collaboration with the CDF administrators. Please record all updates in emails to save both parities time.

