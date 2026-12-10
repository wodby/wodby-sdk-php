# # AppEnvironmentAutoStackUpgradeSettingsInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  |
**upgrade_settings** | [**\Wodby\Api\Model\AppEnvironmentStackUpgradeSettingsInput**](AppEnvironmentStackUpgradeSettingsInput.md) |  | [optional]
**time_window** | [**\Wodby\Api\Model\AutomationTimeWindowInput**](AutomationTimeWindowInput.md) |  | [optional]
**rollout** | [**\Wodby\Api\Model\AppStackAutoUpgradeRollout**](AppStackAutoUpgradeRollout.md) |  | [optional]
**max_deferral_days** | **int** | Omitted keeps the current value, 7 by default. | [optional]
**rebuild** | **bool** | Omitted keeps the current choice, true by default. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
