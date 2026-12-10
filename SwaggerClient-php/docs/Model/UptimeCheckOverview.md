# # UptimeCheckOverview

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**included** | **int** | How many domains the organization&#39;s checks can cover. Null means no limit. |
**used** | **int** | How many of the organization&#39;s checks are on, in all of its projects. |
**price_per_extra_domain** | **float** | The monthly price in USD of each check beyond the included ones. Null when the organization can&#39;t have more checks than included. |
**checks** | [**\Wodby\Api\Model\UptimeCheck[]**](UptimeCheck.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
