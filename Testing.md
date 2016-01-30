This is a note to all future developers.

There are some differences between the server and the remote version. 95% of the time, working on the heroku version and the local version will suffice, however, testing features, especially admin features that we cannot directly access can be extremely difficult to debug.

Traditional Approach:
We need to talk to UGO, have them reproduce the error and then talk to Professor Rosenthal and have him give us the log file. This is extremely bothersome and time consuming for everyone.

New Approach:
Set Ruby on Rails and Angular.JS end-to-end test cases. Run the test cases locally to ensure the new updates do not break the old features. After deployment, have Professor Rosenthal run the test cases. If there are no errors, then the code should work on production. Otherwise, it doesn't work/