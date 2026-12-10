# # AppRouteUptimeCheckInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | Switching a check on needs a paid plan and one of the organization&#39;s included checks. | [optional]
**path** | **string** | A path, optionally with a query, to request instead of the route&#39;s own path. An empty string goes back to the route&#39;s path. | [optional]
**require_success** | **bool** | Whether only 2xx and 3xx answers count as up. Otherwise any answer below 500 does. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
