# # AppEnvironmentAutoStackUpgradeSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  |
**upgrade_settings** | [**\Wodby\Api\Model\AppEnvironmentStackUpgradeSettings**](AppEnvironmentStackUpgradeSettings.md) |  | [optional]
**time_window** | [**\Wodby\Api\Model\AutomationTimeWindow**](AutomationTimeWindow.md) |  | [optional]
**rollout** | [**\Wodby\Api\Model\AppStackAutoUpgradeRollout**](AppStackAutoUpgradeRollout.md) |  |
**max_deferral_days** | **int** | With the next_deployment rollout, how many days changes may wait for a deployment before the upgrade window deploys them. |
**rebuild** | **bool** | Whether services whose build inputs changed are built before they are deployed. When false, they keep their last deployed image until their next build, unless the upgrade moved them to another runtime version. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
