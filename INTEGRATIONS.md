FOR ALL INTEGRATIONS YOU WOULD NEED RIGHTS TO ALTER THE REPOSITORY
## Slack integration
For most slack integrations, you would use a slack app add on at the [slack app directory](https://andela.slack.com/apps) or if the applications you are trying to connect to slack uses web hooks for connection you would have to set up an [incoming webhook](https://andela.slack.com/apps/A0F7XDUAZ-incoming-webhooks?page=1)

## Pivotal Tracker
1. Decide which Tracker user’s API token you’d like to use for the service hook. Typically we advise to create a ‘pseudo’ user whose sole purpose is to pass commits to Tracker stories. You could name this user “Auto-Commits” or “Auto-Delivery,” whatever works for you.
2. Grab the API token for the user login you’ve decided on. After signing in as that user, this can be found on the Profile page. Just click the username in the upper right, and choose Profile from the dropdown. The API token will be clearly listed at the bottom of the page.
3. Access the GitHub repository that you plan to associate with Tracker and click the Settings link located along the right-hand side menu.
4. Select the Webhooks & Services page on the left. 
5. Choose the Add Service button located in the Services section and select PivotalTracker from the dropdown.
6. Enter the Tracker API token you grabbed earlier.
