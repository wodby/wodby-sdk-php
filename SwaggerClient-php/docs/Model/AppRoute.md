# # AppRoute

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  |
**host** | **string** |  |
**path** | **string** |  |
**path_type** | **string** |  |
**action** | **string** |  |
**redirect_scheme** | **string** |  | [optional]
**redirect_host** | **string** |  | [optional]
**redirect_path** | **string** |  | [optional]
**redirect_status_code** | **int** |  | [optional]
**status** | **string** |  |
**attachment_status** | **string** |  |
**attachment_checked_at** | **\DateTime** |  | [optional]
**attachment_error** | **string** |  | [optional]
**uptime_check** | [**\Wodby\Api\Model\AppRouteUptimeCheck**](AppRouteUptimeCheck.md) | The uptime check of this route&#39;s domain, shared by all routes of the domain. Null when the domain can&#39;t be checked, which covers routes Wodby manages, wildcard domains and routes behind App Access. | [optional]
**disabled** | **bool** |  |
**main** | **bool** |  |
**primary** | **bool** |  |
**private** | **bool** |  |
**technical** | **bool** | Whether Wodby generates and manages the route. | [readonly]
**app_instance_id** | **int** |  |
**app_service_id** | **int** |  |
**port_id** | **int** |  |
**cert** | [**\Wodby\Api\Model\Cert**](Cert.md) |  | [optional]
**created_at** | **\DateTime** |  |
**updated_at** | **\DateTime** |  |
**last_synced_at** | **\DateTime** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
