# Teams Toolkit Preview Guide

## Yml Files

Teams Toolkit provides 2 yml files for each project, app.local.yml and app.yml. The app.local.yml file describes resources and actions used for debugging an app. The app.yml file describes an app's lifecycle stages and infrastructure.

## Lifecycles

An app developed with Teams Toolkit goes through a few lifecycle stages, local development, provision, deploy, and publish. Teams Toolkit lifecycles are defined in app.yml and app.local.yml files and can be customized to your liking.

## Actions

Actions are individual blocks of processes used in yml files to describe what happens in each app stage. Teams Toolkit provides a set of pre-defined actions that your project can integrate with. You can also write your own script actions to customize Teams Toolkit apps.

<b>[Learn more about actions](https://aka.ms/teamsfx-actions)</b>

## Environment variables

The yml files can read environment variables. Teams Toolkit use .env files located in the teamsfx folder to manage these variables.

The .env files follow the naming convention of .env.{environment-name}. For each lifecycle execution you are required to provide an environment name (local, dev, etc) and Teams Toolkit will load the corresponding .env.{environment-name} into the execution process.

You can also define variables in your current shell environment, Teams Toolkit will load these environment variables when running a lifecycle stage. Environment variables defined in the current shell overwrites variables defined in .env files on collision.

## app.local.yml

The newly generated app.local.yml file for an app with `bot` or `message extension` capability contains the following stages:
* registerApp: performs app registrations, e.g. registering a Teams app in developer portal or registering an Azure Active Directory app in Azure
* provision: provisions cloud resources, e.g. provisioning an bot in bot framework
* configureApp: configures the registered apps, e.g. updating a Teams app in developer portal
* deploy: install dependencies

The registerApp, provision, configureApp stages are ran together when the `Provision` process is triggered (through CLI `teamsfx provision` or clicking on the provision button in VS/VSCode). The `Provision` process would run these 3 stages in the order of registerApp, provision, configureApp.

Note that the newly generated app.local.yml file for an app with `tab` capability does not contain the provision stage, because its debugging process has no dependency on cloud resources.

<b>[Learn more about how to customize actions in app.local.yml](https://aka.ms/teamsfx-actions)</b>

## app.yml

The newly generated app.yml file for an app contains the following stages:
* registerApp: performs app registrations, e.g. registering a Teams app in developer portal
* provision: provisions cloud resources, e.g. provisioining cloud resources with ARM templates
* configureApp: configures the registered apps, e.g. updating a Teams app in developer portal
* deploy: deploys application code to cloud resources, e.g. deploying to Azure Storage
* publish: publishes a Teams app to the Teams app catalog

Like app.local.yml, the registerApp, provision, configureApp stages are ran in this order when the `Provision` process is triggered.

<b>[Learn more about how to customize actions in app.yml](https://aka.ms/teamsfx-actions)</b>


# Customize debugging process and infrastructure

## Integrate your own local tunneling tool for debug

Teams Toolkit use ngrok for tunneling, but you could customize the tunneling settings or use your own tunneling service by modifying .`vscode/tasks.json`. Visit [teamsfx local tunnel task](https://aka.ms/teamsfx-local-tunnel-task) for more details.

## Use your Developer Portal registered Teams app

To use your own Teams app instead of registering a new one with Teams Toolkit, you could delete the `teamsApp/create` action in the yml files. This will prevent Teams Toolkit from registering a new Teams app for you in Developer Portal. Once the action is removed, you could set the environment variable `TEAMS_APP_ID` to integrate it with your application code.

![yml-action-teams-app.create](./images/yml-action-teams-app-create.jpg)

<b>[Learn more about Teams Toolkit actions](https://aka.ms/teamsfx-actions)</b>

## Use your existing Azure Active Directory app

Teams Toolkit creates Azure Active Directory apps for projects with bot or single sign-on tab capabilities by default. However, you could use your own Azure Active Directory app by modifying the yml files. To use an existing Azure Active Directory app, you could remove the [`botAadApp/create`](https://aka.ms/teamsfx-actions/botaadapp-create), [`aadApp/create`](https://aka.ms/teamsfx-actions/aadapp-create), or [`aadApp/update`](https://aka.ms/teamsfx-actions/aadapp-update) actions and set the corresponding environment variables depending on your requirement. 

<b>[Learn more about Teams Toolkit actions](https://aka.ms/teamsfx-actions)</b>



# How to integrate Teams Toolkit with your Teams app project

Teams Toolkit can integrate with your Teams app project. As long as your project contains a Teams manifest file, you could integrate Teams Toolkit for a better development experience.

## Prerequisites

Here are the prerequisites for integrating Teams Toolkit with your project:
* Install Teams Toolkit VSCode extension pre-release version
* Install Teams Toolkit CLI version alpha- (#TODO: set the version here)

## Teams Toolkit Integration

Teams Toolkit provides functionalities that integrates well with your Teams app project, however you need to perform some customizations for Teams Toolkit to better fit your project. These customizations are done with Teams Toolkit's yml files.


## Use Teams Toolkit for your debugging process

* Run `teamsfx init debug`
* Teams Toolkit CLI will prompt you to select your project type
  * VSCode (JS/TS) or Visual Studio (.NET)
  * Tab or bot capability
  * Using SPFx or not (only when you chose tab capability)
* You should see some files are generated for you depending on your selections
* Install the `@microsoft/teamsfx-run-utils` npm package. (Add it as a dependency in package.json). Teams Toolkit installs the package when running the debug process as defined in `app.local.yml`.

### Generated Files

teamsfx/
  - app.local.yml
  - env.local
  - settings.json
  - script/run.js

.vscode
  - launch.json
  - settings.json
  - tasks.json

Note:
* If your project already has a `.vscode` folder, Teams Toolkit will generate a `.vscode-teamsfx` instead. You could modify contents of the existing `.vscode` folder to leverage Teams Toolkit, or delete it and rename `.vscode-teamsfx` to `.vscode`.

### Integration - Tab Capability

To integrate Teams Toolkit's debugging experience with your Teams project with tab capability, you would need to modify the app.local.yml, .vscode/tasks.json, your Teams app manifest.json, and the teamsfx/script/run.js files.

Modifications to teamsfx/app.local.yml:
* registerApp
  * teamsApp/create
    * Update the `name` parameter to your app's name
    * If your app is already registered with developer portal, you can remove the registerApp stage and update the `TEAMS_APP_ID` parameter in the teamsfx/.env.dev file.
  ![app-local-yml-f5-tab-register-app](./images/app-local-yml-f5-tab-register-app.jpg)
* configureApp
  * file/updateEnv
    * Update the `TAB_DOMAIN` and `TAB_ENDPOINT` parameters to your app's domain and endpoints
    ![app-local-yml-f5-tab-configure-app-file-update-env](./images/app-local-yml-f5-tab-configure-app-file-update-env.jpg)
  * teamsApp/validate
    * Update the `manifestTemplatePath` parameter, the path is relative to the project's root folder
    ![app-local-yml-f5-tab-configure-app-teamsapp-validate](./images/app-local-yml-f5-tab-configure-app-teamsapp-validate.jpg)
  * teamsApp/zipAppPackage
    * Update the `manifestTemplatePath` parameter, the path is relative to the project's root folder
    ![app-local-yml-f5-tab-configure-app-teamsapp-zip](./images/app-local-yml-f5-tab-configure-app-teamsapp-zip.jpg)
* deploy
  * cli/runNpmCommand
    * Update the `args` parameter to install your app's npm dependency packages
    ![app-local-yml-f5-tab-deploy-npm-install](./images/app-local-yml-f5-tab-deploy-npm-install.jpg)

Modifications to the Teams app manifest.json file:
* id
  * Update the `id` to use the Teams Toolkit generated app id `${{TEAMS_APP_ID}}`. This is only necessary if you would like to use Teams Toolkit to register a Teams app.
  ![manifest-id](./images/manifest-id.jpg)
* staticTabs
  * Update the `contentUrl` and `websiteUrl`. This is only necessary if you want to use Teams Toolkit to manage these urls.
  ![manifest-static-tab](./images/manifest-static-tab.jpg)

Modifications to .vscode/tasks.json
* Validate prerequisites
  * Update `portOccupancy` to check for ports used by your app
  ![tasks-port-occupancy](./images/tasks-port-occupancy.jpg)
* Start frontend
  * Update `problemMatcher/background/endsPattern`. [Learn more about VSCode problem matcher](https://code.visualstudio.com/docs/editor/tasks#_defining-a-problem-matcher)
  ![tasks-ends-pattern](./images/tasks-ends-pattern.jpg)

Modifications to teamsfx/script/run.js:
* Update `PORT` to the port used by your app
  ![runjs-debug-tab-port](./images/runjs-debug-tab-port.jpg)
* Update the npm service launch command
  ![runjs-debug-tab-npm-start](./images/runjs-debug-tab-npm-start.jpg)

You may also want to integrate with Teams Toolkit generated cert for your app. These environment variables are generated during debug and can be referenced by your project.
![debug-tab-cert](./images/debug-tab-cert.jpg)


### Integration - Bot or Message Extension Capability

To integrate Teams Toolkit's debugging experience with your Teams project with bot capability, you would need to modify the app.local.yml, .vscode/tasks.json, your Teams app manifest.json, and the teamsfx/script/run.js files.

Modifications to app.local.yml:
* registerApp
  * teamsApp/create
    * Update the `name` parameter to your app's name
    * If your app is already registered with developer portal, you can remove the registerApp stage and update the `TEAMS_APP_ID` parameter in the teamsfx/.env.dev file.
    ![app-local-yml-f5-tab-register-app](./images/app-local-yml-f5-tab-register-app.jpg)
* provision
  * botAadApp/create
    * If you already have an Azure Active Directory app created, you can remove this action and set the `BOT_ID` and `SECRET_BOT_PASSWORD` environment variables with teamsfx/.env.local
    ![app-local-yml-bot-provision-bot-aad-create](./images/app-local-yml-bot-provision-bot-aad-create.jpg)
* configureApp
  * teamsApp/validate
    * Update the `manifestTemplatePath` parameter, the path is relative to the project's root folder
    ![app-local-yml-f5-tab-configure-app-teamsapp-validate](./images/app-local-yml-f5-tab-configure-app-teamsapp-validate.jpg)
  * teamsApp/zipAppPackage
    * Update the `manifestTemplatePath` parameter, the path is relative to the project's root folder
    ![app-local-yml-f5-tab-configure-app-teamsapp-zip](./images/app-local-yml-f5-tab-configure-app-teamsapp-zip.jpg)
* deploy
  * cli/runNpmCommand
    * Update the `args` parameter to install your app's npm dependency packages
    ![app-local-yml-f5-tab-deploy-npm-install](./images/app-local-yml-f5-tab-deploy-npm-install.jpg)

Modifications to the Teams app manifest.json file:
* id
  * Update the `id` to use the Teams Toolkit generated app id `${{TEAMS_APP_ID}}`. This is only necessary if you would like to use Teams Toolkit to register a Teams app.
  ![manifest-id](./images/manifest-id.jpg)
* bots (<b>only if you are using bot capability</b>)
  * Update the `botId` to use the environment variable `${{BOT_ID}}` you sat earlier
  ![manifest-bot](./images/manifest-bot.jpg)
* composeExtensions (<b>only if you are using message extension capability</b>)
  * Update the `botId` to use the environment variable `${{BOT_ID}}` you sat earlier
  ![manifest-msgext-botid](./images/manifest-msgext-botid.jpg)
* validDomains
  * Update `validDomains` to include the environment variable `${{BOT_DOMAIN}}`
  ![manifest-valid-domains](./images/manifest-valid-domains.jpg)

Modifications to .vscode/tasks.json:
* Validate prerequisites
  * Update `portOccupancy` to check for ports used by your app
  ![tasks-bot-port](./images/tasks-bot-port.jpg)
* Start bot
  * Update `problemMatcher/background/endsPattern`. [Learn more about VSCode problem matcher](https://code.visualstudio.com/docs/editor/tasks#_defining-a-problem-matcher)
  ![tasks-bot-ends-pattern](./images/tasks-bot-ends-pattern.jpg)

Modifications to teamsfx/script/run.js:
* Update the npm service launch command
![runjs-debug-bot-npm-start](./images/runjs-debug-bot-npm-start.jpg)
* You may have to do some environment variable mapping here, since your app may use different environment variable names than Teams Toolkit. For example, you may use the term `MicrosoftAppId` to describe `BOT_ID`.
![runjs-env-mapping](./images/runjs-env-mapping.jpg)




## Use Teams Toolkit to help manage your application's lifecycle

* Run `teamsfx init infra`
* You should see some files generated for you depending on your selections

### Generated Files

teamsfx/
  - app.yml
  - .env.dev
  - settings.json

infra/
  - botRegistration/azurebot.bicep (bot only)
  - botRegistration/readme.md (bot only)
  - azure.bicep
  - azure.parameters.json

Note: if you chose spfx for tab, Teams Toolkit won't generate the infra folder

### Integration - Tab Capability

To integrate Teams Toolkit's infrastructure managing experience with your Teams project with tab capability, you would need to modify the app.yml and your Teams app manifest.json files.

Modifications to teamsfx/app.yml:
* registerApp
  * aadApp/create
    * Remove this action if your app doesn't require Azure Active Directory
    * Set the AAD_APP_CLIENT_ID environment variable to your Azure Active Directory app ID. You can set this with the teamsfx/.env.dev file. 
    ![app-yml-register-app-aad](./images/app-yml-register-app-aad.jpg)
  * teamsApp/create
    * Set the `APP_NAME` parameter to your app's name in the teamsfx/.env.dev file
    * If your app is already registered with developer portal, you can remove this action and update the `TEAMS_APP_ID` parameter in the teamsfx/.env.dev file.
    ![app-yml-register-app-teams-app](./images/app-yml-register-app-teams-app.jpg)
* provision
  * Depending on the cloud resources used by your app, you can modify or delete the provision stage. For example, if you already have cloud resources provisioned, you could skip this stage.
* configureApp
  * aadApp/update
    * Remove this action if your app doesn't require Azure Active Directory
    * Update the `manifestTemplatePath` to your Azure Active Directory manifest.json file. This path is relative to the project's root folder.
    ![app-yml-configure-app-aad](./images/app-yml-configure-app-aad.jpg)
  * teamsApp/validate
    * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
    ![app-yml-configure-app-teams-app-validate](./images/app-yml-configure-app-teams-app-validate.jpg)
  * teamsApp/zipAppPackage
    * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
    ![app-yml-configure-app-teams-app-zip](./images/app-yml-configure-app-teams-app-zip.jpg)
* deploy
  * cli/runNpmCommand
    * Modify these actions to build your app's deploy package
    ![app-yml-deploy-npm](./images/app-yml-deploy-npm.jpg)
  * azureStorage/deploy
    * Update or replace this action to deploy your app to the correct cloud resources
    ![app-yml-deploy-storage](./images/app-yml-deploy-storage.jpg)
* publish
  * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
  ![app-yml-publish-teams-app-validate](./images/app-yml-publish-teams-app-validate.jpg)
  * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
  ![app-yml-configure-app-teams-app-zip](./images/app-yml-configure-app-teams-app-zip.jpg)


### Integration - Bot Capability or Message Extension Capability

To integrate Teams Toolkit's infrastructure managing experience with your Teams project with bot capability, you would need to modify the app.yml and your Teams app manifest.json files.

Modifications to teamsfx/app.yml:
* registerApp
  * teamsApp/create
    * Set the `APP_NAME` parameter to your app's name in the teamsfx/.env.dev file
    * If your app is already registered with developer portal, you can remove this action and update the `TEAMS_APP_ID` parameter in the teamsfx/.env.dev file.
    ![app-yml-register-app-teams-app](./images/app-yml-register-app-teams-app.jpg)
* provision
  * botAadApp/create
    * If you already have an Azure Active Directory app for bot registration, you can remove this action and set the `BOT_ID` and `SECRET_BOT_PASSWORD` parameters in the teamsfx/.env.dev file.
    ![app-yml-bot-aad-app-create](./images/app-yml-bot-aad-app-create.jpg)
* configureApp
  * teamsApp/validate
    * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
    ![app-yml-configure-app-teams-app-validate](./images/app-yml-configure-app-teams-app-validate.jpg)
  * teamsApp/zipAppPackage
    * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
    ![app-yml-configure-app-teams-app-zip](./images/app-yml-configure-app-teams-app-zip.jpg)
* deploy
  * cli/runNpmCommand
    * Update this action to install dependencies or build your app's deploy package
    ![app-yml-bot-run-npm](./images/app-yml-bot-run-npm.jpg)
  * azureAppService/deploy
    * Update or replace this action to deploy your app to the correct cloud resources
    ![app-yml-bot-azure-app-service-deploy](./images/app-yml-bot-azure-app-service-deploy.jpg)
* publish
  * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
  ![app-yml-publish-teams-app-validate](./images/app-yml-publish-teams-app-validate.jpg)
  * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
  ![app-yml-configure-app-teams-app-zip](./images/app-yml-configure-app-teams-app-zip.jpg)

Modifications to the Teams app manifest.json file:
* id
  * Update the `id` to use the Teams Toolkit generated app id `${{TEAMS_APP_ID}}`. This is only necessary if you would like to use Teams Toolkit to register a Teams app.
  ![manifest-id](./images/manifest-id.jpg)
* bots (<b>only if you are using bot capability</b>)
  * Update the `botId` to use the environment variable `${{BOT_ID}}` you sat earlier
  ![manifest-bot](./images/manifest-bot.jpg)
* composeExtensions (<b>only if you are using message extension capability</b>)
  * Update the `botId` to use the environment variable `${{BOT_ID}}` you sat earlier
  ![manifest-msgext-botid](./images/manifest-msgext-botid.jpg)
* validDomains
  * Update `validDomains` to include the environment variable `${{BOT_DOMAIN}}`
  ![manifest-valid-domains](./images/manifest-valid-domains.jpg)



## FAQ

### Bot debugging infrastructure

When integrating the debugging experience with `teamsfx init debug`, you may need to provision cloud resources for Azure bot. The debugging process will fail due to the lack of Azure bot bicep files. You can run `teamsfx init infra` to generated to required files.

