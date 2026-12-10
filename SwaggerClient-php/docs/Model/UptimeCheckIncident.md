# # UptimeCheckIncident

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  |
**started_at** | **\DateTime** |  |
**resolved_at** | **\DateTime** | When the domain answered again. Null while the outage goes on. |
**paused_at** | **\DateTime** | Since when the domain is checked once an hour, because the outage has lasted 7 days. |
**error_kind** | **string** | Why the check failed when the outage started, such as dns, connect, tls, timeout, server_error or unexpected_status. |
**status_code** | **int** | The HTTP status the domain answered with when the outage started, if it answered. |
**down_task_id** | **int** | The automatic task recorded when the outage started. Its log shows why the check failed. |
**recovered_task_id** | **int** | The automatic task recorded when the domain came back. Null while the outage goes on. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
