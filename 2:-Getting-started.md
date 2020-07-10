## Opening project in local development environment (windows)
* open visual studio code
* click `file` on the toolbar
* click `open folder` on the revealed drop down
* navigate to the project folder in the pop up file explorer
* click on the project folder
* click `select folder` on the pop up file explorer

## Running locally
* Run `sam build` on the command line whilst in the project folder
* Create a local environment variable json file e.g. local-env.json, and use it to specify the DynamoDB table you want your local instance to connect to:
```
{
    "Parameters": {
        "TABLE_NAME": "rekommend-dev-Table-WAOZIKOZVYEY"
    }
}
```
* Start the local instance with the command `sam local start-api --env-vars local-env.json`

