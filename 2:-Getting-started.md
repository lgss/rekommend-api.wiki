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

## Debugging locally
* Create a launch.json file in your .vscode folder with the following contents:
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Attach to SAM CLI",
            "type": "node",
            "request": "attach",
            "address": "127.0.0.1",
            "port": 5858,
            "localRoot": "${workspaceRoot}/src",
            "remoteRoot": "/var/task",
            "protocol": "inspector",
            "stopOnEntry": false
        }
    ]
}
```
* Start the local instance in debug mode with the command `sam local start-api --env-vars local-env.json -d 5858`
* As soon as an endpoint of the api is hit, it will pause and wait for the debugger to attach. In VS Code press the start debugging icon (or key F5) and it will attach and pause on any breakpoints you have created