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

![yml-action-teams-app-create](https://user-images.githubusercontent.com/103554011/209910841-e0d9a532-f891-4166-8b18-c12965adbece.jpg)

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
  ![app-local-yml-f5-tab-register-app](https://user-images.githubusercontent.com/103554011/209910919-d1557777-e584-4c3c-ab20-d38e6ee3f075.jpg)

* configureApp
  * file/updateEnv
    * Update the `TAB_DOMAIN` and `TAB_ENDPOINT` parameters to your app's domain and endpoints
    ![app-local-yml-f5-tab-configure-app-file-update-env](https://user-images.githubusercontent.com/103554011/209910974-7123b082-8dff-486f-8cd1-8c4a0c39e1a5.jpg)
  * teamsApp/validate
    * Update the `manifestTemplatePath` parameter, the path is relative to the project's root folder
    ![app-local-yml-f5-tab-configure-app-teamsapp-validate](https://user-images.githubusercontent.com/103554011/209911025-918e0220-c9bb-4342-a3f7-c455c57eff0e.jpg)
  * teamsApp/zipAppPackage
    * Update the `manifestTemplatePath` parameter, the path is relative to the project's root folder
    ![app-local-yml-f5-tab-configure-app-teamsapp-zip](https://user-images.githubusercontent.com/103554011/209911069-e6fa6a26-c68e-4512-ab85-ccc5aec8f77f.jpg)
* deploy
  * cli/runNpmCommand
    * Update the `args` parameter to install your app's npm dependency packages
    ![app-local-yml-f5-tab-deploy-npm-install](https://user-images.githubusercontent.com/103554011/209911152-05d4270b-befc-458a-9019-0edcc47c7076.jpg)


Modifications to the Teams app manifest.json file:
* id
  * Update the `id` to use the Teams Toolkit generated app id `${{TEAMS_APP_ID}}`. This is only necessary if you would like to use Teams Toolkit to register a Teams app.
  ![manifest-id](https://user-images.githubusercontent.com/103554011/209911188-0fa68607-7a87-4c85-8236-92b6a476902d.jpg)
* staticTabs
  * Update the `contentUrl` and `websiteUrl`. This is only necessary if you want to use Teams Toolkit to manage these urls.
  ![manifest-static-tab](https://user-images.githubusercontent.com/103554011/209911223-20e0c2cb-83bd-4ddb-a373-9e8f64bfff79.jpg)


Modifications to .vscode/tasks.json
* Validate prerequisites
  * Update `portOccupancy` to check for ports used by your app
  ![tasks-port-occupancy](https://user-images.githubusercontent.com/103554011/209911286-b080b7f7-ce44-4699-9c89-55037763ae38.jpg)
* Start frontend
  * Update `problemMatcher/background/endsPattern`. [Learn more about VSCode problem matcher](https://code.visualstudio.com/docs/editor/tasks#_defining-a-problem-matcher)
  ![tasks-ends-pattern](https://user-images.githubusercontent.com/103554011/209911328-45216a9f-037d-4633-adc5-65825bc6bd41.jpg)


Modifications to teamsfx/script/run.js:
* Update `PORT` to the port used by your app
  ![runjs-debug-tab-port](https://user-images.githubusercontent.com/103554011/209911372-ca4c2dd3-dab4-4c9c-a270-3a4ae3844a35.jpg)
* Update the npm service launch command
  ![runjs-debug-tab-npm-start](https://user-images.githubusercontent.com/103554011/209911407-3b869915-67fd-4995-bb9b-959e9b15b8cb.jpg)

You may also want to integrate with Teams Toolkit generated cert for your app. These environment variables are generated during debug and can be referenced by your project.
![debug-tab-cert](https://user-images.githubusercontent.com/103554011/209911505-c1977469-5cba-4375-bda3-f0ab36603606.jpg)


### Integration - Bot or Message Extension Capability

To integrate Teams Toolkit's debugging experience with your Teams project with bot capability, you would need to modify the app.local.yml, .vscode/tasks.json, your Teams app manifest.json, and the teamsfx/script/run.js files.

Modifications to app.local.yml:
* registerApp
  * teamsApp/create
    * Update the `name` parameter to your app's name
    * If your app is already registered with developer portal, you can remove the registerApp stage and update the `TEAMS_APP_ID` parameter in the teamsfx/.env.dev file.
    ![app-local-yml-f5-tab-register-app](https://user-images.githubusercontent.com/103554011/209911626-f09e0a20-2d93-4ad1-a344-cc6ee5e2dd41.jpg)
* provision
  * botAadApp/create
    * If you already have an Azure Active Directory app created, you can remove this action and set the `BOT_ID` and `SECRET_BOT_PASSWORD` environment variables with teamsfx/.env.local
    ![app-local-yml-bot-provision-bot-aad-create](https://user-images.githubusercontent.com/103554011/209911816-5a341343-0936-49fd-bb6e-77909172210c.jpg)
* configureApp
  * teamsApp/validate
    * Update the `manifestTemplatePath` parameter, the path is relative to the project's root folder
    ![app-local-yml-f5-tab-configure-app-teamsapp-validate](https://user-images.githubusercontent.com/103554011/209911897-f627a7c0-ab49-4ddf-9281-aefa27ee2a5f.jpg)
  * teamsApp/zipAppPackage
    * Update the `manifestTemplatePath` parameter, the path is relative to the project's root folder
    ![app-local-yml-f5-tab-configure-app-teamsapp-zip](https://user-images.githubusercontent.com/103554011/209911923-5e83c2ac-3e28-40d0-b646-4fe6ee266794.jpg)
* deploy
  * cli/runNpmCommand
    * Update the `args` parameter to install your app's npm dependency packages
    ![app-local-yml-f5-tab-deploy-npm-install](https://user-images.githubusercontent.com/103554011/209911958-afe22cfe-eced-48e4-b5ad-c038afc9a8fb.jpg)

Modifications to the Teams app manifest.json file:
* id
  * Update the `id` to use the Teams Toolkit generated app id `${{TEAMS_APP_ID}}`. This is only necessary if you would like to use Teams Toolkit to register a Teams app.
  ![manifest-id](https://user-images.githubusercontent.com/103554011/209912002-d6102f59-f702-4f49-8032-136345c084d4.jpg)
* bots (<b>only if you are using bot capability</b>)
  * Update the `botId` to use the environment variable `${{BOT_ID}}` you sat earlier
  ![manifest-bot](https://user-images.githubusercontent.com/103554011/209912028-cb3a08b5-2339-4cfb-aa58-5c2572eaf07c.jpg)
* composeExtensions (<b>only if you are using message extension capability</b>)
  * Update the `botId` to use the environment variable `${{BOT_ID}}` you sat earlier
  ![manifest-msgext-botid](https://user-images.githubusercontent.com/103554011/209912058-179c9f28-ce74-4a34-b887-87a1e6f5d4ad.jpg)
* validDomains
  * Update `validDomains` to include the environment variable `${{BOT_DOMAIN}}`
  ![manifest-valid-domains](https://user-images.githubusercontent.com/103554011/209912081-d2481411-7bcf-45de-af42-e5383f12be27.jpg)

Modifications to .vscode/tasks.json:
* Validate prerequisites
  * Update `portOccupancy` to check for ports used by your app
  ![tasks-bot-port](https://user-images.githubusercontent.com/103554011/209912519-0e8b31a3-c544-47b2-94b0-c6493b213c3b.jpg)
* Start bot
  * Update `problemMatcher/background/endsPattern`. [Learn more about VSCode problem matcher](https://code.visualstudio.com/docs/editor/tasks#_defining-a-problem-matcher)
  ![tasks-bot-ends-pattern](https://user-images.githubusercontent.com/103554011/209912537-62202c84-c87c-4803-a90e-e0a6cf1671ae.jpg)

Modifications to teamsfx/script/run.js:
* Update the npm service launch command
![runjs-debug-bot-npm-start](https://user-images.githubusercontent.com/103554011/209912568-6b1a58aa-f851-48f9-8464-c8346b2fece8.jpg)
* You may have to do some environment variable mapping here, since your app may use different environment variable names than Teams Toolkit. For example, you may use the term `MicrosoftAppId` to describe `BOT_ID`.
![runjs-env-mapping](https://user-images.githubusercontent.com/103554011/209912585-be544c8a-c065-49ec-bc87-65576f05732b.jpg)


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
    ![app-yml-register-app-aad](https://user-images.githubusercontent.com/103554011/209912627-ca628f0b-248c-4b65-9570-a1de330fe21b.jpg)
  * teamsApp/create
    * Set the `APP_NAME` parameter to your app's name in the teamsfx/.env.dev file
    * If your app is already registered with developer portal, you can remove this action and update the `TEAMS_APP_ID` parameter in the teamsfx/.env.dev file.
    ![app-yml-register-app-teams-app](https://user-images.githubusercontent.com/103554011/209912700-442d7557-90df-42d0-be26-a4911a27d98f.jpg)
* provision
  * Depending on the cloud resources used by your app, you can modify or delete the provision stage. For example, if you already have cloud resources provisioned, you could skip this stage.
* configureApp
  * aadApp/update
    * Remove this action if your app doesn't require Azure Active Directory
    * Update the `manifestTemplatePath` to your Azure Active Directory manifest.json file. This path is relative to the project's root folder.
    ![app-yml-configure-app-aad](https://user-images.githubusercontent.com/103554011/209912847-322a39b5-c6e2-442c-a9e9-db1ec32ca714.jpg)
  * teamsApp/validate
    * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
    ![app-yml-configure-app-teams-app-validate](https://user-images.githubusercontent.com/103554011/209912880-9cb74e1c-a2ee-438d-b42f-2927ae9a200f.jpg)
  * teamsApp/zipAppPackage
    * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
    ![app-yml-configure-app-teams-app-zip](https://user-images.githubusercontent.com/103554011/209912905-cf845b99-49f5-4321-ba77-042f343b816b.jpg)
* deploy
  * cli/runNpmCommand
    * Modify these actions to build your app's deploy package
    ![app-yml-deploy-npm](https://user-images.githubusercontent.com/103554011/209912946-5a6a2acf-1b89-4de3-b275-54c8ca01b497.jpg)
  * azureStorage/deploy
    * Update or replace this action to deploy your app to the correct cloud resources
    ![app-yml-deploy-storage](https://user-images.githubusercontent.com/103554011/209912966-0a860191-a659-4797-959c-cb83ea2aaf17.jpg)
* publish
  * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
  ![app-yml-publish-teams-app-validate](https://user-images.githubusercontent.com/103554011/209912996-8e171916-81ef-4659-a091-f834fcd76b16.jpg)
  * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
  ![app-yml-configure-app-teams-app-zip](https://user-images.githubusercontent.com/103554011/209913024-ed376d27-7bc5-4db8-b620-39c9699d57da.jpg)


### Integration - Bot Capability or Message Extension Capability

To integrate Teams Toolkit's infrastructure managing experience with your Teams project with bot capability, you would need to modify the app.yml and your Teams app manifest.json files.

Modifications to teamsfx/app.yml:
* registerApp
  * teamsApp/create
    * Set the `APP_NAME` parameter to your app's name in the teamsfx/.env.dev file
    * If your app is already registered with developer portal, you can remove this action and update the `TEAMS_APP_ID` parameter in the teamsfx/.env.dev file.
    ![app-yml-register-app-teams-app](https://user-images.githubusercontent.com/103554011/209913061-0694592b-2a5e-4a05-8e1e-dc2ad93a4a81.jpg)
* provision
  * botAadApp/create
    * If you already have an Azure Active Directory app for bot registration, you can remove this action and set the `BOT_ID` and `SECRET_BOT_PASSWORD` parameters in the teamsfx/.env.dev file.
    ![app-yml-bot-aad-app-create](https://user-images.githubusercontent.com/103554011/209913101-6bda5195-4515-4d91-9ca9-ca61a3e5c838.jpg)
* configureApp
  * teamsApp/validate
    * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
    ![app-yml-configure-app-teams-app-validate](https://user-images.githubusercontent.com/103554011/209913163-29cc70bc-e2ea-4451-a2c8-d39a0c33d8f7.jpg)
  * teamsApp/zipAppPackage
    * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
    ![app-yml-configure-app-teams-app-zip](https://user-images.githubusercontent.com/103554011/209913193-d0760d81-d3a9-4230-ac54-d23967de0238.jpg)
* deploy
  * cli/runNpmCommand
    * Update this action to install dependencies or build your app's deploy package
    ![app-yml-bot-run-npm](https://user-images.githubusercontent.com/103554011/209913256-7e80821e-f9cf-4db0-8f51-299835eecb86.jpg)
  * azureAppService/deploy
    * Update or replace this action to deploy your app to the correct cloud resources
    ![app-yml-bot-azure-app-service-deploy](https://user-images.githubusercontent.com/103554011/209913285-ce2a2f75-c4d0-4905-84d7-577d502c6957.jpg)
* publish
  * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
  ![app-yml-publish-teams-app-validate](https://user-images.githubusercontent.com/103554011/209913319-7a0a3abe-93c5-45d3-bff3-319000664af8.jpg)
  * Update the `manifestTemplatePath` to your Teams app's manifest.json file. This path is relative to the project's root folder.
  ![app-yml-configure-app-teams-app-zip](https://user-images.githubusercontent.com/103554011/209913373-398c52c8-6076-4bc1-a477-59d64b45de71.jpg)


Modifications to the Teams app manifest.json file:
* id
  * Update the `id` to use the Teams Toolkit generated app id `${{TEAMS_APP_ID}}`. This is only necessary if you would like to use Teams Toolkit to register a Teams app.
  ![manifest-id](https://user-images.githubusercontent.com/103554011/209913413-0a9d6e10-0fbd-4626-bfa8-ecbee5672977.jpg)
* bots (<b>only if you are using bot capability</b>)
  * Update the `botId` to use the environment variable `${{BOT_ID}}` you sat earlier
  ![manifest-bot](https://user-images.githubusercontent.com/103554011/209913433-0e3af684-95ab-490f-a8e6-2516519ade08.jpg)
* composeExtensions (<b>only if you are using message extension capability</b>)
  * Update the `botId` to use the environment variable `${{BOT_ID}}` you sat earlier
  ![manifest-msgext-botid](https://user-images.githubusercontent.com/103554011/209913467-7e4bb2d8-eb76-4639-8406-138b2e81e63d.jpg)
* validDomains
  * Update `validDomains` to include the environment variable `${{BOT_DOMAIN}}`
  ![manifest-valid-domains](https://user-images.githubusercontent.com/103554011/209913503-d04541b5-a49a-4ad8-a14f-c4febbe66c46.jpg)



## FAQ

### Bot debugging infrastructure

When integrating the debugging experience with `teamsfx init debug`, you may need to provision cloud resources for Azure bot. The debugging process will fail due to the lack of Azure bot bicep files. You can run `teamsfx init infra` to generated to required files.

