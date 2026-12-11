# # AlertDestination

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  |
**kind** | **string** |  |
**name** | **string** | The member&#39;s name, or an optional label for an email address. |
**user_id** | **int** | The member, for a MEMBER destination. |
**email** | **string** | Where alerts go, the member&#39;s primary email address or the email destination&#39;s address. |
**active** | **bool** | Whether alerts are sent to it, always for a member, and for an email address once confirmed and until it unsubscribes. |
**confirmed_at** | **\DateTime** |  |
**unsubscribed_at** | **\DateTime** |  |
**confirmation_sent_at** | **\DateTime** | When the last confirmation email was sent. Another can be sent 5 minutes later. |
**created_at** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
