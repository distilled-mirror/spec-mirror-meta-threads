# Debug



The Threads debug endpoint allows you to inspect an access token. See [Debug access token](https://developers.facebook.com/documentation/threads/troubleshooting/debug-access-token) for more information.

## `GET /debug_token`

Retrieve information about an access token, such as its type, scopes, validity, and expiration.

### Parameters

| Name | Description |
| --- | --- |
| `access_token`&lt;br&gt;&lt;br&gt;string | **Required.**  &lt;br&gt;An [app access token](https://developers.facebook.com/documentation/threads/get-started/app-access-tokens), or a Threads API user access token of a Threads tester. |
| `input_token`&lt;br&gt;&lt;br&gt;string | **Required.**  &lt;br&gt;The access token to inspect. |

**Note:** The `access_token` and `input_token` can be associated with different users but must be associated with the same app. If the `input_token` was issued by a different app, the call fails with the following error message: `The App_id in the input_token did not match the Viewing App`.

### Fields

| Name | Description |
| --- | --- |
| `data`&lt;br&gt;&lt;br&gt;object | Data wrapper around the result. |
| `type`&lt;br&gt;&lt;br&gt;string | Whether the access token is an app or user access token. |
| `application`&lt;br&gt;&lt;br&gt;string | Name of the application this access token is for. |
| `data_access_expires_at`&lt;br&gt;&lt;br&gt;Unixtime | Timestamp when the app&#039;s access to user data expires. |
| `expires_at`&lt;br&gt;&lt;br&gt;Unixtime | Timestamp when this access token expires. |
| `is_valid`&lt;br&gt;&lt;br&gt;Boolean | Whether the access token is still valid. |
| `issued_at`&lt;br&gt;&lt;br&gt;Unixtime | Timestamp when this access token was issued. |
| `scopes`&lt;br&gt;&lt;br&gt;list of strings | List of permissions that the user has granted for the app in this access token. |
| `user_id`&lt;br&gt;&lt;br&gt;numeric string | The ID of the user this access token is for. |



---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
