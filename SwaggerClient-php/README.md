# OpenAPIClient-php

REST API for automating Wodby 2. Manage organizations, projects, apps, environments, clusters,
databases and integrations, authenticated with an API key.



## Installation & Usage

### Requirements

PHP 7.4 and later.
Should also work with PHP 8.0.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/GIT_USER_ID/GIT_REPO_ID.git"
    }
  ],
  "require": {
    "GIT_USER_ID/GIT_REPO_ID": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/OpenAPIClient-php/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AgentChatsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int
$agent_chat_approval_request = new \Wodby\Api\Model\AgentChatApprovalRequest(); // \Wodby\Api\Model\AgentChatApprovalRequest
$org_id = 56; // int | Optional for API-key requests; defaults to the API key's organization. If provided, it must match the key's organization.

try {
    $result = $apiInstance->answerAgentChatApproval($id, $agent_chat_approval_request, $org_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentChatsApi->answerAgentChatApproval: ', $e->getMessage(), PHP_EOL;
}

```

## API Endpoints

All URIs are relative to */v1*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AgentChatsApi* | [**answerAgentChatApproval**](docs/Api/AgentChatsApi.md#answeragentchatapproval) | **POST** /agent-chats/{id}/approvals | Approve or decline agent change
*AgentChatsApi* | [**answerAgentChatQuestion**](docs/Api/AgentChatsApi.md#answeragentchatquestion) | **POST** /agent-chats/{id}/answers | Answer agent question
*AgentChatsApi* | [**deleteAgentChat**](docs/Api/AgentChatsApi.md#deleteagentchat) | **DELETE** /agent-chats/{id} | Delete agent chat
*AgentChatsApi* | [**getAgentChat**](docs/Api/AgentChatsApi.md#getagentchat) | **GET** /agent-chats/{id} | Get agent chat
*AgentChatsApi* | [**listAgentChats**](docs/Api/AgentChatsApi.md#listagentchats) | **GET** /agent-chats | List agent chats
*AgentChatsApi* | [**sendAgentChatMessage**](docs/Api/AgentChatsApi.md#sendagentchatmessage) | **POST** /agent-chats/{id}/messages | Send agent chat message
*AgentChatsApi* | [**startAgentChat**](docs/Api/AgentChatsApi.md#startagentchat) | **POST** /agent-chats | Start agent chat
*AgentChatsApi* | [**stopAgentChat**](docs/Api/AgentChatsApi.md#stopagentchat) | **POST** /agent-chats/{id}/stop | Stop agent chat
*AgentChatsApi* | [**updateAgentChatApprovalMode**](docs/Api/AgentChatsApi.md#updateagentchatapprovalmode) | **PUT** /agent-chats/{id}/approval-mode | Set agent chat approval mode
*AppAuthsApi* | [**createAppAuth**](docs/Api/AppAuthsApi.md#createappauth) | **POST** /app-auths | Create app auth
*AppAuthsApi* | [**deleteAppAuth**](docs/Api/AppAuthsApi.md#deleteappauth) | **DELETE** /app-auths/{id} | Delete app auth
*AppAuthsApi* | [**getAppAuth**](docs/Api/AppAuthsApi.md#getappauth) | **GET** /app-auths/{id} | Get HTTP basic authentication
*AppAuthsApi* | [**listAppAuths**](docs/Api/AppAuthsApi.md#listappauths) | **GET** /app-auths | List app auths
*AppAuthsApi* | [**updateAppAuth**](docs/Api/AppAuthsApi.md#updateappauth) | **PUT** /app-auths/{id} | Update app auth
*AppBuildsApi* | [**createAppBuild**](docs/Api/AppBuildsApi.md#createappbuild) | **POST** /app-builds | Create build
*AppBuildsApi* | [**createAppBuildFromCi**](docs/Api/AppBuildsApi.md#createappbuildfromci) | **POST** /app-builds/from-ci | Create build from CI
*AppBuildsApi* | [**deployAppBuild**](docs/Api/AppBuildsApi.md#deployappbuild) | **POST** /app-builds/{id}/deploy | Deploy build
*AppBuildsApi* | [**getAppBuild**](docs/Api/AppBuildsApi.md#getappbuild) | **GET** /app-builds/{id} | Get build
*AppBuildsApi* | [**getAppBuildConfig**](docs/Api/AppBuildsApi.md#getappbuildconfig) | **GET** /app-builds/{id}/config | Get build config
*AppBuildsApi* | [**getAppBuildDockerRegistryCredentials**](docs/Api/AppBuildsApi.md#getappbuilddockerregistrycredentials) | **GET** /app-builds/{id}/docker-registry-credentials | Get Docker registry credentials for build
*AppBuildsApi* | [**listAppBuilds**](docs/Api/AppBuildsApi.md#listappbuilds) | **GET** /app-builds | List app builds
*AppBuildsApi* | [**voidAppBuildImages**](docs/Api/AppBuildsApi.md#voidappbuildimages) | **POST** /app-builds/{id}/actions/void-images | Void build images
*AppDeploymentsApi* | [**cancelAppDeployment**](docs/Api/AppDeploymentsApi.md#cancelappdeployment) | **POST** /app-deployments/{id}/actions/cancel | Cancel deployment
*AppDeploymentsApi* | [**createAppDeployment**](docs/Api/AppDeploymentsApi.md#createappdeployment) | **POST** /app-deployments | Create deployment
*AppDeploymentsApi* | [**createAppDeploymentFromCi**](docs/Api/AppDeploymentsApi.md#createappdeploymentfromci) | **POST** /app-deployments/from-ci | Create deployment from CI
*AppDeploymentsApi* | [**getAppDeployment**](docs/Api/AppDeploymentsApi.md#getappdeployment) | **GET** /app-deployments/{id} | Get deployment
*AppDeploymentsApi* | [**listAppDeployments**](docs/Api/AppDeploymentsApi.md#listappdeployments) | **GET** /app-deployments | List app deployments
*AppDeploymentsApi* | [**redeployAppDeployment**](docs/Api/AppDeploymentsApi.md#redeployappdeployment) | **POST** /app-deployments/{id}/redeploy | Redeploy deployment
*AppEnvironmentsApi* | [**cleanupAppEnvironmentMigration**](docs/Api/AppEnvironmentsApi.md#cleanupappenvironmentmigration) | **POST** /app-environment-migrations/{id}/actions/cleanup | Clean up app environment migration
*AppEnvironmentsApi* | [**createAppAccess**](docs/Api/AppEnvironmentsApi.md#createappaccess) | **POST** /app-environment-accesses/{id} | Create Private App Access
*AppEnvironmentsApi* | [**createAppAnnotation**](docs/Api/AppEnvironmentsApi.md#createappannotation) | **POST** /app-annotations | Create app annotation
*AppEnvironmentsApi* | [**createAppEnvironment**](docs/Api/AppEnvironmentsApi.md#createappenvironment) | **POST** /app-environments | Create app environment
*AppEnvironmentsApi* | [**deleteAppAccess**](docs/Api/AppEnvironmentsApi.md#deleteappaccess) | **DELETE** /app-accesses/{id} | Delete Private App Access
*AppEnvironmentsApi* | [**deleteAppAnnotation**](docs/Api/AppEnvironmentsApi.md#deleteappannotation) | **DELETE** /app-annotations/{id} | Delete app annotation
*AppEnvironmentsApi* | [**deleteAppEnvironment**](docs/Api/AppEnvironmentsApi.md#deleteappenvironment) | **DELETE** /app-environments/{id} | Delete app environment
*AppEnvironmentsApi* | [**getAppAccess**](docs/Api/AppEnvironmentsApi.md#getappaccess) | **GET** /app-accesses/{id} | Get Private App Access
*AppEnvironmentsApi* | [**getAppAnnotation**](docs/Api/AppEnvironmentsApi.md#getappannotation) | **GET** /app-annotations/{id} | Get app annotation
*AppEnvironmentsApi* | [**getAppEnvironment**](docs/Api/AppEnvironmentsApi.md#getappenvironment) | **GET** /app-environments/{id} | Get app environment
*AppEnvironmentsApi* | [**getAppEnvironmentAccess**](docs/Api/AppEnvironmentsApi.md#getappenvironmentaccess) | **GET** /app-environment-accesses/{id} | Get app environment Private App Access
*AppEnvironmentsApi* | [**getAppEnvironmentByName**](docs/Api/AppEnvironmentsApi.md#getappenvironmentbyname) | **GET** /app-environments/by-name/{appName}/{environmentName} | Get app environment by name
*AppEnvironmentsApi* | [**getAppEnvironmentCICDSettings**](docs/Api/AppEnvironmentsApi.md#getappenvironmentcicdsettings) | **GET** /app-environments/cicd-settings/{id} | Get app environment CI/CD settings
*AppEnvironmentsApi* | [**getAppEnvironmentMigration**](docs/Api/AppEnvironmentsApi.md#getappenvironmentmigration) | **GET** /app-environment-migrations/{id} | Get app environment migration
*AppEnvironmentsApi* | [**getAppEnvironmentSecretStore**](docs/Api/AppEnvironmentsApi.md#getappenvironmentsecretstore) | **GET** /app-environments/secret-store/{id} | Get app environment secret store
*AppEnvironmentsApi* | [**getAppEnvironmentStackUpgradeChangelog**](docs/Api/AppEnvironmentsApi.md#getappenvironmentstackupgradechangelog) | **GET** /app-environment-stack-upgrade-changelogs/{id} | Preview app environment stack upgrade
*AppEnvironmentsApi* | [**getWorkspaceConnection**](docs/Api/AppEnvironmentsApi.md#getworkspaceconnection) | **GET** /workspaces/{id}/connection | Get workspace SSH connection
*AppEnvironmentsApi* | [**getWorkspaceGitDiff**](docs/Api/AppEnvironmentsApi.md#getworkspacegitdiff) | **GET** /workspaces/{id}/git-diff | Get workspace file diff
*AppEnvironmentsApi* | [**getWorkspaceGitStatus**](docs/Api/AppEnvironmentsApi.md#getworkspacegitstatus) | **GET** /workspaces/{id}/git-status | Get workspace Git status
*AppEnvironmentsApi* | [**listAppAccessCleanups**](docs/Api/AppEnvironmentsApi.md#listappaccesscleanups) | **GET** /app-access-cleanups | List Private App Access cleanups
*AppEnvironmentsApi* | [**listAppAnnotations**](docs/Api/AppEnvironmentsApi.md#listappannotations) | **GET** /app-annotations | List app annotations
*AppEnvironmentsApi* | [**listAppEnvironmentEvents**](docs/Api/AppEnvironmentsApi.md#listappenvironmentevents) | **GET** /app-environments/events/{id} | List app environment events
*AppEnvironmentsApi* | [**listAppEnvironmentMigrations**](docs/Api/AppEnvironmentsApi.md#listappenvironmentmigrations) | **GET** /app-environment-migrations | List app environment migrations
*AppEnvironmentsApi* | [**listAppEnvironmentVulnerabilityScans**](docs/Api/AppEnvironmentsApi.md#listappenvironmentvulnerabilityscans) | **GET** /app-environment-vulnerability-scans/{id} | List app environment vulnerability scans
*AppEnvironmentsApi* | [**listAppEnvironments**](docs/Api/AppEnvironmentsApi.md#listappenvironments) | **GET** /app-environments | List app environments
*AppEnvironmentsApi* | [**migrateAppEnvironment**](docs/Api/AppEnvironmentsApi.md#migrateappenvironment) | **POST** /app-environments/{id}/actions/migrate | Migrate app environment to another cluster
*AppEnvironmentsApi* | [**pauseWorkspace**](docs/Api/AppEnvironmentsApi.md#pauseworkspace) | **POST** /workspaces/{id}/actions/pause | Pause workspace
*AppEnvironmentsApi* | [**preflightAppAccess**](docs/Api/AppEnvironmentsApi.md#preflightappaccess) | **POST** /app-accesses/actions/preflight | Preflight Private App Access
*AppEnvironmentsApi* | [**prepareWorkspace**](docs/Api/AppEnvironmentsApi.md#prepareworkspace) | **POST** /workspaces/{id}/actions/prepare | Prepare workspace
*AppEnvironmentsApi* | [**pullWorkspace**](docs/Api/AppEnvironmentsApi.md#pullworkspace) | **POST** /workspaces/{id}/actions/pull | Pull workspace
*AppEnvironmentsApi* | [**reconcileAppEnvironmentStack**](docs/Api/AppEnvironmentsApi.md#reconcileappenvironmentstack) | **POST** /app-environments/{id}/actions/reconcile-stack | Reconcile app environment stack
*AppEnvironmentsApi* | [**restartWorkspace**](docs/Api/AppEnvironmentsApi.md#restartworkspace) | **POST** /workspaces/{id}/actions/restart | Restart workspace
*AppEnvironmentsApi* | [**resumeWorkspace**](docs/Api/AppEnvironmentsApi.md#resumeworkspace) | **POST** /workspaces/{id}/actions/resume | Resume workspace
*AppEnvironmentsApi* | [**retryAppAccessCleanup**](docs/Api/AppEnvironmentsApi.md#retryappaccesscleanup) | **POST** /app-access-cleanups/{id}/actions/retry | Retry Private App Access cleanup
*AppEnvironmentsApi* | [**rollbackAppEnvironmentMigration**](docs/Api/AppEnvironmentsApi.md#rollbackappenvironmentmigration) | **POST** /app-environment-migrations/{id}/actions/rollback | Roll back app environment migration
*AppEnvironmentsApi* | [**updateAppAccess**](docs/Api/AppEnvironmentsApi.md#updateappaccess) | **PUT** /app-accesses/{id} | Update Private App Access
*AppEnvironmentsApi* | [**updateAppAnnotation**](docs/Api/AppEnvironmentsApi.md#updateappannotation) | **PUT** /app-annotations/{id} | Update app annotation
*AppEnvironmentsApi* | [**updateAppEnvironment**](docs/Api/AppEnvironmentsApi.md#updateappenvironment) | **PUT** /app-environments/{id} | Update app environment
*AppEnvironmentsApi* | [**updateAppEnvironmentCICDSettings**](docs/Api/AppEnvironmentsApi.md#updateappenvironmentcicdsettings) | **PUT** /app-environments/cicd-settings/{id} | Update app environment CI/CD settings
*AppEnvironmentsApi* | [**updateAppEnvironmentMaintenanceMode**](docs/Api/AppEnvironmentsApi.md#updateappenvironmentmaintenancemode) | **PUT** /app-environments/{id}/actions/maintenance-mode | Update app environment maintenance mode
*AppEnvironmentsApi* | [**updateAppEnvironmentSecretStore**](docs/Api/AppEnvironmentsApi.md#updateappenvironmentsecretstore) | **PUT** /app-environments/secret-store/{id} | Update app environment secret store
*AppEnvironmentsApi* | [**updateAppEnvironmentSettings**](docs/Api/AppEnvironmentsApi.md#updateappenvironmentsettings) | **PUT** /app-environments/settings/{id} | Update app environment settings
*AppEnvironmentsApi* | [**upgradeAppEnvironmentStack**](docs/Api/AppEnvironmentsApi.md#upgradeappenvironmentstack) | **POST** /app-environments/{id}/actions/upgrade-stack | Upgrade app environment stack
*AppEnvironmentsApi* | [**workspaceEligibility**](docs/Api/AppEnvironmentsApi.md#workspaceeligibility) | **POST** /workspace-eligibility | Check workspace service eligibility
*AppPortsApi* | [**deleteAppPortSetting**](docs/Api/AppPortsApi.md#deleteappportsetting) | **DELETE** /app-ports/{id}/settings/{name} | Delete app port setting
*AppPortsApi* | [**getAppEndpoint**](docs/Api/AppPortsApi.md#getappendpoint) | **GET** /app-endpoints/{id} | Get app endpoint
*AppPortsApi* | [**getAppPort**](docs/Api/AppPortsApi.md#getappport) | **GET** /app-ports/{id} | Get app port
*AppPortsApi* | [**listAppEndpoints**](docs/Api/AppPortsApi.md#listappendpoints) | **GET** /app-endpoints | List app endpoints
*AppPortsApi* | [**listAppPortSettings**](docs/Api/AppPortsApi.md#listappportsettings) | **GET** /app-ports/{id}/settings | List app port settings
*AppPortsApi* | [**listAppPorts**](docs/Api/AppPortsApi.md#listappports) | **GET** /app-ports | List app ports
*AppPortsApi* | [**publishAppPort**](docs/Api/AppPortsApi.md#publishappport) | **POST** /app-ports/{id}/actions/publish | Publish app port
*AppPortsApi* | [**replaceAppPortSettings**](docs/Api/AppPortsApi.md#replaceappportsettings) | **PUT** /app-ports/{id}/settings | Replace app port settings
*AppPortsApi* | [**setAppPortSetting**](docs/Api/AppPortsApi.md#setappportsetting) | **PUT** /app-ports/{id}/settings/{name} | Set app port setting
*AppPortsApi* | [**unpublishAppPort**](docs/Api/AppPortsApi.md#unpublishappport) | **POST** /app-ports/{id}/actions/unpublish | Unpublish app port
*AppPortsApi* | [**updateAppPort**](docs/Api/AppPortsApi.md#updateappport) | **PUT** /app-ports/{id} | Update app port
*AppRoutesApi* | [**bulkOperateAppRoutes**](docs/Api/AppRoutesApi.md#bulkoperateapproutes) | **POST** /app-routes/actions/bulk | Enable, disable or delete app routes
*AppRoutesApi* | [**createAppRoute**](docs/Api/AppRoutesApi.md#createapproute) | **POST** /app-routes | Create app route
*AppRoutesApi* | [**deleteAppRoute**](docs/Api/AppRoutesApi.md#deleteapproute) | **DELETE** /app-routes/{id} | Delete app route
*AppRoutesApi* | [**deleteAppRouteSetting**](docs/Api/AppRoutesApi.md#deleteapproutesetting) | **DELETE** /app-routes/{id}/settings/{name} | Delete app route setting
*AppRoutesApi* | [**getAppRoute**](docs/Api/AppRoutesApi.md#getapproute) | **GET** /app-routes/{id} | Get app route
*AppRoutesApi* | [**getUptimeCheck**](docs/Api/AppRoutesApi.md#getuptimecheck) | **GET** /uptime-checks/{id} | Get an uptime check
*AppRoutesApi* | [**listAppEnvironmentRouteSettings**](docs/Api/AppRoutesApi.md#listappenvironmentroutesettings) | **GET** /app-environments/route-settings/{id} | List app environment default route settings
*AppRoutesApi* | [**listAppRouteSettings**](docs/Api/AppRoutesApi.md#listapproutesettings) | **GET** /app-routes/{id}/settings | List app route settings
*AppRoutesApi* | [**listAppRoutes**](docs/Api/AppRoutesApi.md#listapproutes) | **GET** /app-routes | List app routes
*AppRoutesApi* | [**listEffectiveAppRouteSettings**](docs/Api/AppRoutesApi.md#listeffectiveapproutesettings) | **GET** /app-routes/{id}/effective-settings | List effective app route settings
*AppRoutesApi* | [**listUptimeChecks**](docs/Api/AppRoutesApi.md#listuptimechecks) | **GET** /uptime-checks | List uptime checks
*AppRoutesApi* | [**replaceAppEnvironmentRouteSettings**](docs/Api/AppRoutesApi.md#replaceappenvironmentroutesettings) | **PUT** /app-environments/route-settings/{id} | Replace app environment default route settings
*AppRoutesApi* | [**replaceAppRouteSettings**](docs/Api/AppRoutesApi.md#replaceapproutesettings) | **PUT** /app-routes/{id}/settings | Replace app route settings
*AppRoutesApi* | [**retryAppRouteCertificate**](docs/Api/AppRoutesApi.md#retryapproutecertificate) | **POST** /app-routes/{id}/actions/retry-certificate | Retry app route certificate
*AppRoutesApi* | [**setAppRouteSetting**](docs/Api/AppRoutesApi.md#setapproutesetting) | **PUT** /app-routes/{id}/settings/{name} | Set app route setting
*AppRoutesApi* | [**updateAppRoute**](docs/Api/AppRoutesApi.md#updateapproute) | **PUT** /app-routes/{id} | Update app route
*AppRoutesApi* | [**updateAppRouteUptimeCheck**](docs/Api/AppRoutesApi.md#updateapprouteuptimecheck) | **PUT** /app-routes/{id}/uptime-check | Update the uptime check of a domain
*AppServicesApi* | [**addAppServiceVolume**](docs/Api/AppServicesApi.md#addappservicevolume) | **POST** /app-services/{id}/volumes | Add an optional app service volume
*AppServicesApi* | [**createAppServiceAnnotation**](docs/Api/AppServicesApi.md#createappserviceannotation) | **POST** /app-services/{id}/annotations | Create app service annotation
*AppServicesApi* | [**createAppServiceCronSchedule**](docs/Api/AppServicesApi.md#createappservicecronschedule) | **POST** /app-services/{id}/cron-schedules | Create app service cron schedule
*AppServicesApi* | [**createAppServiceEnvVar**](docs/Api/AppServicesApi.md#createappserviceenvvar) | **POST** /app-services/{id}/env-vars | Create app service env var
*AppServicesApi* | [**createAppServiceHelmValue**](docs/Api/AppServicesApi.md#createappservicehelmvalue) | **POST** /app-services/{id}/helm-values | Create app service Helm value
*AppServicesApi* | [**createAppServiceIntegration**](docs/Api/AppServicesApi.md#createappserviceintegration) | **POST** /app-services/{id}/integrations | Create app service integration
*AppServicesApi* | [**createAppServiceLogStream**](docs/Api/AppServicesApi.md#createappservicelogstream) | **POST** /app-services/{id}/log-streams | Create app service log stream
*AppServicesApi* | [**createAppServiceToken**](docs/Api/AppServicesApi.md#createappservicetoken) | **POST** /app-services/{id}/tokens | Create app service token
*AppServicesApi* | [**createResourcePreset**](docs/Api/AppServicesApi.md#createresourcepreset) | **POST** /resource-presets | Create custom resource preset
*AppServicesApi* | [**deleteAppServiceAnnotation**](docs/Api/AppServicesApi.md#deleteappserviceannotation) | **DELETE** /app-service-annotations/{id} | Delete app service annotation
*AppServicesApi* | [**deleteAppServiceCronSchedule**](docs/Api/AppServicesApi.md#deleteappservicecronschedule) | **DELETE** /app-service-cron-schedules/{id} | Delete app service cron schedule
*AppServicesApi* | [**deleteAppServiceCustomLink**](docs/Api/AppServicesApi.md#deleteappservicecustomlink) | **DELETE** /app-services/{id}/custom-links/{name} | Delete app service custom link
*AppServicesApi* | [**deleteAppServiceEnvVar**](docs/Api/AppServicesApi.md#deleteappserviceenvvar) | **DELETE** /app-service-env-vars/{id} | Delete app service env var
*AppServicesApi* | [**deleteAppServiceHelmValue**](docs/Api/AppServicesApi.md#deleteappservicehelmvalue) | **DELETE** /app-service-helm-values/{id} | Delete app service Helm value
*AppServicesApi* | [**deleteAppServiceIntegration**](docs/Api/AppServicesApi.md#deleteappserviceintegration) | **DELETE** /app-service-integrations/{id} | Delete app service integration
*AppServicesApi* | [**deleteAppServiceToken**](docs/Api/AppServicesApi.md#deleteappservicetoken) | **DELETE** /app-service-tokens/{id} | Delete app service token
*AppServicesApi* | [**deleteResourcePreset**](docs/Api/AppServicesApi.md#deleteresourcepreset) | **DELETE** /resource-presets/{id} | Delete custom resource preset
*AppServicesApi* | [**getAppService**](docs/Api/AppServicesApi.md#getappservice) | **GET** /app-services/{id} | Get app service
*AppServicesApi* | [**getAppServiceCronJob**](docs/Api/AppServicesApi.md#getappservicecronjob) | **GET** /app-service-cron-jobs/{id} | Get app service cron job
*AppServicesApi* | [**getAppServiceCronSchedule**](docs/Api/AppServicesApi.md#getappservicecronschedule) | **GET** /app-service-cron-schedules/{id} | Get app service cron schedule
*AppServicesApi* | [**keepLogStreamAlive**](docs/Api/AppServicesApi.md#keeplogstreamalive) | **POST** /log-streams/{id}/keep-alive | Keep log stream alive
*AppServicesApi* | [**listAppServiceAnnotations**](docs/Api/AppServicesApi.md#listappserviceannotations) | **GET** /app-services/{id}/annotations | List app service annotations
*AppServicesApi* | [**listAppServiceBackupOptionDefaults**](docs/Api/AppServicesApi.md#listappservicebackupoptiondefaults) | **GET** /app-services/{id}/options/backup-option-defaults | List effective backup option defaults
*AppServicesApi* | [**listAppServiceConfigs**](docs/Api/AppServicesApi.md#listappserviceconfigs) | **GET** /app-services/{id}/configs | List app service configs
*AppServicesApi* | [**listAppServiceContainers**](docs/Api/AppServicesApi.md#listappservicecontainers) | **GET** /app-services/{id}/containers | List app service containers
*AppServicesApi* | [**listAppServiceCronJobs**](docs/Api/AppServicesApi.md#listappservicecronjobs) | **GET** /app-service-cron-jobs | List app service cron jobs
*AppServicesApi* | [**listAppServiceCronSchedules**](docs/Api/AppServicesApi.md#listappservicecronschedules) | **GET** /app-services/{id}/cron-schedules | List app service cron schedules
*AppServicesApi* | [**listAppServiceCustomLinks**](docs/Api/AppServicesApi.md#listappservicecustomlinks) | **GET** /app-services/{id}/custom-links | List app service custom links
*AppServicesApi* | [**listAppServiceEnvVars**](docs/Api/AppServicesApi.md#listappserviceenvvars) | **GET** /app-services/{id}/env-vars | List app service env vars
*AppServicesApi* | [**listAppServiceHelmValues**](docs/Api/AppServicesApi.md#listappservicehelmvalues) | **GET** /app-services/{id}/helm-values | List app service Helm values
*AppServicesApi* | [**listAppServiceIntegrations**](docs/Api/AppServicesApi.md#listappserviceintegrations) | **GET** /app-services/{id}/integrations | List app service integrations
*AppServicesApi* | [**listAppServiceLinkCandidates**](docs/Api/AppServicesApi.md#listappservicelinkcandidates) | **GET** /app-services/{id}/links/{name}/candidates | List app service link candidates
*AppServicesApi* | [**listAppServiceLinks**](docs/Api/AppServicesApi.md#listappservicelinks) | **GET** /app-services/{id}/links | List app service links
*AppServicesApi* | [**listAppServicePods**](docs/Api/AppServicesApi.md#listappservicepods) | **GET** /app-services/{id}/pods | List app service pods
*AppServicesApi* | [**listAppServiceSettings**](docs/Api/AppServicesApi.md#listappservicesettings) | **GET** /app-services/{id}/settings | List app service settings
*AppServicesApi* | [**listAppServiceTokens**](docs/Api/AppServicesApi.md#listappservicetokens) | **GET** /app-services/{id}/tokens | List app service tokens
*AppServicesApi* | [**listAppServiceVolumeStorageClasses**](docs/Api/AppServicesApi.md#listappservicevolumestorageclasses) | **GET** /app-services/{id}/options/volume-storage-classes | List app service volume storage-class state
*AppServicesApi* | [**listAppServiceVolumes**](docs/Api/AppServicesApi.md#listappservicevolumes) | **GET** /app-services/{id}/volumes | List app service volumes
*AppServicesApi* | [**listAppServices**](docs/Api/AppServicesApi.md#listappservices) | **GET** /app-services | List app services
*AppServicesApi* | [**listResourcePresets**](docs/Api/AppServicesApi.md#listresourcepresets) | **GET** /resource-presets | List resource presets
*AppServicesApi* | [**runAppServiceAction**](docs/Api/AppServicesApi.md#runappserviceaction) | **POST** /app-services/{id}/actions/{name} | Run app service action
*AppServicesApi* | [**runAppServiceCronSchedule**](docs/Api/AppServicesApi.md#runappservicecronschedule) | **POST** /app-service-cron-schedules/{id}/run | Run app service cron schedule
*AppServicesApi* | [**setAppServiceConfig**](docs/Api/AppServicesApi.md#setappserviceconfig) | **PUT** /app-services/{id}/configs/{name} | Set app service config
*AppServicesApi* | [**setAppServiceCustomLink**](docs/Api/AppServicesApi.md#setappservicecustomlink) | **PUT** /app-services/{id}/custom-links/{name} | Set app service custom link
*AppServicesApi* | [**setAppServiceLink**](docs/Api/AppServicesApi.md#setappservicelink) | **PUT** /app-services/{id}/links/{name} | Set app service link
*AppServicesApi* | [**setAppServiceResources**](docs/Api/AppServicesApi.md#setappserviceresources) | **PUT** /app-services/{id}/resources | Set app service resources
*AppServicesApi* | [**setAppServiceSetting**](docs/Api/AppServicesApi.md#setappservicesetting) | **PUT** /app-services/{id}/settings/{name} | Set app service setting
*AppServicesApi* | [**startLogStream**](docs/Api/AppServicesApi.md#startlogstream) | **POST** /log-streams/{id}/start | Start log stream
*AppServicesApi* | [**stopLogStream**](docs/Api/AppServicesApi.md#stoplogstream) | **POST** /log-streams/{id}/stop | Stop log stream
*AppServicesApi* | [**updateAppService**](docs/Api/AppServicesApi.md#updateappservice) | **PUT** /app-services/{id} | Update app service
*AppServicesApi* | [**updateAppServiceCronSchedule**](docs/Api/AppServicesApi.md#updateappservicecronschedule) | **PUT** /app-service-cron-schedules/{id} | Update app service cron schedule
*AppServicesApi* | [**updateAppServiceDatabase**](docs/Api/AppServicesApi.md#updateappservicedatabase) | **PUT** /app-services/{id}/database | Update app service database references
*AppServicesApi* | [**updateAppServiceEnvVar**](docs/Api/AppServicesApi.md#updateappserviceenvvar) | **PUT** /app-service-env-vars/{id} | Update app service env var
*AppServicesApi* | [**updateAppServiceHelmValue**](docs/Api/AppServicesApi.md#updateappservicehelmvalue) | **PUT** /app-service-helm-values/{id} | Update app service Helm value
*AppServicesApi* | [**updateAppServiceToken**](docs/Api/AppServicesApi.md#updateappservicetoken) | **PUT** /app-service-tokens/{id} | Update app service token
*AppServicesApi* | [**updateResourcePreset**](docs/Api/AppServicesApi.md#updateresourcepreset) | **PUT** /resource-presets/{id} | Update custom resource preset
*AppsApi* | [**createApp**](docs/Api/AppsApi.md#createapp) | **POST** /apps | Create app
*AppsApi* | [**createAppPreviewEnvironment**](docs/Api/AppsApi.md#createapppreviewenvironment) | **POST** /apps/preview-environments/{id} | Create a pull request preview environment
*AppsApi* | [**createAppVulnerabilityIgnore**](docs/Api/AppsApi.md#createappvulnerabilityignore) | **POST** /apps/vulnerability-ignores/{id} | Ignore a vulnerability
*AppsApi* | [**deleteApp**](docs/Api/AppsApi.md#deleteapp) | **DELETE** /apps/{id} | Delete app
*AppsApi* | [**deleteAppVulnerabilityIgnore**](docs/Api/AppsApi.md#deleteappvulnerabilityignore) | **DELETE** /app-vulnerability-ignores/{id} | Stop ignoring a vulnerability
*AppsApi* | [**getApp**](docs/Api/AppsApi.md#getapp) | **GET** /apps/{id} | Get app
*AppsApi* | [**getAppByName**](docs/Api/AppsApi.md#getappbyname) | **GET** /apps/by-name/{name} | Get app by name
*AppsApi* | [**getAppSharing**](docs/Api/AppsApi.md#getappsharing) | **GET** /apps/sharing/{id} | Get app sharing
*AppsApi* | [**listAppPreviewPullRequests**](docs/Api/AppsApi.md#listapppreviewpullrequests) | **GET** /apps/preview-pull-requests/{id} | List pull requests for preview environments
*AppsApi* | [**listAppVulnerabilityIgnores**](docs/Api/AppsApi.md#listappvulnerabilityignores) | **GET** /apps/vulnerability-ignores/{id} | List ignored vulnerabilities
*AppsApi* | [**listApps**](docs/Api/AppsApi.md#listapps) | **GET** /apps | List apps
*AppsApi* | [**regenerateAppPreviewPassword**](docs/Api/AppsApi.md#regenerateapppreviewpassword) | **POST** /apps/preview-password/regenerate/{id} | Regenerate the preview password
*AppsApi* | [**updateApp**](docs/Api/AppsApi.md#updateapp) | **PUT** /apps/{id} | Update app
*AppsApi* | [**updateAppSettings**](docs/Api/AppsApi.md#updateappsettings) | **PUT** /apps/settings/{id} | Update app settings
*AppsApi* | [**updateAppSharing**](docs/Api/AppsApi.md#updateappsharing) | **PUT** /apps/sharing/{id} | Update app sharing
*BackupsApi* | [**createBackup**](docs/Api/BackupsApi.md#createbackup) | **POST** /backups | Create backup
*BackupsApi* | [**createBackupPreset**](docs/Api/BackupsApi.md#createbackuppreset) | **POST** /backup-presets | Create backup preset
*BackupsApi* | [**deleteBackupPreset**](docs/Api/BackupsApi.md#deletebackuppreset) | **DELETE** /backup-presets/{id} | Delete backup preset
*BackupsApi* | [**getBackup**](docs/Api/BackupsApi.md#getbackup) | **GET** /backups/{id} | Get backup
*BackupsApi* | [**getBackupDownload**](docs/Api/BackupsApi.md#getbackupdownload) | **GET** /backups/{id}/download | Get backup download URL
*BackupsApi* | [**getBackupPreset**](docs/Api/BackupsApi.md#getbackuppreset) | **GET** /backup-presets/{id} | Get backup preset
*BackupsApi* | [**listBackupPresetBackups**](docs/Api/BackupsApi.md#listbackuppresetbackups) | **GET** /backup-presets/{id}/backups | List backup preset backups
*BackupsApi* | [**listBackupPresets**](docs/Api/BackupsApi.md#listbackuppresets) | **GET** /backup-presets | List backup presets
*BackupsApi* | [**listBackups**](docs/Api/BackupsApi.md#listbackups) | **GET** /backups | List backups
*BackupsApi* | [**updateBackupPreset**](docs/Api/BackupsApi.md#updatebackuppreset) | **PUT** /backup-presets/{id} | Update backup preset
*BackupsApi* | [**voidBackupFile**](docs/Api/BackupsApi.md#voidbackupfile) | **POST** /backups/{id}/actions/void-file | Void backup file
*CertsApi* | [**deleteCustomCert**](docs/Api/CertsApi.md#deletecustomcert) | **DELETE** /certs/{id} | Delete custom certificate
*CertsApi* | [**getCert**](docs/Api/CertsApi.md#getcert) | **GET** /certs/{id} | Get cert
*CertsApi* | [**listCerts**](docs/Api/CertsApi.md#listcerts) | **GET** /certs | List certs
*ClustersApi* | [**createCluster**](docs/Api/ClustersApi.md#createcluster) | **POST** /clusters | Create cluster
*ClustersApi* | [**createClusterVulnerabilityIgnore**](docs/Api/ClustersApi.md#createclustervulnerabilityignore) | **POST** /clusters/vulnerability-ignores/{id} | Ignore a cluster vulnerability
*ClustersApi* | [**createK3SCluster**](docs/Api/ClustersApi.md#createk3scluster) | **POST** /clusters/actions/create-k3s | Create K3s cluster
*ClustersApi* | [**createWodbyCloudCluster**](docs/Api/ClustersApi.md#createwodbycloudcluster) | **POST** /clusters/actions/create-wodby-cloud | Create Wodby Cloud cluster
*ClustersApi* | [**deleteCluster**](docs/Api/ClustersApi.md#deletecluster) | **DELETE** /clusters/{id} | Delete cluster
*ClustersApi* | [**deleteClusterVulnerabilityIgnore**](docs/Api/ClustersApi.md#deleteclustervulnerabilityignore) | **DELETE** /cluster-vulnerability-ignores/{id} | Stop ignoring a cluster vulnerability
*ClustersApi* | [**getCluster**](docs/Api/ClustersApi.md#getcluster) | **GET** /clusters/{id} | Get cluster
*ClustersApi* | [**getClusterByName**](docs/Api/ClustersApi.md#getclusterbyname) | **GET** /clusters/by-name/{name} | Get cluster by name
*ClustersApi* | [**getClusterComponentUpdates**](docs/Api/ClustersApi.md#getclustercomponentupdates) | **GET** /cluster-component-updates/{id} | List cluster component updates
*ClustersApi* | [**getClusterComponents**](docs/Api/ClustersApi.md#getclustercomponents) | **GET** /cluster-components/{id} | List cluster components
*ClustersApi* | [**getClusterHostChecks**](docs/Api/ClustersApi.md#getclusterhostchecks) | **GET** /cluster-host-checks/{id} | List cluster host checks
*ClustersApi* | [**getClusterInfraAppUpgradeChangelog**](docs/Api/ClustersApi.md#getclusterinfraappupgradechangelog) | **GET** /cluster-infra-app-upgrade-changelogs/{id} | Preview cluster infrastructure app upgrades
*ClustersApi* | [**getClusterKubernetesVulnerabilities**](docs/Api/ClustersApi.md#getclusterkubernetesvulnerabilities) | **GET** /cluster-kubernetes-vulnerabilities/{id} | List Kubernetes version vulnerabilities
*ClustersApi* | [**getClusterSecurityAdvisories**](docs/Api/ClustersApi.md#getclustersecurityadvisories) | **GET** /cluster-security-advisories/{id} | List cluster security advisories
*ClustersApi* | [**getClusterSharing**](docs/Api/ClustersApi.md#getclustersharing) | **GET** /clusters/sharing/{id} | Get cluster sharing
*ClustersApi* | [**getK3SClusterInstallCommand**](docs/Api/ClustersApi.md#getk3sclusterinstallcommand) | **GET** /clusters/k3s-install-command/{id} | Get K3s install command
*ClustersApi* | [**getK3SClusterJoinCommand**](docs/Api/ClustersApi.md#getk3sclusterjoincommand) | **GET** /clusters/k3s-join-command/{id} | Get K3s join command
*ClustersApi* | [**getKubernetesVersionUpgradePlan**](docs/Api/ClustersApi.md#getkubernetesversionupgradeplan) | **GET** /cluster-kubernetes-version-upgrade-plans/{id} | Get Kubernetes version upgrade plan
*ClustersApi* | [**listClusterNodes**](docs/Api/ClustersApi.md#listclusternodes) | **GET** /cluster-nodes/{id} | List cluster nodes
*ClustersApi* | [**listClusterVulnerabilities**](docs/Api/ClustersApi.md#listclustervulnerabilities) | **GET** /cluster-vulnerabilities/{id} | List cluster vulnerabilities
*ClustersApi* | [**listClusterVulnerabilityIgnores**](docs/Api/ClustersApi.md#listclustervulnerabilityignores) | **GET** /clusters/vulnerability-ignores/{id} | List ignored cluster vulnerabilities
*ClustersApi* | [**listClusters**](docs/Api/ClustersApi.md#listclusters) | **GET** /clusters | List clusters
*ClustersApi* | [**listK3SClusterNodes**](docs/Api/ClustersApi.md#listk3sclusternodes) | **GET** /cluster-k3s-nodes/{id} | List K3s cluster nodes
*ClustersApi* | [**listK3SServerPrivateAddresses**](docs/Api/ClustersApi.md#listk3sserverprivateaddresses) | **GET** /cluster-k3s-private-addresses/{id} | List K3s server private addresses
*ClustersApi* | [**listWodbyCloudMachineTypes**](docs/Api/ClustersApi.md#listwodbycloudmachinetypes) | **GET** /wodby-cloud/machine-types | List Wodby Cloud machine types
*ClustersApi* | [**recycleClusterNodes**](docs/Api/ClustersApi.md#recycleclusternodes) | **POST** /clusters/{id}/actions/recycle-nodes | Recycle cluster nodes
*ClustersApi* | [**removeK3SClusterNode**](docs/Api/ClustersApi.md#removek3sclusternode) | **POST** /clusters/{id}/actions/remove-k3s-node | Remove K3s cluster node
*ClustersApi* | [**rescanClusterVulnerabilities**](docs/Api/ClustersApi.md#rescanclustervulnerabilities) | **POST** /clusters/{id}/actions/rescan-vulnerabilities | Rescan cluster vulnerabilities
*ClustersApi* | [**restartK3SServers**](docs/Api/ClustersApi.md#restartk3sservers) | **POST** /clusters/{id}/actions/restart-k3s-servers | Restart K3s servers
*ClustersApi* | [**scaleCluster**](docs/Api/ClustersApi.md#scalecluster) | **POST** /clusters/{id}/actions/scale | Scale cluster nodes
*ClustersApi* | [**switchK3SServerAddress**](docs/Api/ClustersApi.md#switchk3sserveraddress) | **POST** /clusters/{id}/actions/switch-k3s-server-address | Switch K3s server to a private address
*ClustersApi* | [**updateCluster**](docs/Api/ClustersApi.md#updatecluster) | **PUT** /clusters/{id} | Update cluster
*ClustersApi* | [**updateClusterComponent**](docs/Api/ClustersApi.md#updateclustercomponent) | **POST** /clusters/{id}/actions/update-component | Update a cluster component
*ClustersApi* | [**updateClusterEnvironmentPolicy**](docs/Api/ClustersApi.md#updateclusterenvironmentpolicy) | **PUT** /clusters/environment-policy/{id} | Update cluster environment policy
*ClustersApi* | [**updateClusterGPUNodePool**](docs/Api/ClustersApi.md#updateclustergpunodepool) | **POST** /clusters/{id}/actions/gpu-node-pool | Update the GPU node pool
*ClustersApi* | [**updateClusterKubernetesVersion**](docs/Api/ClustersApi.md#updateclusterkubernetesversion) | **POST** /clusters/{id}/actions/update-kubernetes-version | Update cluster Kubernetes version
*ClustersApi* | [**updateClusterSettings**](docs/Api/ClustersApi.md#updateclustersettings) | **PUT** /clusters/settings/{id} | Update cluster settings
*ClustersApi* | [**updateClusterSharing**](docs/Api/ClustersApi.md#updateclustersharing) | **PUT** /clusters/sharing/{id} | Update cluster sharing
*ClustersApi* | [**updateK3SClusterMaxPods**](docs/Api/ClustersApi.md#updatek3sclustermaxpods) | **POST** /clusters/{id}/actions/update-k3s-max-pods | Set pods per node of a K3s cluster
*ClustersApi* | [**updateK3SClusterPublicIp**](docs/Api/ClustersApi.md#updatek3sclusterpublicip) | **POST** /clusters/{id}/actions/update-k3s-public-ip | Update K3s cluster public IP
*ClustersApi* | [**updateK3SServerPackages**](docs/Api/ClustersApi.md#updatek3sserverpackages) | **POST** /clusters/{id}/actions/update-k3s-server-packages | Update K3s server packages
*ClustersApi* | [**upgradeClusterInfra**](docs/Api/ClustersApi.md#upgradeclusterinfra) | **POST** /clusters/{id}/actions/upgrade-infra | Upgrade cluster infrastructure
*ClustersApi* | [**upgradeClusterInfraApps**](docs/Api/ClustersApi.md#upgradeclusterinfraapps) | **POST** /clusters/{id}/actions/upgrade-infra-apps | Upgrade cluster infrastructure app stacks
*DatabasesApi* | [**createDatabase**](docs/Api/DatabasesApi.md#createdatabase) | **POST** /databases | Create database
*DatabasesApi* | [**createDatabaseDB**](docs/Api/DatabasesApi.md#createdatabasedb) | **POST** /database-dbs | Create database DB
*DatabasesApi* | [**createDatabaseUser**](docs/Api/DatabasesApi.md#createdatabaseuser) | **POST** /database-users | Create database user
*DatabasesApi* | [**deleteDatabase**](docs/Api/DatabasesApi.md#deletedatabase) | **DELETE** /databases/{id} | Delete database
*DatabasesApi* | [**deleteDatabaseDB**](docs/Api/DatabasesApi.md#deletedatabasedb) | **DELETE** /database-dbs/{id} | Delete database DB
*DatabasesApi* | [**deleteDatabaseUser**](docs/Api/DatabasesApi.md#deletedatabaseuser) | **DELETE** /database-users/{id} | Delete database user
*DatabasesApi* | [**getDatabase**](docs/Api/DatabasesApi.md#getdatabase) | **GET** /databases/{id} | Get database
*DatabasesApi* | [**getDatabaseByName**](docs/Api/DatabasesApi.md#getdatabasebyname) | **GET** /databases/by-name/{name} | Get database by name
*DatabasesApi* | [**getDatabaseDB**](docs/Api/DatabasesApi.md#getdatabasedb) | **GET** /database-dbs/{id} | Get database DB
*DatabasesApi* | [**getDatabaseSharing**](docs/Api/DatabasesApi.md#getdatabasesharing) | **GET** /databases/sharing/{id} | Get database sharing
*DatabasesApi* | [**listDatabaseCharsets**](docs/Api/DatabasesApi.md#listdatabasecharsets) | **GET** /databases/{id}/options/charsets | List database charsets
*DatabasesApi* | [**listDatabaseDBs**](docs/Api/DatabasesApi.md#listdatabasedbs) | **GET** /database-dbs | List database DBs
*DatabasesApi* | [**listDatabaseUsers**](docs/Api/DatabasesApi.md#listdatabaseusers) | **GET** /database-users | List database users
*DatabasesApi* | [**listDatabases**](docs/Api/DatabasesApi.md#listdatabases) | **GET** /databases | List databases
*DatabasesApi* | [**updateDatabase**](docs/Api/DatabasesApi.md#updatedatabase) | **PUT** /databases/{id} | Update database
*DatabasesApi* | [**updateDatabaseSharing**](docs/Api/DatabasesApi.md#updatedatabasesharing) | **PUT** /databases/sharing/{id} | Update database sharing
*DatabasesApi* | [**updateDatabaseUserDBs**](docs/Api/DatabasesApi.md#updatedatabaseuserdbs) | **PUT** /database-users/{id}/dbs | Update database user DB grants
*DefaultApi* | [**getOpenApiJson**](docs/Api/DefaultApi.md#getopenapijson) | **GET** /openapi.json | Get OpenAPI JSON
*DefaultApi* | [**getOpenApiYaml**](docs/Api/DefaultApi.md#getopenapiyaml) | **GET** /openapi.yaml | Get OpenAPI YAML
*GitReposApi* | [**getGitRepoUsages**](docs/Api/GitReposApi.md#getgitrepousages) | **GET** /git-repos/{id}/usages | Get Git repository usages
*GitReposApi* | [**updateGitRepoFromGit**](docs/Api/GitReposApi.md#updategitrepofromgit) | **POST** /git-repos/{id}/actions/update-from-git | Update all Git repository usages
*HelmChartsApi* | [**inspectHelmChart**](docs/Api/HelmChartsApi.md#inspecthelmchart) | **POST** /helm-charts/actions/inspect | Inspect Helm chart
*ImportsApi* | [**createImport**](docs/Api/ImportsApi.md#createimport) | **POST** /imports | Create import
*ImportsApi* | [**getImport**](docs/Api/ImportsApi.md#getimport) | **GET** /imports/{id} | Get import
*ImportsApi* | [**listImports**](docs/Api/ImportsApi.md#listimports) | **GET** /imports | List imports
*IntegrationKindsApi* | [**getIntegrationKindDatabaseSettings**](docs/Api/IntegrationKindsApi.md#getintegrationkinddatabasesettings) | **GET** /integration-kinds/{id}/database-settings | Get database settings
*IntegrationKindsApi* | [**listIntegrationKindDatabaseMachineTypes**](docs/Api/IntegrationKindsApi.md#listintegrationkinddatabasemachinetypes) | **GET** /integration-kinds/{id}/database-machine-types | List database machine types
*IntegrationKindsApi* | [**listIntegrationKindDatabaseRegions**](docs/Api/IntegrationKindsApi.md#listintegrationkinddatabaseregions) | **GET** /integration-kinds/{id}/database-regions | List database regions
*IntegrationKindsApi* | [**listIntegrationKindDatabaseTypes**](docs/Api/IntegrationKindsApi.md#listintegrationkinddatabasetypes) | **GET** /integration-kinds/{id}/database-types | List database types
*IntegrationKindsApi* | [**listIntegrationKindDatabaseVersions**](docs/Api/IntegrationKindsApi.md#listintegrationkinddatabaseversions) | **GET** /integration-kinds/{id}/database-versions | List database versions
*IntegrationsApi* | [**configureIntegration**](docs/Api/IntegrationsApi.md#configureintegration) | **PUT** /integrations/configuration/{id} | Configure integration
*IntegrationsApi* | [**createIntegration**](docs/Api/IntegrationsApi.md#createintegration) | **POST** /integrations | Create integration
*IntegrationsApi* | [**deleteIntegration**](docs/Api/IntegrationsApi.md#deleteintegration) | **DELETE** /integrations/{id} | Delete integration
*IntegrationsApi* | [**getAppAccessProviderOptions**](docs/Api/IntegrationsApi.md#getappaccessprovideroptions) | **GET** /integrations/{id}/options/app-access | Get Private App Access provider options
*IntegrationsApi* | [**getIntegration**](docs/Api/IntegrationsApi.md#getintegration) | **GET** /integrations/{id} | Get integration
*IntegrationsApi* | [**getIntegrationKubeSettings**](docs/Api/IntegrationsApi.md#getintegrationkubesettings) | **GET** /integrations/{id}/options/kube-settings | Get Kubernetes settings
*IntegrationsApi* | [**getIntegrationProviderRevisionUpgrade**](docs/Api/IntegrationsApi.md#getintegrationproviderrevisionupgrade) | **GET** /integration-provider-revision-upgrades/{id} | Preview provider revision upgrade
*IntegrationsApi* | [**getIntegrationRemoteGitRepoFilePresence**](docs/Api/IntegrationsApi.md#getintegrationremotegitrepofilepresence) | **GET** /integrations/{id}/options/remote-git-repo-file | Check a remote Git repository file
*IntegrationsApi* | [**getIntegrationSharing**](docs/Api/IntegrationsApi.md#getintegrationsharing) | **GET** /integrations/sharing/{id} | Get integration sharing
*IntegrationsApi* | [**listIntegrationKubeMachineTypes**](docs/Api/IntegrationsApi.md#listintegrationkubemachinetypes) | **GET** /integrations/{id}/options/kube-machine-types | List Kubernetes machine types
*IntegrationsApi* | [**listIntegrationKubeRegions**](docs/Api/IntegrationsApi.md#listintegrationkuberegions) | **GET** /integrations/{id}/options/kube-regions | List Kubernetes regions
*IntegrationsApi* | [**listIntegrationKubeVersions**](docs/Api/IntegrationsApi.md#listintegrationkubeversions) | **GET** /integrations/{id}/options/kube-versions | List Kubernetes versions
*IntegrationsApi* | [**listIntegrationKubeZones**](docs/Api/IntegrationsApi.md#listintegrationkubezones) | **GET** /integrations/{id}/options/kube-zones | List Kubernetes zones
*IntegrationsApi* | [**listIntegrationRemoteGitRepoBranches**](docs/Api/IntegrationsApi.md#listintegrationremotegitrepobranches) | **GET** /integrations/{id}/options/remote-git-repo-branches | List remote Git repository branches
*IntegrationsApi* | [**listIntegrationRemoteGitRepoTags**](docs/Api/IntegrationsApi.md#listintegrationremotegitrepotags) | **GET** /integrations/{id}/options/remote-git-repo-tags | List remote Git repository tags
*IntegrationsApi* | [**listIntegrationRemoteGitRepos**](docs/Api/IntegrationsApi.md#listintegrationremotegitrepos) | **GET** /integrations/{id}/options/remote-git-repos | List remote Git repositories
*IntegrationsApi* | [**listIntegrationScopes**](docs/Api/IntegrationsApi.md#listintegrationscopes) | **GET** /integrations/{id}/options/scopes | List integration scopes
*IntegrationsApi* | [**listIntegrationStorageBuckets**](docs/Api/IntegrationsApi.md#listintegrationstoragebuckets) | **GET** /integrations/{id}/options/storage-buckets | List storage buckets
*IntegrationsApi* | [**listIntegrationStorageClasses**](docs/Api/IntegrationsApi.md#listintegrationstorageclasses) | **GET** /integrations/{id}/options/storage-classes | List storage classes
*IntegrationsApi* | [**listIntegrationUsages**](docs/Api/IntegrationsApi.md#listintegrationusages) | **GET** /integrations/usages/{id} | List integration usages
*IntegrationsApi* | [**listIntegrations**](docs/Api/IntegrationsApi.md#listintegrations) | **GET** /integrations | List integrations
*IntegrationsApi* | [**resolveIntegration**](docs/Api/IntegrationsApi.md#resolveintegration) | **POST** /integrations/actions/resolve | Resolve or create integration
*IntegrationsApi* | [**searchIntegrations**](docs/Api/IntegrationsApi.md#searchintegrations) | **POST** /integrations/actions/search | Search integrations
*IntegrationsApi* | [**testIntegrationPermissions**](docs/Api/IntegrationsApi.md#testintegrationpermissions) | **POST** /integrations/{id}/actions/test-permissions | Test integration permissions
*IntegrationsApi* | [**updateIntegration**](docs/Api/IntegrationsApi.md#updateintegration) | **PUT** /integrations/{id} | Update integration
*IntegrationsApi* | [**updateIntegrationEnvironmentPolicy**](docs/Api/IntegrationsApi.md#updateintegrationenvironmentpolicy) | **PUT** /integrations/environment-policy/{id} | Update integration environment policy
*IntegrationsApi* | [**updateIntegrationSharing**](docs/Api/IntegrationsApi.md#updateintegrationsharing) | **PUT** /integrations/sharing/{id} | Update integration sharing
*IntegrationsApi* | [**upgradeIntegrationProviderRevision**](docs/Api/IntegrationsApi.md#upgradeintegrationproviderrevision) | **POST** /integrations/{id}/actions/upgrade-provider-revision | Upgrade integration provider revision
*IntegrationsApi* | [**validateAppAccessHostname**](docs/Api/IntegrationsApi.md#validateappaccesshostname) | **POST** /integrations/{id}/actions/validate-app-access-hostname | Validate a Private App Access hostname
*OrgMembershipsApi* | [**deleteOrgMembership**](docs/Api/OrgMembershipsApi.md#deleteorgmembership) | **DELETE** /org-memberships/{id} | Remove organization member
*OrgMembershipsApi* | [**getOrgMembership**](docs/Api/OrgMembershipsApi.md#getorgmembership) | **GET** /org-memberships/{id} | Get org membership
*OrgMembershipsApi* | [**inviteOrgMember**](docs/Api/OrgMembershipsApi.md#inviteorgmember) | **POST** /org-memberships | Invite organization member
*OrgMembershipsApi* | [**listOrgMemberships**](docs/Api/OrgMembershipsApi.md#listorgmemberships) | **GET** /org-memberships | List org memberships
*OrgMembershipsApi* | [**updateOrgMembership**](docs/Api/OrgMembershipsApi.md#updateorgmembership) | **PUT** /org-memberships/{id} | Update organization member role
*OrgMembershipsApi* | [**updateOrgMembershipTeams**](docs/Api/OrgMembershipsApi.md#updateorgmembershipteams) | **PUT** /org-memberships/{id}/teams | Set organization member teams
*OrgSsoApi* | [**getOrgSSOProvider**](docs/Api/OrgSsoApi.md#getorgssoprovider) | **GET** /org-sso-providers/{id} | Get organization SSO provider
*OrgSsoApi* | [**listOrgSSOProviders**](docs/Api/OrgSsoApi.md#listorgssoproviders) | **GET** /org-sso-providers | List organization SSO providers
*OrgsApi* | [**createAlertDestination**](docs/Api/OrgsApi.md#createalertdestination) | **POST** /alert-destinations | Create alert destination
*OrgsApi* | [**deleteAlertDestination**](docs/Api/OrgsApi.md#deletealertdestination) | **DELETE** /alert-destinations/{id} | Delete alert destination
*OrgsApi* | [**exportOrgUsageCSV**](docs/Api/OrgsApi.md#exportorgusagecsv) | **GET** /orgs/{id}/usage/csv | Export org usage by project as CSV
*OrgsApi* | [**getAlertRecipients**](docs/Api/OrgsApi.md#getalertrecipients) | **GET** /alert-recipients | Get alert recipients
*OrgsApi* | [**getOrg**](docs/Api/OrgsApi.md#getorg) | **GET** /orgs/{id} | Get org
*OrgsApi* | [**getOrgSubscription**](docs/Api/OrgsApi.md#getorgsubscription) | **GET** /orgs/{id}/subscription | Get org subscription
*OrgsApi* | [**getOrgUsage**](docs/Api/OrgsApi.md#getorgusage) | **GET** /orgs/{id}/usage | Get org usage by project
*OrgsApi* | [**listAlertDestinations**](docs/Api/OrgsApi.md#listalertdestinations) | **GET** /alert-destinations | List alert destinations
*OrgsApi* | [**listOrgUsagePeriods**](docs/Api/OrgsApi.md#listorgusageperiods) | **GET** /orgs/{id}/usage/periods | List org usage periods
*OrgsApi* | [**listOrgs**](docs/Api/OrgsApi.md#listorgs) | **GET** /orgs | List orgs
*OrgsApi* | [**preflightAppServiceCapacity**](docs/Api/OrgsApi.md#preflightappservicecapacity) | **POST** /orgs/{id}/actions/preflight-app-service-capacity | Preflight app-service capacity
*OrgsApi* | [**resendAlertDestinationConfirmation**](docs/Api/OrgsApi.md#resendalertdestinationconfirmation) | **POST** /alert-destinations/{id}/actions/resend-confirmation | Resend alert destination confirmation
*OrgsApi* | [**setAlertRecipients**](docs/Api/OrgsApi.md#setalertrecipients) | **PUT** /alert-recipients | Set alert recipients
*OrgsApi* | [**updateOrg**](docs/Api/OrgsApi.md#updateorg) | **PUT** /orgs/{id} | Update org
*OrgsApi* | [**updateOrgSettings**](docs/Api/OrgsApi.md#updateorgsettings) | **PUT** /orgs/{id}/settings | Update organization settings
*ProjectMembershipsApi* | [**createProjectMemberships**](docs/Api/ProjectMembershipsApi.md#createprojectmemberships) | **POST** /project-memberships | Add project members
*ProjectMembershipsApi* | [**deleteProjectMembership**](docs/Api/ProjectMembershipsApi.md#deleteprojectmembership) | **DELETE** /project-memberships/{id} | Remove project membership
*ProjectMembershipsApi* | [**listProjectMemberships**](docs/Api/ProjectMembershipsApi.md#listprojectmemberships) | **GET** /project-memberships | List project memberships
*ProjectMembershipsApi* | [**updateProjectMembership**](docs/Api/ProjectMembershipsApi.md#updateprojectmembership) | **PUT** /project-memberships/{id} | Update project membership
*ProjectRolesApi* | [**createProjectRole**](docs/Api/ProjectRolesApi.md#createprojectrole) | **POST** /project-roles | Create custom project role
*ProjectRolesApi* | [**deleteProjectRole**](docs/Api/ProjectRolesApi.md#deleteprojectrole) | **DELETE** /project-roles/{id} | Delete custom project role
*ProjectRolesApi* | [**getProjectRole**](docs/Api/ProjectRolesApi.md#getprojectrole) | **GET** /project-roles/{id} | Get custom project role
*ProjectRolesApi* | [**listProjectPermissions**](docs/Api/ProjectRolesApi.md#listprojectpermissions) | **GET** /project-permissions | List project permissions
*ProjectRolesApi* | [**listProjectRoles**](docs/Api/ProjectRolesApi.md#listprojectroles) | **GET** /project-roles | List project roles
*ProjectRolesApi* | [**updateProjectRole**](docs/Api/ProjectRolesApi.md#updateprojectrole) | **PUT** /project-roles/{id} | Update custom project role
*ProjectsApi* | [**createProject**](docs/Api/ProjectsApi.md#createproject) | **POST** /projects | Create project
*ProjectsApi* | [**deleteProject**](docs/Api/ProjectsApi.md#deleteproject) | **DELETE** /projects/{id} | Delete project
*ProjectsApi* | [**getProject**](docs/Api/ProjectsApi.md#getproject) | **GET** /projects/{id} | Get project
*ProjectsApi* | [**getProjectByName**](docs/Api/ProjectsApi.md#getprojectbyname) | **GET** /projects/by-name/{name} | Get project by name
*ProjectsApi* | [**listProjects**](docs/Api/ProjectsApi.md#listprojects) | **GET** /projects | List projects
*ProjectsApi* | [**updateProject**](docs/Api/ProjectsApi.md#updateproject) | **PUT** /projects/{id} | Update project
*ProvidersApi* | [**createProviderFromManifest**](docs/Api/ProvidersApi.md#createproviderfrommanifest) | **POST** /providers/actions/create-from-manifest | Create provider from manifest
*ProvidersApi* | [**createVariableProvider**](docs/Api/ProvidersApi.md#createvariableprovider) | **POST** /providers/actions/create-variable | Create variable provider
*ProvidersApi* | [**deleteProvider**](docs/Api/ProvidersApi.md#deleteprovider) | **DELETE** /providers/{id} | Delete provider
*ProvidersApi* | [**getProvider**](docs/Api/ProvidersApi.md#getprovider) | **GET** /providers/{id} | Get provider
*ProvidersApi* | [**getProviderByName**](docs/Api/ProvidersApi.md#getproviderbyname) | **GET** /providers/by-name/{name} | Get provider by name
*ProvidersApi* | [**getProviderRevision**](docs/Api/ProvidersApi.md#getproviderrevision) | **GET** /provider-revisions/{id} | Get provider revision
*ProvidersApi* | [**getProviderSharing**](docs/Api/ProvidersApi.md#getprovidersharing) | **GET** /providers/sharing/{id} | Get provider sharing
*ProvidersApi* | [**importProviders**](docs/Api/ProvidersApi.md#importproviders) | **POST** /providers/actions/import | Import providers from Git
*ProvidersApi* | [**listProviders**](docs/Api/ProvidersApi.md#listproviders) | **GET** /providers | List providers
*ProvidersApi* | [**updateProvider**](docs/Api/ProvidersApi.md#updateprovider) | **PUT** /providers/{id} | Update provider
*ProvidersApi* | [**updateProviderFromGit**](docs/Api/ProvidersApi.md#updateproviderfromgit) | **POST** /providers/{id}/actions/update-from-git | Update provider from Git
*ProvidersApi* | [**updateProviderFromManifest**](docs/Api/ProvidersApi.md#updateproviderfrommanifest) | **POST** /providers/{id}/actions/update-from-manifest | Update provider from manifest
*ProvidersApi* | [**updateProviderSettings**](docs/Api/ProvidersApi.md#updateprovidersettings) | **PUT** /providers/settings/{id} | Update provider settings
*ProvidersApi* | [**updateProviderSharing**](docs/Api/ProvidersApi.md#updateprovidersharing) | **PUT** /providers/sharing/{id} | Update provider sharing
*ServicesApi* | [**archiveService**](docs/Api/ServicesApi.md#archiveservice) | **POST** /services/{id}/actions/archive | Archive service
*ServicesApi* | [**createServiceFromManifest**](docs/Api/ServicesApi.md#createservicefrommanifest) | **POST** /services/actions/create-from-manifest | Create service from manifest
*ServicesApi* | [**deleteService**](docs/Api/ServicesApi.md#deleteservice) | **DELETE** /services/{id} | Delete service
*ServicesApi* | [**getService**](docs/Api/ServicesApi.md#getservice) | **GET** /services/{id} | Get service
*ServicesApi* | [**getServiceByName**](docs/Api/ServicesApi.md#getservicebyname) | **GET** /services/by-name/{name} | Get service by name
*ServicesApi* | [**getServiceRevision**](docs/Api/ServicesApi.md#getservicerevision) | **GET** /service-revisions/{id} | Get service revision
*ServicesApi* | [**getServiceSharing**](docs/Api/ServicesApi.md#getservicesharing) | **GET** /services/sharing/{id} | Get service sharing
*ServicesApi* | [**importServices**](docs/Api/ServicesApi.md#importservices) | **POST** /services/actions/import | Import services from Git
*ServicesApi* | [**listInheritingServices**](docs/Api/ServicesApi.md#listinheritingservices) | **GET** /services/by-name/{name}/inheriting-services | List inheriting services
*ServicesApi* | [**listResolvedServiceConfigs**](docs/Api/ServicesApi.md#listresolvedserviceconfigs) | **GET** /service-revisions/{id}/configs | List resolved service configs
*ServicesApi* | [**listServiceLinkCandidates**](docs/Api/ServicesApi.md#listservicelinkcandidates) | **GET** /services/{name}/options/link-candidates | List service link candidates
*ServicesApi* | [**listServices**](docs/Api/ServicesApi.md#listservices) | **GET** /services | List services
*ServicesApi* | [**scaffoldServiceFromHelmChart**](docs/Api/ServicesApi.md#scaffoldservicefromhelmchart) | **POST** /services/actions/scaffold-from-helm-chart | Scaffold service from Helm chart
*ServicesApi* | [**unarchiveService**](docs/Api/ServicesApi.md#unarchiveservice) | **POST** /services/{id}/actions/unarchive | Unarchive service
*ServicesApi* | [**updateServiceFromGit**](docs/Api/ServicesApi.md#updateservicefromgit) | **POST** /services/{id}/actions/update-from-git | Update service from Git
*ServicesApi* | [**updateServiceFromManifest**](docs/Api/ServicesApi.md#updateservicefrommanifest) | **POST** /services/{id}/actions/update-from-manifest | Update service from manifest
*ServicesApi* | [**updateServiceSettings**](docs/Api/ServicesApi.md#updateservicesettings) | **PUT** /services/settings/{id} | Update service settings
*ServicesApi* | [**updateServiceSharing**](docs/Api/ServicesApi.md#updateservicesharing) | **PUT** /services/sharing/{id} | Update service sharing
*ServicesApi* | [**validateServiceManifest**](docs/Api/ServicesApi.md#validateservicemanifest) | **POST** /services/actions/validate-manifest | Validate service manifest
*StackServicesApi* | [**createStackService**](docs/Api/StackServicesApi.md#createstackservice) | **POST** /stack-services | Create stack service
*StackServicesApi* | [**createStackServiceAnnotation**](docs/Api/StackServicesApi.md#createstackserviceannotation) | **POST** /stack-services/{id}/annotations | Create stack service annotation
*StackServicesApi* | [**createStackServiceCronSchedule**](docs/Api/StackServicesApi.md#createstackservicecronschedule) | **POST** /stack-services/{id}/cron-schedules | Create stack service cron schedule
*StackServicesApi* | [**createStackServiceEnvVar**](docs/Api/StackServicesApi.md#createstackserviceenvvar) | **POST** /stack-services/{id}/env-vars | Create stack service env var
*StackServicesApi* | [**createStackServiceHelmValue**](docs/Api/StackServicesApi.md#createstackservicehelmvalue) | **POST** /stack-services/{id}/helm-values | Create stack service Helm value
*StackServicesApi* | [**createStackServiceIntegration**](docs/Api/StackServicesApi.md#createstackserviceintegration) | **POST** /stack-services/{id}/integrations | Create stack service integration
*StackServicesApi* | [**createStackServiceToken**](docs/Api/StackServicesApi.md#createstackservicetoken) | **POST** /stack-services/{id}/tokens | Create stack service token
*StackServicesApi* | [**deleteStackService**](docs/Api/StackServicesApi.md#deletestackservice) | **DELETE** /stack-services/{id} | Delete stack service
*StackServicesApi* | [**deleteStackServiceAnnotation**](docs/Api/StackServicesApi.md#deletestackserviceannotation) | **DELETE** /stack-service-annotations/{id} | Delete stack service annotation
*StackServicesApi* | [**deleteStackServiceCronSchedule**](docs/Api/StackServicesApi.md#deletestackservicecronschedule) | **DELETE** /stack-service-cron-schedules/{id} | Delete stack service cron schedule
*StackServicesApi* | [**deleteStackServiceEnvVar**](docs/Api/StackServicesApi.md#deletestackserviceenvvar) | **DELETE** /stack-service-env-vars/{id} | Delete stack service env var
*StackServicesApi* | [**deleteStackServiceHelmValue**](docs/Api/StackServicesApi.md#deletestackservicehelmvalue) | **DELETE** /stack-service-helm-values/{id} | Delete stack service Helm value
*StackServicesApi* | [**deleteStackServiceIntegration**](docs/Api/StackServicesApi.md#deletestackserviceintegration) | **DELETE** /stack-service-integrations/{id} | Delete stack service integration
*StackServicesApi* | [**deleteStackServiceToken**](docs/Api/StackServicesApi.md#deletestackservicetoken) | **DELETE** /stack-service-tokens/{id} | Delete stack service token
*StackServicesApi* | [**listStackServiceAnnotations**](docs/Api/StackServicesApi.md#liststackserviceannotations) | **GET** /stack-services/{id}/annotations | List stack service annotations
*StackServicesApi* | [**listStackServiceConfigs**](docs/Api/StackServicesApi.md#liststackserviceconfigs) | **GET** /stack-services/{id}/configs | List stack service configs
*StackServicesApi* | [**listStackServiceCronSchedules**](docs/Api/StackServicesApi.md#liststackservicecronschedules) | **GET** /stack-services/{id}/cron-schedules | List stack service cron schedules
*StackServicesApi* | [**listStackServiceEnvVars**](docs/Api/StackServicesApi.md#liststackserviceenvvars) | **GET** /stack-services/{id}/env-vars | List stack service env vars
*StackServicesApi* | [**listStackServiceHelmValues**](docs/Api/StackServicesApi.md#liststackservicehelmvalues) | **GET** /stack-services/{id}/helm-values | List stack service Helm values
*StackServicesApi* | [**listStackServiceIntegrations**](docs/Api/StackServicesApi.md#liststackserviceintegrations) | **GET** /stack-services/{id}/integrations | List stack service integrations
*StackServicesApi* | [**listStackServiceLinks**](docs/Api/StackServicesApi.md#liststackservicelinks) | **GET** /stack-services/{id}/links | List stack service links
*StackServicesApi* | [**listStackServiceTokens**](docs/Api/StackServicesApi.md#liststackservicetokens) | **GET** /stack-services/{id}/tokens | List stack service tokens
*StackServicesApi* | [**listStackServiceVolumes**](docs/Api/StackServicesApi.md#liststackservicevolumes) | **GET** /stack-services/{id}/volumes | List stack service volumes
*StackServicesApi* | [**listStackServices**](docs/Api/StackServicesApi.md#liststackservices) | **GET** /stack-services | List stack services
*StackServicesApi* | [**setStackServiceConfig**](docs/Api/StackServicesApi.md#setstackserviceconfig) | **PUT** /stack-services/{id}/configs/{name} | Set stack service config
*StackServicesApi* | [**setStackServiceLink**](docs/Api/StackServicesApi.md#setstackservicelink) | **PUT** /stack-services/{id}/links/{name} | Set stack service link
*StackServicesApi* | [**setStackServiceOptions**](docs/Api/StackServicesApi.md#setstackserviceoptions) | **PUT** /stack-services/{id}/options | Update stack service options
*StackServicesApi* | [**setStackServiceResources**](docs/Api/StackServicesApi.md#setstackserviceresources) | **PUT** /stack-services/{id}/resources | Set stack service resources
*StackServicesApi* | [**setStackServiceSetting**](docs/Api/StackServicesApi.md#setstackservicesetting) | **PUT** /stack-services/{id}/settings/{name} | Set stack service setting
*StackServicesApi* | [**setStackServiceVolume**](docs/Api/StackServicesApi.md#setstackservicevolume) | **PUT** /stack-services/{id}/volumes/{name} | Set stack service volume
*StackServicesApi* | [**updateStackService**](docs/Api/StackServicesApi.md#updatestackservice) | **PUT** /stack-services/{id} | Update stack service
*StackServicesApi* | [**updateStackServiceCronSchedule**](docs/Api/StackServicesApi.md#updatestackservicecronschedule) | **PUT** /stack-service-cron-schedules/{id} | Update stack service cron schedule
*StackServicesApi* | [**updateStackServiceEnvVar**](docs/Api/StackServicesApi.md#updatestackserviceenvvar) | **PUT** /stack-service-env-vars/{id} | Update stack service env var
*StackServicesApi* | [**updateStackServiceHelmValue**](docs/Api/StackServicesApi.md#updatestackservicehelmvalue) | **PUT** /stack-service-helm-values/{id} | Update stack service Helm value
*StackServicesApi* | [**updateStackServiceToken**](docs/Api/StackServicesApi.md#updatestackservicetoken) | **PUT** /stack-service-tokens/{id} | Update stack service token
*StacksApi* | [**createStack**](docs/Api/StacksApi.md#createstack) | **POST** /stacks | Create stack
*StacksApi* | [**createStackAnnotation**](docs/Api/StacksApi.md#createstackannotation) | **POST** /stacks/{id}/configuration/annotations | Create stack annotation
*StacksApi* | [**createStackEnvVar**](docs/Api/StacksApi.md#createstackenvvar) | **POST** /stacks/{id}/configuration/env-vars | Create stack env var
*StacksApi* | [**createStackFromManifest**](docs/Api/StacksApi.md#createstackfrommanifest) | **POST** /stacks/actions/create-from-manifest | Create stack from manifest
*StacksApi* | [**createStackHelmValue**](docs/Api/StacksApi.md#createstackhelmvalue) | **POST** /stacks/{id}/configuration/helm-values | Create stack Helm value
*StacksApi* | [**createStackToken**](docs/Api/StacksApi.md#createstacktoken) | **POST** /stacks/{id}/configuration/tokens | Create stack token
*StacksApi* | [**deleteStack**](docs/Api/StacksApi.md#deletestack) | **DELETE** /stacks/{id} | Delete stack
*StacksApi* | [**deleteStackAnnotation**](docs/Api/StacksApi.md#deletestackannotation) | **DELETE** /stack-annotations/{id} | Delete stack annotation
*StacksApi* | [**deleteStackEnvVar**](docs/Api/StacksApi.md#deletestackenvvar) | **DELETE** /stack-env-vars/{id} | Delete stack env var
*StacksApi* | [**deleteStackHelmValue**](docs/Api/StacksApi.md#deletestackhelmvalue) | **DELETE** /stack-helm-values/{id} | Delete stack Helm value
*StacksApi* | [**deleteStackToken**](docs/Api/StacksApi.md#deletestacktoken) | **DELETE** /stack-tokens/{id} | Delete stack token
*StacksApi* | [**discardStackDraft**](docs/Api/StacksApi.md#discardstackdraft) | **POST** /stacks/{id}/actions/discard-draft | Discard stack draft
*StacksApi* | [**duplicateStack**](docs/Api/StacksApi.md#duplicatestack) | **POST** /stacks/{id}/actions/duplicate | Duplicate stack
*StacksApi* | [**getStack**](docs/Api/StacksApi.md#getstack) | **GET** /stacks/{id} | Get stack
*StacksApi* | [**getStackByName**](docs/Api/StacksApi.md#getstackbyname) | **GET** /stacks/by-name/{name} | Get stack by name
*StacksApi* | [**getStackOriginSyncChangelog**](docs/Api/StacksApi.md#getstackoriginsyncchangelog) | **GET** /stack-origin-sync-changelogs/{id} | Preview stack origin synchronization
*StacksApi* | [**getStackRevision**](docs/Api/StacksApi.md#getstackrevision) | **GET** /stack-revisions/{id} | Get stack revision
*StacksApi* | [**getStackServiceUpdateChangelog**](docs/Api/StacksApi.md#getstackserviceupdatechangelog) | **GET** /stack-service-update-changelogs/{id} | Preview stack service revision updates
*StacksApi* | [**getStackSharing**](docs/Api/StacksApi.md#getstacksharing) | **GET** /stacks/sharing/{id} | Get stack sharing
*StacksApi* | [**ignoreStackServiceRevision**](docs/Api/StacksApi.md#ignorestackservicerevision) | **POST** /stacks/{id}/actions/ignore-service-revision | Ignore stack service revision
*StacksApi* | [**importStacks**](docs/Api/StacksApi.md#importstacks) | **POST** /stacks/actions/import | Import stacks from Git
*StacksApi* | [**listInfraStacks**](docs/Api/StacksApi.md#listinfrastacks) | **GET** /catalog/infra-stacks | List infrastructure stacks
*StacksApi* | [**listPublicStacks**](docs/Api/StacksApi.md#listpublicstacks) | **GET** /catalog/stacks | List public catalog stacks
*StacksApi* | [**listStackAnnotations**](docs/Api/StacksApi.md#liststackannotations) | **GET** /stack-revisions/{id}/annotations | List stack annotations
*StacksApi* | [**listStackEnvVars**](docs/Api/StacksApi.md#liststackenvvars) | **GET** /stack-revisions/{id}/env-vars | List stack env vars
*StacksApi* | [**listStackHelmValues**](docs/Api/StacksApi.md#liststackhelmvalues) | **GET** /stack-revisions/{id}/helm-values | List stack Helm values
*StacksApi* | [**listStackRevisionServices**](docs/Api/StacksApi.md#liststackrevisionservices) | **GET** /stack-revisions/{id}/services | List stack services
*StacksApi* | [**listStackTokens**](docs/Api/StacksApi.md#liststacktokens) | **GET** /stack-revisions/{id}/tokens | List stack tokens
*StacksApi* | [**listStacks**](docs/Api/StacksApi.md#liststacks) | **GET** /stacks | List stacks
*StacksApi* | [**previewStackSyncWithOrigin**](docs/Api/StacksApi.md#previewstacksyncwithorigin) | **POST** /stacks/{id}/actions/preview-sync-origin | Preview stack sync with origin
*StacksApi* | [**publishStackDraft**](docs/Api/StacksApi.md#publishstackdraft) | **POST** /stacks/{id}/actions/publish-draft | Publish stack draft
*StacksApi* | [**scaffoldStackFromHelmChart**](docs/Api/StacksApi.md#scaffoldstackfromhelmchart) | **POST** /stacks/actions/scaffold-from-helm-chart | Scaffold stack from Helm chart
*StacksApi* | [**syncStackWithOrigin**](docs/Api/StacksApi.md#syncstackwithorigin) | **POST** /stacks/{id}/actions/sync-origin | Sync stack with origin
*StacksApi* | [**updateStack**](docs/Api/StacksApi.md#updatestack) | **PUT** /stacks/{id} | Rename stack
*StacksApi* | [**updateStackEnvVar**](docs/Api/StacksApi.md#updatestackenvvar) | **PUT** /stack-env-vars/{id} | Update stack env var
*StacksApi* | [**updateStackFromGit**](docs/Api/StacksApi.md#updatestackfromgit) | **POST** /stacks/{id}/actions/update-from-git | Update stack from git
*StacksApi* | [**updateStackHelmValue**](docs/Api/StacksApi.md#updatestackhelmvalue) | **PUT** /stack-helm-values/{id} | Update stack Helm value
*StacksApi* | [**updateStackServiceRevisions**](docs/Api/StacksApi.md#updatestackservicerevisions) | **POST** /stacks/{id}/actions/update-service-revisions | Update stack service revisions
*StacksApi* | [**updateStackSettings**](docs/Api/StacksApi.md#updatestacksettings) | **PUT** /stacks/settings/{id} | Update stack settings
*StacksApi* | [**updateStackSharing**](docs/Api/StacksApi.md#updatestacksharing) | **PUT** /stacks/sharing/{id} | Update stack sharing
*StacksApi* | [**updateStackToken**](docs/Api/StacksApi.md#updatestacktoken) | **PUT** /stack-tokens/{id} | Update stack token
*StacksApi* | [**validateStackManifest**](docs/Api/StacksApi.md#validatestackmanifest) | **POST** /stacks/actions/validate-manifest | Validate stack manifest
*TaskStepsApi* | [**getTaskStepLogUrl**](docs/Api/TaskStepsApi.md#gettasksteplogurl) | **GET** /task-steps/{id}/log-url | Get task step log URL
*TaskStepsApi* | [**getTaskStepLogs**](docs/Api/TaskStepsApi.md#gettasksteplogs) | **GET** /task-steps/{id}/logs | Get task step logs
*TasksApi* | [**cancelTask**](docs/Api/TasksApi.md#canceltask) | **POST** /tasks/{id}/cancel | Cancel task
*TasksApi* | [**getTask**](docs/Api/TasksApi.md#gettask) | **GET** /tasks/{id} | Get task
*TasksApi* | [**listTasks**](docs/Api/TasksApi.md#listtasks) | **GET** /tasks | List tasks
*TasksApi* | [**repeatTask**](docs/Api/TasksApi.md#repeattask) | **POST** /tasks/{id}/repeat | Repeat task
*TeamsApi* | [**createTeam**](docs/Api/TeamsApi.md#createteam) | **POST** /teams | Create team
*TeamsApi* | [**deleteTeam**](docs/Api/TeamsApi.md#deleteteam) | **DELETE** /teams/{id} | Delete team
*TeamsApi* | [**getTeamByName**](docs/Api/TeamsApi.md#getteambyname) | **GET** /teams/by-name/{name} | Get team by name
*TeamsApi* | [**listTeams**](docs/Api/TeamsApi.md#listteams) | **GET** /teams | List teams
*TeamsApi* | [**updateTeam**](docs/Api/TeamsApi.md#updateteam) | **PUT** /teams/{id} | Update team
*UserApi* | [**getCurrentUser**](docs/Api/UserApi.md#getcurrentuser) | **GET** /user | Get current user
*UserApi* | [**updateCurrentUser**](docs/Api/UserApi.md#updatecurrentuser) | **PUT** /user | Update current user

## Models

- [AddAppServiceVolumeInput](docs/Model/AddAppServiceVolumeInput.md)
- [AgentChat](docs/Model/AgentChat.md)
- [AgentChatAnswerRequest](docs/Model/AgentChatAnswerRequest.md)
- [AgentChatApprovalMode](docs/Model/AgentChatApprovalMode.md)
- [AgentChatApprovalModeRequest](docs/Model/AgentChatApprovalModeRequest.md)
- [AgentChatApprovalRequest](docs/Model/AgentChatApprovalRequest.md)
- [AgentChatDetail](docs/Model/AgentChatDetail.md)
- [AgentChatMessage](docs/Model/AgentChatMessage.md)
- [AgentChatMessageRequest](docs/Model/AgentChatMessageRequest.md)
- [AgentChatToolTarget](docs/Model/AgentChatToolTarget.md)
- [AlertDestination](docs/Model/AlertDestination.md)
- [AlertDestinationInput](docs/Model/AlertDestinationInput.md)
- [AlertRecipients](docs/Model/AlertRecipients.md)
- [AlertRecipientsInput](docs/Model/AlertRecipientsInput.md)
- [App](docs/Model/App.md)
- [AppAccess](docs/Model/AppAccess.md)
- [AppAccessCleanup](docs/Model/AppAccessCleanup.md)
- [AppAccessEndpoint](docs/Model/AppAccessEndpoint.md)
- [AppAccessEndpointInput](docs/Model/AppAccessEndpointInput.md)
- [AppAccessOperationResult](docs/Model/AppAccessOperationResult.md)
- [AppAccessProviderConfiguration](docs/Model/AppAccessProviderConfiguration.md)
- [AppAccessProviderField](docs/Model/AppAccessProviderField.md)
- [AppAccessProviderOption](docs/Model/AppAccessProviderOption.md)
- [AppAccessProviderOptions](docs/Model/AppAccessProviderOptions.md)
- [AppAccessResource](docs/Model/AppAccessResource.md)
- [AppAccessSetting](docs/Model/AppAccessSetting.md)
- [AppAccessSettingInput](docs/Model/AppAccessSettingInput.md)
- [AppAnnotation](docs/Model/AppAnnotation.md)
- [AppAuth](docs/Model/AppAuth.md)
- [AppAuthScope](docs/Model/AppAuthScope.md)
- [AppAuthSource](docs/Model/AppAuthSource.md)
- [AppBuild](docs/Model/AppBuild.md)
- [AppBuildConfig](docs/Model/AppBuildConfig.md)
- [AppBuildVulnerabilityScan](docs/Model/AppBuildVulnerabilityScan.md)
- [AppBuildsCreateResponse](docs/Model/AppBuildsCreateResponse.md)
- [AppBuildsResponse](docs/Model/AppBuildsResponse.md)
- [AppDeployment](docs/Model/AppDeployment.md)
- [AppDeploymentsResponse](docs/Model/AppDeploymentsResponse.md)
- [AppEndpoint](docs/Model/AppEndpoint.md)
- [AppEnvironment](docs/Model/AppEnvironment.md)
- [AppEnvironmentAutoStackUpgradeSettings](docs/Model/AppEnvironmentAutoStackUpgradeSettings.md)
- [AppEnvironmentAutoStackUpgradeSettingsInput](docs/Model/AppEnvironmentAutoStackUpgradeSettingsInput.md)
- [AppEnvironmentBackupHealth](docs/Model/AppEnvironmentBackupHealth.md)
- [AppEnvironmentCICDSettings](docs/Model/AppEnvironmentCICDSettings.md)
- [AppEnvironmentCICDSettingsInput](docs/Model/AppEnvironmentCICDSettingsInput.md)
- [AppEnvironmentCronHealth](docs/Model/AppEnvironmentCronHealth.md)
- [AppEnvironmentDeploymentSettings](docs/Model/AppEnvironmentDeploymentSettings.md)
- [AppEnvironmentHealth](docs/Model/AppEnvironmentHealth.md)
- [AppEnvironmentMainRouteCert](docs/Model/AppEnvironmentMainRouteCert.md)
- [AppEnvironmentMaintenanceModeInput](docs/Model/AppEnvironmentMaintenanceModeInput.md)
- [AppEnvironmentMigration](docs/Model/AppEnvironmentMigration.md)
- [AppEnvironmentMigrationComponent](docs/Model/AppEnvironmentMigrationComponent.md)
- [AppEnvironmentMigrationInput](docs/Model/AppEnvironmentMigrationInput.md)
- [AppEnvironmentMigrationOperationResult](docs/Model/AppEnvironmentMigrationOperationResult.md)
- [AppEnvironmentMigrationVolumeInput](docs/Model/AppEnvironmentMigrationVolumeInput.md)
- [AppEnvironmentPermissions](docs/Model/AppEnvironmentPermissions.md)
- [AppEnvironmentPreview](docs/Model/AppEnvironmentPreview.md)
- [AppEnvironmentSecretStore](docs/Model/AppEnvironmentSecretStore.md)
- [AppEnvironmentSecretStoreInput](docs/Model/AppEnvironmentSecretStoreInput.md)
- [AppEnvironmentSettings](docs/Model/AppEnvironmentSettings.md)
- [AppEnvironmentSettingsInput](docs/Model/AppEnvironmentSettingsInput.md)
- [AppEnvironmentStackReconciliationInput](docs/Model/AppEnvironmentStackReconciliationInput.md)
- [AppEnvironmentStackUpgradeChangelog](docs/Model/AppEnvironmentStackUpgradeChangelog.md)
- [AppEnvironmentStackUpgradeInput](docs/Model/AppEnvironmentStackUpgradeInput.md)
- [AppEnvironmentStackUpgradeSettings](docs/Model/AppEnvironmentStackUpgradeSettings.md)
- [AppEnvironmentStackUpgradeSettingsInput](docs/Model/AppEnvironmentStackUpgradeSettingsInput.md)
- [AppEnvironmentVulnerabilityHealth](docs/Model/AppEnvironmentVulnerabilityHealth.md)
- [AppPort](docs/Model/AppPort.md)
- [AppPortSetting](docs/Model/AppPortSetting.md)
- [AppPortSettingInput](docs/Model/AppPortSettingInput.md)
- [AppPortSettingName](docs/Model/AppPortSettingName.md)
- [AppPortSettingsInput](docs/Model/AppPortSettingsInput.md)
- [AppPreviewEnvironmentsSettings](docs/Model/AppPreviewEnvironmentsSettings.md)
- [AppPreviewEnvironmentsSettingsInput](docs/Model/AppPreviewEnvironmentsSettingsInput.md)
- [AppPreviewImport](docs/Model/AppPreviewImport.md)
- [AppPreviewPullRequest](docs/Model/AppPreviewPullRequest.md)
- [AppPreviewPullRequestList](docs/Model/AppPreviewPullRequestList.md)
- [AppRoute](docs/Model/AppRoute.md)
- [AppRouteSetting](docs/Model/AppRouteSetting.md)
- [AppRouteSettingInput](docs/Model/AppRouteSettingInput.md)
- [AppRouteSettingName](docs/Model/AppRouteSettingName.md)
- [AppRouteSettingSource](docs/Model/AppRouteSettingSource.md)
- [AppRouteSettingsInput](docs/Model/AppRouteSettingsInput.md)
- [AppRouteTLSInput](docs/Model/AppRouteTLSInput.md)
- [AppRouteUptimeCheck](docs/Model/AppRouteUptimeCheck.md)
- [AppRouteUptimeCheckInput](docs/Model/AppRouteUptimeCheckInput.md)
- [AppService](docs/Model/AppService.md)
- [AppServiceAnnotation](docs/Model/AppServiceAnnotation.md)
- [AppServiceAnnotationSource](docs/Model/AppServiceAnnotationSource.md)
- [AppServiceBuild](docs/Model/AppServiceBuild.md)
- [AppServiceBuildArg](docs/Model/AppServiceBuildArg.md)
- [AppServiceBuildConfig](docs/Model/AppServiceBuildConfig.md)
- [AppServiceBuildVulnerabilityScan](docs/Model/AppServiceBuildVulnerabilityScan.md)
- [AppServiceCapacityPreflight](docs/Model/AppServiceCapacityPreflight.md)
- [AppServiceCapacityPreflightRequest](docs/Model/AppServiceCapacityPreflightRequest.md)
- [AppServiceConfig](docs/Model/AppServiceConfig.md)
- [AppServiceConfigurationIssue](docs/Model/AppServiceConfigurationIssue.md)
- [AppServiceContainer](docs/Model/AppServiceContainer.md)
- [AppServiceCronJob](docs/Model/AppServiceCronJob.md)
- [AppServiceCronJobsResponse](docs/Model/AppServiceCronJobsResponse.md)
- [AppServiceCronSchedule](docs/Model/AppServiceCronSchedule.md)
- [AppServiceCustomLink](docs/Model/AppServiceCustomLink.md)
- [AppServiceCustomLinkInput](docs/Model/AppServiceCustomLinkInput.md)
- [AppServiceCustomLinkInputValuesInner](docs/Model/AppServiceCustomLinkInputValuesInner.md)
- [AppServiceCustomLinkValue](docs/Model/AppServiceCustomLinkValue.md)
- [AppServiceCustomization](docs/Model/AppServiceCustomization.md)
- [AppServiceDatabaseInput](docs/Model/AppServiceDatabaseInput.md)
- [AppServiceDeployment](docs/Model/AppServiceDeployment.md)
- [AppServiceDeploymentRequest](docs/Model/AppServiceDeploymentRequest.md)
- [AppServiceEnvVar](docs/Model/AppServiceEnvVar.md)
- [AppServiceEnvVarSource](docs/Model/AppServiceEnvVarSource.md)
- [AppServiceHelmValue](docs/Model/AppServiceHelmValue.md)
- [AppServiceHelmValueSource](docs/Model/AppServiceHelmValueSource.md)
- [AppServiceInput](docs/Model/AppServiceInput.md)
- [AppServiceIntegration](docs/Model/AppServiceIntegration.md)
- [AppServiceIntegrationInput](docs/Model/AppServiceIntegrationInput.md)
- [AppServiceLink](docs/Model/AppServiceLink.md)
- [AppServiceLinkCandidate](docs/Model/AppServiceLinkCandidate.md)
- [AppServiceLinkInput](docs/Model/AppServiceLinkInput.md)
- [AppServicePod](docs/Model/AppServicePod.md)
- [AppServicePodCondition](docs/Model/AppServicePodCondition.md)
- [AppServicePodContainer](docs/Model/AppServicePodContainer.md)
- [AppServiceScalability](docs/Model/AppServiceScalability.md)
- [AppServiceScalabilityUpdateInput](docs/Model/AppServiceScalabilityUpdateInput.md)
- [AppServiceSetting](docs/Model/AppServiceSetting.md)
- [AppServiceSettingInput](docs/Model/AppServiceSettingInput.md)
- [AppServiceToken](docs/Model/AppServiceToken.md)
- [AppServiceVolume](docs/Model/AppServiceVolume.md)
- [AppServiceVolumeStorageClassState](docs/Model/AppServiceVolumeStorageClassState.md)
- [AppServiceWorkspaceMount](docs/Model/AppServiceWorkspaceMount.md)
- [AppSettings](docs/Model/AppSettings.md)
- [AppSettingsInput](docs/Model/AppSettingsInput.md)
- [AppStackAutoUpgradeRollout](docs/Model/AppStackAutoUpgradeRollout.md)
- [AppVulnerabilityIgnore](docs/Model/AppVulnerabilityIgnore.md)
- [AppVulnerabilityIgnoreInput](docs/Model/AppVulnerabilityIgnoreInput.md)
- [AutomationTimeWindow](docs/Model/AutomationTimeWindow.md)
- [AutomationTimeWindowInput](docs/Model/AutomationTimeWindowInput.md)
- [Backup](docs/Model/Backup.md)
- [BackupDownload](docs/Model/BackupDownload.md)
- [BackupOption](docs/Model/BackupOption.md)
- [BackupPreset](docs/Model/BackupPreset.md)
- [BackupsResponse](docs/Model/BackupsResponse.md)
- [BillingSubscriptionStatus](docs/Model/BillingSubscriptionStatus.md)
- [BuildImageCleanupSettings](docs/Model/BuildImageCleanupSettings.md)
- [BuildImageCleanupSettingsInput](docs/Model/BuildImageCleanupSettingsInput.md)
- [BuildSourceInput](docs/Model/BuildSourceInput.md)
- [BulkAppRouteOperationInput](docs/Model/BulkAppRouteOperationInput.md)
- [Cert](docs/Model/Cert.md)
- [CloudGPU](docs/Model/CloudGPU.md)
- [CloudMachineType](docs/Model/CloudMachineType.md)
- [Cluster](docs/Model/Cluster.md)
- [ClusterAutoInfrastructureComponentSettings](docs/Model/ClusterAutoInfrastructureComponentSettings.md)
- [ClusterAutoInfrastructureComponentSettingsInput](docs/Model/ClusterAutoInfrastructureComponentSettingsInput.md)
- [ClusterAutoInfrastructureUpgradeSettings](docs/Model/ClusterAutoInfrastructureUpgradeSettings.md)
- [ClusterAutoInfrastructureUpgradeSettingsInput](docs/Model/ClusterAutoInfrastructureUpgradeSettingsInput.md)
- [ClusterAutoKubernetesUpgradeSettings](docs/Model/ClusterAutoKubernetesUpgradeSettings.md)
- [ClusterAutoKubernetesUpgradeSettingsInput](docs/Model/ClusterAutoKubernetesUpgradeSettingsInput.md)
- [ClusterAutoUpgradeVersionPolicy](docs/Model/ClusterAutoUpgradeVersionPolicy.md)
- [ClusterAutoUpgradeVersionPolicyInput](docs/Model/ClusterAutoUpgradeVersionPolicyInput.md)
- [ClusterCapabilities](docs/Model/ClusterCapabilities.md)
- [ClusterCapabilityPolicy](docs/Model/ClusterCapabilityPolicy.md)
- [ClusterComponent](docs/Model/ClusterComponent.md)
- [ClusterComponentUpdate](docs/Model/ClusterComponentUpdate.md)
- [ClusterCreationResult](docs/Model/ClusterCreationResult.md)
- [ClusterEnvironmentPolicyInput](docs/Model/ClusterEnvironmentPolicyInput.md)
- [ClusterHostCheck](docs/Model/ClusterHostCheck.md)
- [ClusterInfraAppUpgradeChangelog](docs/Model/ClusterInfraAppUpgradeChangelog.md)
- [ClusterKubernetesVulnerabilities](docs/Model/ClusterKubernetesVulnerabilities.md)
- [ClusterKubernetesVulnerability](docs/Model/ClusterKubernetesVulnerability.md)
- [ClusterNode](docs/Model/ClusterNode.md)
- [ClusterNodePool](docs/Model/ClusterNodePool.md)
- [ClusterNodePoolInput](docs/Model/ClusterNodePoolInput.md)
- [ClusterSecurityAdvisory](docs/Model/ClusterSecurityAdvisory.md)
- [ClusterSettings](docs/Model/ClusterSettings.md)
- [ClusterSettingsInput](docs/Model/ClusterSettingsInput.md)
- [ClusterVulnerabilitiesResponse](docs/Model/ClusterVulnerabilitiesResponse.md)
- [ClusterVulnerability](docs/Model/ClusterVulnerability.md)
- [ClusterVulnerabilityIgnore](docs/Model/ClusterVulnerabilityIgnore.md)
- [ClusterVulnerabilityIgnoreInput](docs/Model/ClusterVulnerabilityIgnoreInput.md)
- [ClusterVulnerabilitySource](docs/Model/ClusterVulnerabilitySource.md)
- [ConfigOverrideInput](docs/Model/ConfigOverrideInput.md)
- [CopyStackSettingsInput](docs/Model/CopyStackSettingsInput.md)
- [CreateBuildRequest](docs/Model/CreateBuildRequest.md)
- [CreateDeploymentRequest](docs/Model/CreateDeploymentRequest.md)
- [CurrentUser](docs/Model/CurrentUser.md)
- [Database](docs/Model/Database.md)
- [DatabaseCharset](docs/Model/DatabaseCharset.md)
- [DatabaseDB](docs/Model/DatabaseDB.md)
- [DatabaseType](docs/Model/DatabaseType.md)
- [DatabaseUser](docs/Model/DatabaseUser.md)
- [DatabaseVersion](docs/Model/DatabaseVersion.md)
- [DeploymentFromCIInput](docs/Model/DeploymentFromCIInput.md)
- [DockerRegistryCredentials](docs/Model/DockerRegistryCredentials.md)
- [DuplicateStackRequest](docs/Model/DuplicateStackRequest.md)
- [EffectiveAppRouteSetting](docs/Model/EffectiveAppRouteSetting.md)
- [FieldInput](docs/Model/FieldInput.md)
- [GPUResources](docs/Model/GPUResources.md)
- [GitAutoUpdateSettings](docs/Model/GitAutoUpdateSettings.md)
- [GitAutoUpdateSettingsInput](docs/Model/GitAutoUpdateSettingsInput.md)
- [GitRepoUsage](docs/Model/GitRepoUsage.md)
- [GitRepoUsages](docs/Model/GitRepoUsages.md)
- [HelmChartAnalysis](docs/Model/HelmChartAnalysis.md)
- [HelmChartContainer](docs/Model/HelmChartContainer.md)
- [HelmChartContainerPort](docs/Model/HelmChartContainerPort.md)
- [HelmChartInput](docs/Model/HelmChartInput.md)
- [HelmChartMetadata](docs/Model/HelmChartMetadata.md)
- [HelmChartResource](docs/Model/HelmChartResource.md)
- [HelmChartService](docs/Model/HelmChartService.md)
- [HelmChartServicePort](docs/Model/HelmChartServicePort.md)
- [HelmChartServicePortTargetPort](docs/Model/HelmChartServicePortTargetPort.md)
- [HelmChartServiceScaffoldInput](docs/Model/HelmChartServiceScaffoldInput.md)
- [HelmChartServiceScaffoldResponse](docs/Model/HelmChartServiceScaffoldResponse.md)
- [HelmChartStackScaffoldInput](docs/Model/HelmChartStackScaffoldInput.md)
- [HelmChartStackScaffoldResponse](docs/Model/HelmChartStackScaffoldResponse.md)
- [HelmChartVolumeClaim](docs/Model/HelmChartVolumeClaim.md)
- [HelmChartWorkload](docs/Model/HelmChartWorkload.md)
- [IgnoreStackServiceRevisionInput](docs/Model/IgnoreStackServiceRevisionInput.md)
- [Import](docs/Model/Import.md)
- [ImportCatalogFromGitInput](docs/Model/ImportCatalogFromGitInput.md)
- [ImportFromInput](docs/Model/ImportFromInput.md)
- [ImportInput](docs/Model/ImportInput.md)
- [ImportServicesFromGitInput](docs/Model/ImportServicesFromGitInput.md)
- [ImportStacksFromGitInput](docs/Model/ImportStacksFromGitInput.md)
- [Integration](docs/Model/Integration.md)
- [IntegrationConfigurationResult](docs/Model/IntegrationConfigurationResult.md)
- [IntegrationEnvironmentPolicyInput](docs/Model/IntegrationEnvironmentPolicyInput.md)
- [IntegrationFieldValue](docs/Model/IntegrationFieldValue.md)
- [IntegrationKind](docs/Model/IntegrationKind.md)
- [IntegrationLinkInput](docs/Model/IntegrationLinkInput.md)
- [IntegrationProviderRevisionUpgrade](docs/Model/IntegrationProviderRevisionUpgrade.md)
- [IntegrationScope](docs/Model/IntegrationScope.md)
- [IntegrationUsage](docs/Model/IntegrationUsage.md)
- [IntegrationUsageTarget](docs/Model/IntegrationUsageTarget.md)
- [IntegrationUsagesResponse](docs/Model/IntegrationUsagesResponse.md)
- [IntegrationVariableRequirement](docs/Model/IntegrationVariableRequirement.md)
- [IntegrationVariableRequirementInput](docs/Model/IntegrationVariableRequirementInput.md)
- [InviteOrgMemberInput](docs/Model/InviteOrgMemberInput.md)
- [K3SClusterNode](docs/Model/K3SClusterNode.md)
- [K3SInstallCommand](docs/Model/K3SInstallCommand.md)
- [K3SJoinCommand](docs/Model/K3SJoinCommand.md)
- [K3SPrivateAddress](docs/Model/K3SPrivateAddress.md)
- [K3SServerNodesInput](docs/Model/K3SServerNodesInput.md)
- [KubeVersion](docs/Model/KubeVersion.md)
- [KubernetesEvent](docs/Model/KubernetesEvent.md)
- [KubernetesVersionUpgradePlan](docs/Model/KubernetesVersionUpgradePlan.md)
- [KubernetesVersionUpgradeTarget](docs/Model/KubernetesVersionUpgradeTarget.md)
- [LogLine](docs/Model/LogLine.md)
- [LogStream](docs/Model/LogStream.md)
- [ManifestFromYAMLInput](docs/Model/ManifestFromYAMLInput.md)
- [ManifestValidationResponse](docs/Model/ManifestValidationResponse.md)
- [NamedSecretValueInput](docs/Model/NamedSecretValueInput.md)
- [NewAnnotationInput](docs/Model/NewAnnotationInput.md)
- [NewAppAccessInput](docs/Model/NewAppAccessInput.md)
- [NewAppAnnotationInput](docs/Model/NewAppAnnotationInput.md)
- [NewAppAuthInput](docs/Model/NewAppAuthInput.md)
- [NewAppEnvironmentAccessEndpointInput](docs/Model/NewAppEnvironmentAccessEndpointInput.md)
- [NewAppEnvironmentAccessInput](docs/Model/NewAppEnvironmentAccessInput.md)
- [NewAppEnvironmentInput](docs/Model/NewAppEnvironmentInput.md)
- [NewAppInput](docs/Model/NewAppInput.md)
- [NewAppPreviewEnvironmentRequest](docs/Model/NewAppPreviewEnvironmentRequest.md)
- [NewAppRouteInput](docs/Model/NewAppRouteInput.md)
- [NewAppServiceCronScheduleInput](docs/Model/NewAppServiceCronScheduleInput.md)
- [NewAppServiceEnvVarInput](docs/Model/NewAppServiceEnvVarInput.md)
- [NewAppServiceInput](docs/Model/NewAppServiceInput.md)
- [NewAppServiceLogStreamInput](docs/Model/NewAppServiceLogStreamInput.md)
- [NewAppServiceOverrideInput](docs/Model/NewAppServiceOverrideInput.md)
- [NewBackupInput](docs/Model/NewBackupInput.md)
- [NewBackupPresetInput](docs/Model/NewBackupPresetInput.md)
- [NewBuildFromCIInput](docs/Model/NewBuildFromCIInput.md)
- [NewClusterInput](docs/Model/NewClusterInput.md)
- [NewDatabaseDBInput](docs/Model/NewDatabaseDBInput.md)
- [NewDatabaseInput](docs/Model/NewDatabaseInput.md)
- [NewDatabaseUserInput](docs/Model/NewDatabaseUserInput.md)
- [NewImportInput](docs/Model/NewImportInput.md)
- [NewIntegrationInput](docs/Model/NewIntegrationInput.md)
- [NewK3SClusterInput](docs/Model/NewK3SClusterInput.md)
- [NewProjectInput](docs/Model/NewProjectInput.md)
- [NewProjectMembershipsInput](docs/Model/NewProjectMembershipsInput.md)
- [NewStackAnnotationInput](docs/Model/NewStackAnnotationInput.md)
- [NewStackEnvVarInput](docs/Model/NewStackEnvVarInput.md)
- [NewStackHelmValueInput](docs/Model/NewStackHelmValueInput.md)
- [NewStackInput](docs/Model/NewStackInput.md)
- [NewStackServiceAnnotationInput](docs/Model/NewStackServiceAnnotationInput.md)
- [NewStackServiceCronScheduleInput](docs/Model/NewStackServiceCronScheduleInput.md)
- [NewStackServiceDefinitionInput](docs/Model/NewStackServiceDefinitionInput.md)
- [NewStackServiceEnvVarInput](docs/Model/NewStackServiceEnvVarInput.md)
- [NewStackServiceInput](docs/Model/NewStackServiceInput.md)
- [NewStackServiceScopedValueInput](docs/Model/NewStackServiceScopedValueInput.md)
- [NewStackServiceTokenInput](docs/Model/NewStackServiceTokenInput.md)
- [NewStackTokenInput](docs/Model/NewStackTokenInput.md)
- [NewVariableProviderFieldInput](docs/Model/NewVariableProviderFieldInput.md)
- [NewVariableProviderInput](docs/Model/NewVariableProviderInput.md)
- [NewWodbyCloudClusterInput](docs/Model/NewWodbyCloudClusterInput.md)
- [NewWorkspaceInput](docs/Model/NewWorkspaceInput.md)
- [NodeCapacity](docs/Model/NodeCapacity.md)
- [OperationResult](docs/Model/OperationResult.md)
- [Org](docs/Model/Org.md)
- [OrgCapabilities](docs/Model/OrgCapabilities.md)
- [OrgMembership](docs/Model/OrgMembership.md)
- [OrgMembershipRoleInput](docs/Model/OrgMembershipRoleInput.md)
- [OrgMembershipTeamMembership](docs/Model/OrgMembershipTeamMembership.md)
- [OrgMembershipTeamsInput](docs/Model/OrgMembershipTeamsInput.md)
- [OrgMembershipTeamsInputTeamsInner](docs/Model/OrgMembershipTeamsInputTeamsInner.md)
- [OrgSSODomain](docs/Model/OrgSSODomain.md)
- [OrgSSOProvider](docs/Model/OrgSSOProvider.md)
- [OrgSettings](docs/Model/OrgSettings.md)
- [OrgSettingsInput](docs/Model/OrgSettingsInput.md)
- [OrgSubscription](docs/Model/OrgSubscription.md)
- [OrgSubscriptionDetails](docs/Model/OrgSubscriptionDetails.md)
- [OrgSubscriptionPlan](docs/Model/OrgSubscriptionPlan.md)
- [OrgSubscriptionPlanDetails](docs/Model/OrgSubscriptionPlanDetails.md)
- [OrgUsageItem](docs/Model/OrgUsageItem.md)
- [OrgUsagePeriod](docs/Model/OrgUsagePeriod.md)
- [OrgUsageProject](docs/Model/OrgUsageProject.md)
- [OrgUsageReport](docs/Model/OrgUsageReport.md)
- [ProblemDetails](docs/Model/ProblemDetails.md)
- [ProblemFieldError](docs/Model/ProblemFieldError.md)
- [Project](docs/Model/Project.md)
- [ProjectMembership](docs/Model/ProjectMembership.md)
- [ProjectMembershipRoleInput](docs/Model/ProjectMembershipRoleInput.md)
- [ProjectPermission](docs/Model/ProjectPermission.md)
- [ProjectRole](docs/Model/ProjectRole.md)
- [ProjectRoleInput](docs/Model/ProjectRoleInput.md)
- [ProjectShareInput](docs/Model/ProjectShareInput.md)
- [Provider](docs/Model/Provider.md)
- [ProviderManifestInput](docs/Model/ProviderManifestInput.md)
- [ProviderManifestUpdateInput](docs/Model/ProviderManifestUpdateInput.md)
- [ProviderRevision](docs/Model/ProviderRevision.md)
- [ProviderSettingsInput](docs/Model/ProviderSettingsInput.md)
- [ProvidersResponse](docs/Model/ProvidersResponse.md)
- [RemoteGitRepo](docs/Model/RemoteGitRepo.md)
- [RemoteGitRepoFilePresence](docs/Model/RemoteGitRepoFilePresence.md)
- [RemoveK3SClusterNodeInput](docs/Model/RemoveK3SClusterNodeInput.md)
- [RepeatTaskRequest](docs/Model/RepeatTaskRequest.md)
- [ResolveIntegrationResult](docs/Model/ResolveIntegrationResult.md)
- [ResolvedServiceConfig](docs/Model/ResolvedServiceConfig.md)
- [ResourcePreset](docs/Model/ResourcePreset.md)
- [ResourcePresetInput](docs/Model/ResourcePresetInput.md)
- [ResourceProjectShare](docs/Model/ResourceProjectShare.md)
- [ResourceSharing](docs/Model/ResourceSharing.md)
- [ResourceSharingInput](docs/Model/ResourceSharingInput.md)
- [ResourcesInput](docs/Model/ResourcesInput.md)
- [ScalabilityInput](docs/Model/ScalabilityInput.md)
- [ScaleClusterInput](docs/Model/ScaleClusterInput.md)
- [SearchIntegrationsInput](docs/Model/SearchIntegrationsInput.md)
- [SecretStoreRef](docs/Model/SecretStoreRef.md)
- [SecretStoreRefInput](docs/Model/SecretStoreRefInput.md)
- [Service](docs/Model/Service.md)
- [ServiceAutoBaseRevisionUpdateSettings](docs/Model/ServiceAutoBaseRevisionUpdateSettings.md)
- [ServiceAutoBaseRevisionUpdateSettingsInput](docs/Model/ServiceAutoBaseRevisionUpdateSettingsInput.md)
- [ServiceDeploymentConfiguration](docs/Model/ServiceDeploymentConfiguration.md)
- [ServiceDeploymentConfigurationInput](docs/Model/ServiceDeploymentConfigurationInput.md)
- [ServiceDeploymentInput](docs/Model/ServiceDeploymentInput.md)
- [ServiceDeploymentPolicy](docs/Model/ServiceDeploymentPolicy.md)
- [ServiceDeploymentStrategy](docs/Model/ServiceDeploymentStrategy.md)
- [ServiceExcludedBaseVersion](docs/Model/ServiceExcludedBaseVersion.md)
- [ServiceIntegrationRequirement](docs/Model/ServiceIntegrationRequirement.md)
- [ServiceManifest](docs/Model/ServiceManifest.md)
- [ServiceManifestEnvVar](docs/Model/ServiceManifestEnvVar.md)
- [ServiceManifestExport](docs/Model/ServiceManifestExport.md)
- [ServiceManifestLink](docs/Model/ServiceManifestLink.md)
- [ServiceManifestLinkGroup](docs/Model/ServiceManifestLinkGroup.md)
- [ServiceManifestLinkSelector](docs/Model/ServiceManifestLinkSelector.md)
- [ServiceManifestLinkValue](docs/Model/ServiceManifestLinkValue.md)
- [ServiceManifestUpdateInput](docs/Model/ServiceManifestUpdateInput.md)
- [ServiceRevision](docs/Model/ServiceRevision.md)
- [ServiceRevisionChange](docs/Model/ServiceRevisionChange.md)
- [ServiceSettings](docs/Model/ServiceSettings.md)
- [ServiceSettingsInput](docs/Model/ServiceSettingsInput.md)
- [ServiceVulnerabilityHealth](docs/Model/ServiceVulnerabilityHealth.md)
- [ServiceWorkloadDeploymentConfiguration](docs/Model/ServiceWorkloadDeploymentConfiguration.md)
- [ServiceWorkloadDeploymentInput](docs/Model/ServiceWorkloadDeploymentInput.md)
- [ServicesResponse](docs/Model/ServicesResponse.md)
- [SetNullableStringValueInput](docs/Model/SetNullableStringValueInput.md)
- [SetStringValueInput](docs/Model/SetStringValueInput.md)
- [Stack](docs/Model/Stack.md)
- [StackAnnotation](docs/Model/StackAnnotation.md)
- [StackAutoOriginUpdateSettings](docs/Model/StackAutoOriginUpdateSettings.md)
- [StackAutoOriginUpdateSettingsInput](docs/Model/StackAutoOriginUpdateSettingsInput.md)
- [StackAutoOriginUpdateVersionPolicy](docs/Model/StackAutoOriginUpdateVersionPolicy.md)
- [StackAutoOriginUpdateVersionPolicyInput](docs/Model/StackAutoOriginUpdateVersionPolicyInput.md)
- [StackAutoServiceRevisionUpdateSettings](docs/Model/StackAutoServiceRevisionUpdateSettings.md)
- [StackAutoServiceRevisionUpdateSettingsInput](docs/Model/StackAutoServiceRevisionUpdateSettingsInput.md)
- [StackAutoUpdatePolicy](docs/Model/StackAutoUpdatePolicy.md)
- [StackAutoUpdatePolicyInput](docs/Model/StackAutoUpdatePolicyInput.md)
- [StackAutoUpdateVersionPolicy](docs/Model/StackAutoUpdateVersionPolicy.md)
- [StackAutoUpdateVersionPolicyInput](docs/Model/StackAutoUpdateVersionPolicyInput.md)
- [StackEnvVar](docs/Model/StackEnvVar.md)
- [StackHelmValue](docs/Model/StackHelmValue.md)
- [StackOriginSyncChangelog](docs/Model/StackOriginSyncChangelog.md)
- [StackOriginSyncPreview](docs/Model/StackOriginSyncPreview.md)
- [StackOriginSyncServiceUpdate](docs/Model/StackOriginSyncServiceUpdate.md)
- [StackRevision](docs/Model/StackRevision.md)
- [StackRevisionLinkIssue](docs/Model/StackRevisionLinkIssue.md)
- [StackService](docs/Model/StackService.md)
- [StackServiceAnnotation](docs/Model/StackServiceAnnotation.md)
- [StackServiceConfig](docs/Model/StackServiceConfig.md)
- [StackServiceConfigInput](docs/Model/StackServiceConfigInput.md)
- [StackServiceContainer](docs/Model/StackServiceContainer.md)
- [StackServiceCronSchedule](docs/Model/StackServiceCronSchedule.md)
- [StackServiceEnvVar](docs/Model/StackServiceEnvVar.md)
- [StackServiceHelmValue](docs/Model/StackServiceHelmValue.md)
- [StackServiceInput](docs/Model/StackServiceInput.md)
- [StackServiceIntegration](docs/Model/StackServiceIntegration.md)
- [StackServiceLink](docs/Model/StackServiceLink.md)
- [StackServiceLinkInput](docs/Model/StackServiceLinkInput.md)
- [StackServiceOption](docs/Model/StackServiceOption.md)
- [StackServiceOptionInput](docs/Model/StackServiceOptionInput.md)
- [StackServiceOptionsInput](docs/Model/StackServiceOptionsInput.md)
- [StackServiceSecurityFix](docs/Model/StackServiceSecurityFix.md)
- [StackServiceSetting](docs/Model/StackServiceSetting.md)
- [StackServiceToken](docs/Model/StackServiceToken.md)
- [StackServiceUpdateChangelog](docs/Model/StackServiceUpdateChangelog.md)
- [StackServiceUpdateChangelogEntry](docs/Model/StackServiceUpdateChangelogEntry.md)
- [StackServiceVolume](docs/Model/StackServiceVolume.md)
- [StackServiceVolumeInput](docs/Model/StackServiceVolumeInput.md)
- [StackSettings](docs/Model/StackSettings.md)
- [StackSettingsInput](docs/Model/StackSettingsInput.md)
- [StackSyncOptions](docs/Model/StackSyncOptions.md)
- [StackSyncOptionsInput](docs/Model/StackSyncOptionsInput.md)
- [StackToken](docs/Model/StackToken.md)
- [StackUpgradeVolumeDeletion](docs/Model/StackUpgradeVolumeDeletion.md)
- [StacksResponse](docs/Model/StacksResponse.md)
- [StartAgentChatRequest](docs/Model/StartAgentChatRequest.md)
- [StorageClass](docs/Model/StorageClass.md)
- [SwitchK3SServerAddressInput](docs/Model/SwitchK3SServerAddressInput.md)
- [SyncStackWithOriginInput](docs/Model/SyncStackWithOriginInput.md)
- [Task](docs/Model/Task.md)
- [TaskInitiator](docs/Model/TaskInitiator.md)
- [TaskJob](docs/Model/TaskJob.md)
- [TaskStep](docs/Model/TaskStep.md)
- [TaskStepLogs](docs/Model/TaskStepLogs.md)
- [TaskTreeItem](docs/Model/TaskTreeItem.md)
- [TasksResponse](docs/Model/TasksResponse.md)
- [Team](docs/Model/Team.md)
- [TeamInput](docs/Model/TeamInput.md)
- [TeamMember](docs/Model/TeamMember.md)
- [TeamMemberInput](docs/Model/TeamMemberInput.md)
- [URLResponse](docs/Model/URLResponse.md)
- [UpdateAppAccessInput](docs/Model/UpdateAppAccessInput.md)
- [UpdateAppAnnotationInput](docs/Model/UpdateAppAnnotationInput.md)
- [UpdateAppAuthInput](docs/Model/UpdateAppAuthInput.md)
- [UpdateAppPortInput](docs/Model/UpdateAppPortInput.md)
- [UpdateAppRouteInput](docs/Model/UpdateAppRouteInput.md)
- [UpdateAppServiceCronScheduleInput](docs/Model/UpdateAppServiceCronScheduleInput.md)
- [UpdateAppServiceDatabaseInput](docs/Model/UpdateAppServiceDatabaseInput.md)
- [UpdateAppServiceEnvVarInput](docs/Model/UpdateAppServiceEnvVarInput.md)
- [UpdateBackupPresetInput](docs/Model/UpdateBackupPresetInput.md)
- [UpdateClusterComponentRequest](docs/Model/UpdateClusterComponentRequest.md)
- [UpdateClusterGPUNodePoolInput](docs/Model/UpdateClusterGPUNodePoolInput.md)
- [UpdateCurrentUserRequest](docs/Model/UpdateCurrentUserRequest.md)
- [UpdateDatabaseUserDBsInput](docs/Model/UpdateDatabaseUserDBsInput.md)
- [UpdateIntegrationInput](docs/Model/UpdateIntegrationInput.md)
- [UpdateK3SClusterMaxPodsInput](docs/Model/UpdateK3SClusterMaxPodsInput.md)
- [UpdateK3SClusterPublicIPInput](docs/Model/UpdateK3SClusterPublicIPInput.md)
- [UpdateKubernetesVersionInput](docs/Model/UpdateKubernetesVersionInput.md)
- [UpdateOrgRequest](docs/Model/UpdateOrgRequest.md)
- [UpdateProjectInput](docs/Model/UpdateProjectInput.md)
- [UpdateProviderInput](docs/Model/UpdateProviderInput.md)
- [UpdateSecretValueInput](docs/Model/UpdateSecretValueInput.md)
- [UpdateStackEnvVarInput](docs/Model/UpdateStackEnvVarInput.md)
- [UpdateStackFromGitRequest](docs/Model/UpdateStackFromGitRequest.md)
- [UpdateStackHelmValueInput](docs/Model/UpdateStackHelmValueInput.md)
- [UpdateStackRequest](docs/Model/UpdateStackRequest.md)
- [UpdateStackServiceCronScheduleInput](docs/Model/UpdateStackServiceCronScheduleInput.md)
- [UpdateStackServiceEnvVarInput](docs/Model/UpdateStackServiceEnvVarInput.md)
- [UpdateStackServiceRevisionsInput](docs/Model/UpdateStackServiceRevisionsInput.md)
- [UpdateStackServiceTokenInput](docs/Model/UpdateStackServiceTokenInput.md)
- [UpdateStackTokenInput](docs/Model/UpdateStackTokenInput.md)
- [UpdateTitleRequest](docs/Model/UpdateTitleRequest.md)
- [UpgradeIntegrationProviderRevisionInput](docs/Model/UpgradeIntegrationProviderRevisionInput.md)
- [UptimeCheck](docs/Model/UptimeCheck.md)
- [UptimeCheckDetail](docs/Model/UptimeCheckDetail.md)
- [UptimeCheckIncident](docs/Model/UptimeCheckIncident.md)
- [UptimeCheckOverview](docs/Model/UptimeCheckOverview.md)
- [User](docs/Model/User.md)
- [ValidateAppAccessHostnameInput](docs/Model/ValidateAppAccessHostnameInput.md)
- [ValidationResult](docs/Model/ValidationResult.md)
- [VolumeSizeInput](docs/Model/VolumeSizeInput.md)
- [VulnerabilityCounts](docs/Model/VulnerabilityCounts.md)
- [VulnerabilityScanStatus](docs/Model/VulnerabilityScanStatus.md)
- [WodbyCloudMachineType](docs/Model/WodbyCloudMachineType.md)
- [Workspace](docs/Model/Workspace.md)
- [WorkspaceConnection](docs/Model/WorkspaceConnection.md)
- [WorkspaceEligibility200Response](docs/Model/WorkspaceEligibility200Response.md)
- [WorkspaceEligibilityRequest](docs/Model/WorkspaceEligibilityRequest.md)
- [WorkspaceGitChange](docs/Model/WorkspaceGitChange.md)
- [WorkspaceGitDiff](docs/Model/WorkspaceGitDiff.md)
- [WorkspaceGitStatus](docs/Model/WorkspaceGitStatus.md)
- [WorkspacePullInput](docs/Model/WorkspacePullInput.md)

## Authorization

Authentication schemes defined for the API:
### apiKeyHeader

- **Type**: API key
- **API key parameter name**: X-API-KEY
- **Location**: HTTP header


### ciAccessTokenHeader

- **Type**: API key
- **API key parameter name**: X-ACCESS-TOKEN
- **Location**: HTTP header


## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author



## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `1.0.0`
    - Generator version: `7.10.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
