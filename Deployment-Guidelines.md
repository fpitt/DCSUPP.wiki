### Phase 1 (Local)

The DCSUPP portal is a functioning app that includes private information (such as UTOR information, grades etc. that should not be displayed publicly). Please do not push iterations with known bugs or security leaks for deployment. 

1. Remove all console.log() statements in all Javascript Files.

2. Do not all push any migrations that will remove or destroy a database column. (We cannot risk deleting entire columns of user or project information. It is better to keep redundant and unused columns than to risk accidentally deleting an important column)

3. Please run the Angular.JS End-to-End test case to ensure the new iteration does not break any of the older functionalities. (In addition, add some End-To-End test cases for new functionalities)

