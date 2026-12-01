# Debug access token



The `/debug_token` endpoint returns metadata about a given access token. This includes data such as the user for which the token was issued, whether the token is still valid, when it expires, and what permissions the app has for the given user.

To call this endpoint, provide either an [app access token](https://developers.facebook.com/documentation/threads/get-started/app-access-tokens) or a user access token from a [Threads tester](https://developers.facebook.com/documentation/threads/get-started#threads-testers) as the `access_token` parameter. In either case, the access token must be associated with the same app that is linked to the `input_token` being inspected. An app can only inspect tokens that belong to itself.

## Retrieve an access token&#039;s data

### Example request

```bash
curl -i -X GET \
  &quot;https://graph.threads.com/v1.0/debug_token?access_token=&lt;APP_OR_THREADS_TESTER_ACCESS_TOKEN&gt;&amp;input_token=&lt;ACCESS_TOKEN_TO_BE_INSPECTED&gt;&quot;
```

### Parameters

| Name | Description |
| --- | --- |
| `access_token`&lt;br&gt;&lt;br&gt;string | **Required.**  &lt;br&gt;An [app access token](https://developers.facebook.com/documentation/threads/get-started/app-access-tokens), or a Threads API user access token of a Threads tester. |
| `input_token`&lt;br&gt;&lt;br&gt;string | **Required.**  &lt;br&gt;The access token to be inspected (does not need to be a Threads tester but must be associated with the same app as the `access_token` parameter). |

**Note:** The `access_token` and `input_token` can be associated with different users but must be associated with the same app. If the `input_token` was issued by a different app, the call fails with the following error message: `The App_id in the input_token did not match the Viewing App`.

### Threads app access token format

A Threads app access token follows the following format: `TH|&lt;THREADS_APP_ID&gt;|&lt;THREADS_APP_SECRET&gt;`. See [App access tokens](https://developers.facebook.com/documentation/threads/get-started/app-access-tokens) for details on how to generate one.

### Example response

```json
&#123;
  &quot;data&quot;: &#123;
    &quot;type&quot;: &quot;USER&quot;,
    &quot;application&quot;: &quot;Threads API Test App&quot;,
    &quot;data_access_expires_at&quot;: 1754846089,
    &quot;expires_at&quot;: 1752254132,
    &quot;is_valid&quot;: true,
    &quot;issued_at&quot;: 1747070132,
    &quot;scopes&quot;: [
      &quot;threads_basic&quot;,
      &quot;threads_content_publish&quot;,
      &quot;threads_manage_replies&quot;,
      &quot;threads_manage_insights&quot;,
      &quot;threads_read_replies&quot;,
      &quot;threads_manage_mentions&quot;,
      &quot;threads_keyword_search&quot;,
      &quot;threads_location_tagging&quot;
    ],
    &quot;user_id&quot;: &quot;1234567890123456&quot;
  &#125;
&#125;
```

### Fields

| Name | Description |
| --- | --- |
| `data`&lt;br&gt;&lt;br&gt;object | Data wrapper around the result. |
| `type`&lt;br&gt;&lt;br&gt;string | Whether the access token is an app access token or user access token. |
| `application`&lt;br&gt;&lt;br&gt;string | Name of the application this access token is for. |
| `data_access_expires_at`&lt;br&gt;&lt;br&gt;Unixtime | Timestamp when the app&#039;s access to user data expires. |
| `expires_at`&lt;br&gt;&lt;br&gt;Unixtime | Timestamp when this access token expires. |
| `is_valid`&lt;br&gt;&lt;br&gt;Boolean | Whether the access token is still valid. |
| `issued_at`&lt;br&gt;&lt;br&gt;Unixtime | Timestamp when this access token was issued. |
| `scopes`&lt;br&gt;&lt;br&gt;list of strings | List of permissions that the user has granted for the app in this access token. |
| `user_id`&lt;br&gt;&lt;br&gt;numeric string | The ID of the user this access token is for. |



---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
