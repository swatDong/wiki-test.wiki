# Debug Teams App (F5) in Visual Studio Code

This document describes how debug works on a Teams App, including the step-by-step flow after clicking F5 in VSCode, as well as where to customize each step.

There are three files defining the details F5 steps, `.vscode/launch.json`, `.vscode/tasks.json`, and `teamsapp.local.yml`.

- `launch.json` - this is the entrypoint of VSCode F5. It defines the final launch target (for Teams App it's opening web client in browser) and the `preLaunchTask` to be executed before launching final target.
- `tasks.json` - this defines all tasks to be executed by VSCode. There is one entry task which consists of several small tasks, while some of those tasks reference `teamsapp.local.yml` to represent teams app lifecycle.
- `teamsapp.local.yml` - this defines teams app specific lifecycles. Each lifecycle contains a set of teams app specific actions.

Following shows the step-by-step flow after clicking F5, and the place where each step is defined in.

![F5-Flow-in-VSCode](./vsc-f5.png)

1. The `preLaunchTask` property in `launch.json` is pointed to a task defined in `tasks.json`. That task is an entrypoint and consists of several other tasks. The task set can be customized in `tasks.json`.
    ``` json
    // launch.json
    {
    ...
      "preLaunchTask": "Start Teams App Locally",
    ...
    }
    ```
    ``` json
    // tasks.json
    {
        "label": "Start Teams App Locally",
        // consists of other tasks
        "dependsOn": [
            "Validate prerequisites",
            "Start local tunnel",
            "Create resources",
            "Install tools and Build project",
            "Start services"
        ],
        "dependsOrder": "sequence"
    }
    ```

2. Task `Validate prerequisites` is to check and auto-resolve prerequisites required by debugging. This task can be customized in `tasks.json`.

3. If your Teams App has capability `bot`, task `Start local tunnel` is to launch a local tunnel service (ngrok) to make your local bot message endpoint public. This task can be customized in `tasks.json`.

4. Task `Create resource` is to execute lifecycle `provision` to prepare Teams App related resources. It's referencing `teamsapp.local.yml` so the steps and actions can be customized in `teamsapp.local.yml`.
    ``` json
    // tasks.json
    {
        "label": "Create resources",
        "type": "teamsfx",
        "command": "provision",
        "args": {
            // reference teamsapp.local.yml
            "template": "${workspaceFolder}/teamsapp.local.yml",
            "env": "local"
        }
    }
    ```

5. Task `Install tools and Build project` is to execute lifecycle `deploy` to ensure local project is runnable. It's referencing `teamsapp.local.yml` so the steps and actions can be customized in `teamsapp.local.yml`.
    ``` json
    // tasks.json
    {
        "label": "Install tools and Build project",
        "type": "teamsfx",
        "command": "deploy",
        "args": {
            // reference teamsapp.local.yml
            "template": "${workspaceFolder}/teamsapp.local.yml",
            "env": "local"
        }
    }
    ```

6. Task `Start services` is to launch local project. It usually contains one or more tasks to run different commands `npm run xxx` to launch local service directly or launch certain dependency service(s). All these tasks can be customized in `tasks.json`.

7. The `url` property in `launch.json` defines the target URL to be opened in browser. Usually it's in format <u>*...teams.microsoft.com/...**\${local:teamsAppId}**?...**\${account-hint}**...*</u>. The two place holders ***local:teamsAppId*** and ***account-hint*** will be replaced dynamically by Teams Toolkit to navigate to the correct Teams App.
