# # UptimeCheckDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  |
**path** | **string** | The path, optionally with a query, requested instead of the route&#39;s own path. Null requests the route&#39;s path. | [optional]
**require_success** | **bool** | Whether only 2xx and 3xx answers count as up. Otherwise any answer below 500 does. |
**state** | **string** | UNKNOWN until the domain has passed a check. PAUSED means the domain has been down for 7 days and is checked once an hour. |
**inactive_reason** | **string** | Why the domain isn&#39;t checked right now, null while it is. When several apply, the one most directly in the customer&#39;s hands is given. | [optional]
**resolved_at** | **\DateTime** | When the domain was first seen pointing somewhere. Checks start after this. | [optional]
**last_checked_at** | **\DateTime** |  | [optional]
**last_status_code** | **int** |  | [optional]
**last_error_kind** | **string** |  | [optional]
**last_response_ms** | **int** |  | [optional]
**down_since** | **\DateTime** |  | [optional]
**id** | **int** |  |
**host** | **string** |  |
**app_instance_id** | **int** |  |
**route_id** | **int** | The domain&#39;s route to link to, the main or primary one, otherwise the one with the shortest path. |
**uptime30d** | **float** | The percentage of the last 30 days the domain answered, counted from when it first resolved. Null until it has been checked. | [optional]
**incidents30d** | **int** | How many outages started or continued in the last 30 days. |
**incidents** | [**\Wodby\Api\Model\UptimeCheckIncident[]**](UptimeCheckIncident.md) | The outages that started or continued in the last 30 days, newest first. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
