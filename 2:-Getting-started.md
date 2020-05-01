## Opening project in local development environment (windows)
* open visual studio code
* click `file` on the toolbar
* click `open folder` on the revealed drop down
* navigate to the project folder in the pop up file explorer
* click on the project folder
* click `select folder` on the pop up file explorer

## Running locally
* run `sam local start-api` on the command line whilst in the project folder

*This will start a local instance of the API however the service will error when calls are made as the serverless functions and database are not currently configured to work with this service*