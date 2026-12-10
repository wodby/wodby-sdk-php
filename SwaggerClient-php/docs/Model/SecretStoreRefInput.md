# # SecretStoreRefInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **string** | Which secret store of the environment&#39;s integration to read, such as secrets-manager or parameter-store. Required when the integration has more than one. | [optional]
**key** | **string** | The secret, parameter or 1Password item to read. |
**property** | **string** | One property of a structured value, such as a JSON field or a 1Password item field. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
