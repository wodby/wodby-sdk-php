# # AppEnvironment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**execution_mode** | **string** |  | [optional] [default to 'standard']
**workspace** | [**\Wodby\Api\Model\Workspace**](Workspace.md) |  | [optional]
**id** | **int** |  |
**name** | **string** |  |
**title** | **string** |  |
**environment_type** | **string** |  |
**status** | **string** |  |
**outdated** | **bool** |  |
**main_domain** | **string** |  | [optional]
**main_domain_basic_auth** | **bool** | Whether basic auth protects the environment&#39;s main domain. |
**dns_target** | **string** | Hostname to point custom domains at: a CNAME for subdomains, an ALIAS or flattened CNAME for root domains. Wodby keeps it pointed at wherever the environment runs. Null until it is published. | [optional]
**main_route_cert** | [**\Wodby\Api\Model\AppEnvironmentMainRouteCert**](AppEnvironmentMainRouteCert.md) |  |
**app_id** | **int** |  |
**cluster_id** | **int** |  |
**stack_id** | **int** |  |
**stack_rev_id** | **int** |  |
**stack_name** | **string** |  |
**stack_title** | **string** |  |
**stack_icon** | **string** |  |
**stack_rev_number** | **int** |  |
**stack_version** | **string** |  |
**access** | [**\Wodby\Api\Model\AppAccess**](AppAccess.md) |  | [optional]
**routing_mode** | **string** |  |
**routing_pending** | **bool** |  |
**maintenance_mode** | **bool** |  |
**maintenance_mode_active** | **bool** |  |
**configuration_ready** | **bool** |  |
**configuration_issues** | [**\Wodby\Api\Model\AppServiceConfigurationIssue[]**](AppServiceConfigurationIssue.md) |  |
**stack_rollout_deadline** | **\DateTime** | When the upgrade window deploys stack upgrade changes that still wait under the next_deployment rollout. Absent when nothing waits. | [optional]
**settings** | [**\Wodby\Api\Model\AppEnvironmentSettings**](AppEnvironmentSettings.md) |  | [optional]
**preview** | [**\Wodby\Api\Model\AppEnvironmentPreview**](AppEnvironmentPreview.md) |  | [optional]
**permissions** | [**\Wodby\Api\Model\AppEnvironmentPermissions**](AppEnvironmentPermissions.md) |  | [optional]
**health** | [**\Wodby\Api\Model\AppEnvironmentHealth**](AppEnvironmentHealth.md) |  |
**created_at** | **\DateTime** |  |
**updated_at** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
