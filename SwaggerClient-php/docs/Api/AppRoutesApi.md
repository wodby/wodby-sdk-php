# Wodby\Api\AppRoutesApi

All URIs are relative to /v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**bulkOperateAppRoutes()**](AppRoutesApi.md#bulkOperateAppRoutes) | **POST** /app-routes/actions/bulk | Enable, disable or delete app routes |
| [**createAppRoute()**](AppRoutesApi.md#createAppRoute) | **POST** /app-routes | Create app route |
| [**deleteAppRoute()**](AppRoutesApi.md#deleteAppRoute) | **DELETE** /app-routes/{id} | Delete app route |
| [**deleteAppRouteSetting()**](AppRoutesApi.md#deleteAppRouteSetting) | **DELETE** /app-routes/{id}/settings/{name} | Delete app route setting |
| [**getAppRoute()**](AppRoutesApi.md#getAppRoute) | **GET** /app-routes/{id} | Get app route |
| [**getUptimeCheck()**](AppRoutesApi.md#getUptimeCheck) | **GET** /uptime-checks/{id} | Get an uptime check |
| [**listAppEnvironmentRouteSettings()**](AppRoutesApi.md#listAppEnvironmentRouteSettings) | **GET** /app-environments/route-settings/{id} | List app environment default route settings |
| [**listAppRouteSettings()**](AppRoutesApi.md#listAppRouteSettings) | **GET** /app-routes/{id}/settings | List app route settings |
| [**listAppRoutes()**](AppRoutesApi.md#listAppRoutes) | **GET** /app-routes | List app routes |
| [**listEffectiveAppRouteSettings()**](AppRoutesApi.md#listEffectiveAppRouteSettings) | **GET** /app-routes/{id}/effective-settings | List effective app route settings |
| [**listUptimeChecks()**](AppRoutesApi.md#listUptimeChecks) | **GET** /uptime-checks | List uptime checks |
| [**replaceAppEnvironmentRouteSettings()**](AppRoutesApi.md#replaceAppEnvironmentRouteSettings) | **PUT** /app-environments/route-settings/{id} | Replace app environment default route settings |
| [**replaceAppRouteSettings()**](AppRoutesApi.md#replaceAppRouteSettings) | **PUT** /app-routes/{id}/settings | Replace app route settings |
| [**retryAppRouteCertificate()**](AppRoutesApi.md#retryAppRouteCertificate) | **POST** /app-routes/{id}/actions/retry-certificate | Retry app route certificate |
| [**setAppRouteSetting()**](AppRoutesApi.md#setAppRouteSetting) | **PUT** /app-routes/{id}/settings/{name} | Set app route setting |
| [**updateAppRoute()**](AppRoutesApi.md#updateAppRoute) | **PUT** /app-routes/{id} | Update app route |
| [**updateAppRouteUptimeCheck()**](AppRoutesApi.md#updateAppRouteUptimeCheck) | **PUT** /app-routes/{id}/uptime-check | Update the uptime check of a domain |


## `bulkOperateAppRoutes()`

```php
bulkOperateAppRoutes($bulk_app_route_operation_input): \Wodby\Api\Model\OperationResult
```

Enable, disable or delete app routes

Applies one operation to several routes of an app environment in one task.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$bulk_app_route_operation_input = new \Wodby\Api\Model\BulkAppRouteOperationInput(); // \Wodby\Api\Model\BulkAppRouteOperationInput

try {
    $result = $apiInstance->bulkOperateAppRoutes($bulk_app_route_operation_input);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->bulkOperateAppRoutes: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **bulk_app_route_operation_input** | [**\Wodby\Api\Model\BulkAppRouteOperationInput**](../Model/BulkAppRouteOperationInput.md)|  | |

### Return type

[**\Wodby\Api\Model\OperationResult**](../Model/OperationResult.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createAppRoute()`

```php
createAppRoute($new_app_route_input): \Wodby\Api\Model\AppRoute
```

Create app route

Creates an app route and returns the created resource.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$new_app_route_input = new \Wodby\Api\Model\NewAppRouteInput(); // \Wodby\Api\Model\NewAppRouteInput

try {
    $result = $apiInstance->createAppRoute($new_app_route_input);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->createAppRoute: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **new_app_route_input** | [**\Wodby\Api\Model\NewAppRouteInput**](../Model/NewAppRouteInput.md)|  | |

### Return type

[**\Wodby\Api\Model\AppRoute**](../Model/AppRoute.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteAppRoute()`

```php
deleteAppRoute($id): \Wodby\Api\Model\OperationResult
```

Delete app route

Deletes a customer route and returns the operation result. Wodby-managed technical routes cannot be deleted; disable them instead.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int

try {
    $result = $apiInstance->deleteAppRoute($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->deleteAppRoute: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |

### Return type

[**\Wodby\Api\Model\OperationResult**](../Model/OperationResult.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteAppRouteSetting()`

```php
deleteAppRouteSetting($id, $name): \Wodby\Api\Model\OperationResult
```

Delete app route setting

Deletes a named app route setting and restores any applicable default.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int
$name = new \Wodby\Api\Model\\Wodby\Api\Model\AppRouteSettingName(); // \Wodby\Api\Model\AppRouteSettingName

try {
    $result = $apiInstance->deleteAppRouteSetting($id, $name);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->deleteAppRouteSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |
| **name** | [**\Wodby\Api\Model\AppRouteSettingName**](../Model/.md)|  | |

### Return type

[**\Wodby\Api\Model\OperationResult**](../Model/OperationResult.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAppRoute()`

```php
getAppRoute($id): \Wodby\Api\Model\AppRoute
```

Get app route

Returns the app route identified by the request path.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int

try {
    $result = $apiInstance->getAppRoute($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->getAppRoute: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |

### Return type

[**\Wodby\Api\Model\AppRoute**](../Model/AppRoute.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getUptimeCheck()`

```php
getUptimeCheck($id): \Wodby\Api\Model\UptimeCheckDetail
```

Get an uptime check

Returns one uptime check of a custom domain with its outages of the last 30 days, newest first. Like the list, it needs organization-wide view access, and the check's app environment must be one the caller can view. Change its settings through the update endpoint of its route.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int

try {
    $result = $apiInstance->getUptimeCheck($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->getUptimeCheck: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |

### Return type

[**\Wodby\Api\Model\UptimeCheckDetail**](../Model/UptimeCheckDetail.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAppEnvironmentRouteSettings()`

```php
listAppEnvironmentRouteSettings($id): \Wodby\Api\Model\AppRouteSetting[]
```

List app environment default route settings

Returns the app environment's default route settings. Every route inherits them unless it overrides them.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int

try {
    $result = $apiInstance->listAppEnvironmentRouteSettings($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->listAppEnvironmentRouteSettings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |

### Return type

[**\Wodby\Api\Model\AppRouteSetting[]**](../Model/AppRouteSetting.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAppRouteSettings()`

```php
listAppRouteSettings($id): \Wodby\Api\Model\AppRouteSetting[]
```

List app route settings

Returns route-specific setting overrides. Inherited app-environment defaults are not included.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int

try {
    $result = $apiInstance->listAppRouteSettings($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->listAppRouteSettings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |

### Return type

[**\Wodby\Api\Model\AppRouteSetting[]**](../Model/AppRouteSetting.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAppRoutes()`

```php
listAppRoutes($app_instance_id): \Wodby\Api\Model\AppRoute[]
```

List app routes

Returns app routes matching the request filters.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$app_instance_id = 56; // int

try {
    $result = $apiInstance->listAppRoutes($app_instance_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->listAppRoutes: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **app_instance_id** | **int**|  | |

### Return type

[**\Wodby\Api\Model\AppRoute[]**](../Model/AppRoute.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listEffectiveAppRouteSettings()`

```php
listEffectiveAppRouteSettings($id): \Wodby\Api\Model\EffectiveAppRouteSetting[]
```

List effective app route settings

Returns the resolved route settings together with whether each value came from the app defaults, active service manifest, or route override.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int

try {
    $result = $apiInstance->listEffectiveAppRouteSettings($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->listEffectiveAppRouteSettings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |

### Return type

[**\Wodby\Api\Model\EffectiveAppRouteSetting[]**](../Model/EffectiveAppRouteSetting.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listUptimeChecks()`

```php
listUptimeChecks($org_id, $project_ids): \Wodby\Api\Model\UptimeCheckOverview
```

List uptime checks

Returns the uptime checks of the custom domains in the app environments the caller can view, with the organization's usage of its included checks. Needs organization-wide view access, so members limited to some projects are refused.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$org_id = 56; // int | Optional for API-key requests; defaults to the API key's organization. If provided, it must match the key's organization.
$project_ids = 'project_ids_example'; // string | Comma-separated project ids

try {
    $result = $apiInstance->listUptimeChecks($org_id, $project_ids);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->listUptimeChecks: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **org_id** | **int**| Optional for API-key requests; defaults to the API key&#39;s organization. If provided, it must match the key&#39;s organization. | [optional] |
| **project_ids** | **string**| Comma-separated project ids | [optional] |

### Return type

[**\Wodby\Api\Model\UptimeCheckOverview**](../Model/UptimeCheckOverview.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `replaceAppEnvironmentRouteSettings()`

```php
replaceAppEnvironmentRouteSettings($id, $app_route_settings_input): \Wodby\Api\Model\AppRouteSetting[]
```

Replace app environment default route settings

Replaces all default route settings of the app environment. A setting left out is removed, so routes fall back to the service default. Returns the stored settings.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int
$app_route_settings_input = new \Wodby\Api\Model\AppRouteSettingsInput(); // \Wodby\Api\Model\AppRouteSettingsInput

try {
    $result = $apiInstance->replaceAppEnvironmentRouteSettings($id, $app_route_settings_input);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->replaceAppEnvironmentRouteSettings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |
| **app_route_settings_input** | [**\Wodby\Api\Model\AppRouteSettingsInput**](../Model/AppRouteSettingsInput.md)|  | |

### Return type

[**\Wodby\Api\Model\AppRouteSetting[]**](../Model/AppRouteSetting.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `replaceAppRouteSettings()`

```php
replaceAppRouteSettings($id, $app_route_settings_input): \Wodby\Api\Model\AppRouteSetting[]
```

Replace app route settings

Replaces all setting overrides of the route. A setting left out is removed, so the route inherits the app environment or service default. Returns the stored overrides.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int
$app_route_settings_input = new \Wodby\Api\Model\AppRouteSettingsInput(); // \Wodby\Api\Model\AppRouteSettingsInput

try {
    $result = $apiInstance->replaceAppRouteSettings($id, $app_route_settings_input);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->replaceAppRouteSettings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |
| **app_route_settings_input** | [**\Wodby\Api\Model\AppRouteSettingsInput**](../Model/AppRouteSettingsInput.md)|  | |

### Return type

[**\Wodby\Api\Model\AppRouteSetting[]**](../Model/AppRouteSetting.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `retryAppRouteCertificate()`

```php
retryAppRouteCertificate($id): \Wodby\Api\Model\OperationResult
```

Retry app route certificate

Starts certificate reconciliation again for a route whose managed certificate issuance failed or stalled.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int

try {
    $result = $apiInstance->retryAppRouteCertificate($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->retryAppRouteCertificate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |

### Return type

[**\Wodby\Api\Model\OperationResult**](../Model/OperationResult.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setAppRouteSetting()`

```php
setAppRouteSetting($id, $name, $set_string_value_input): \Wodby\Api\Model\AppRouteSetting
```

Set app route setting

Creates or updates a named app route setting.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int
$name = new \Wodby\Api\Model\\Wodby\Api\Model\AppRouteSettingName(); // \Wodby\Api\Model\AppRouteSettingName
$set_string_value_input = new \Wodby\Api\Model\SetStringValueInput(); // \Wodby\Api\Model\SetStringValueInput

try {
    $result = $apiInstance->setAppRouteSetting($id, $name, $set_string_value_input);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->setAppRouteSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |
| **name** | [**\Wodby\Api\Model\AppRouteSettingName**](../Model/.md)|  | |
| **set_string_value_input** | [**\Wodby\Api\Model\SetStringValueInput**](../Model/SetStringValueInput.md)|  | |

### Return type

[**\Wodby\Api\Model\AppRouteSetting**](../Model/AppRouteSetting.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAppRoute()`

```php
updateAppRoute($id, $update_app_route_input): \Wodby\Api\Model\AppRoute
```

Update app route

Updates the app route and returns the updated resource.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int
$update_app_route_input = new \Wodby\Api\Model\UpdateAppRouteInput(); // \Wodby\Api\Model\UpdateAppRouteInput

try {
    $result = $apiInstance->updateAppRoute($id, $update_app_route_input);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->updateAppRoute: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |
| **update_app_route_input** | [**\Wodby\Api\Model\UpdateAppRouteInput**](../Model/UpdateAppRouteInput.md)|  | |

### Return type

[**\Wodby\Api\Model\AppRoute**](../Model/AppRoute.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAppRouteUptimeCheck()`

```php
updateAppRouteUptimeCheck($id, $app_route_uptime_check_input): \Wodby\Api\Model\AppRoute
```

Update the uptime check of a domain

Changes the uptime check of the route's domain. A domain has one check, so this applies to all of its routes, and omitted fields keep their value. Turning a check on requires a paid plan and one of the organization's included checks. Wodby-managed routes, wildcard domains and routes behind App Access have no uptime check.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Wodby\Api\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');


$apiInstance = new Wodby\Api\Api\AppRoutesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int
$app_route_uptime_check_input = new \Wodby\Api\Model\AppRouteUptimeCheckInput(); // \Wodby\Api\Model\AppRouteUptimeCheckInput

try {
    $result = $apiInstance->updateAppRouteUptimeCheck($id, $app_route_uptime_check_input);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AppRoutesApi->updateAppRouteUptimeCheck: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |
| **app_route_uptime_check_input** | [**\Wodby\Api\Model\AppRouteUptimeCheckInput**](../Model/AppRouteUptimeCheckInput.md)|  | |

### Return type

[**\Wodby\Api\Model\AppRoute**](../Model/AppRoute.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
