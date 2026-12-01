# Threads long-lived access tokens



By default, Threads user access tokens are short-lived and are valid for one hour. However, short-lived tokens can be exchanged for long-lived tokens.

Long-lived tokens are valid for 60 days and can be refreshed as long as they are at least 24 hours old but have not expired, and the app user has granted your app the `threads_basic` permission. Refreshed tokens are valid for 60 days from the date at which they are refreshed. Tokens that have not been refreshed in 60 days expire and can no longer be refreshed.

Permission grants are valid for 90 days. Refreshing an app user&#039;s long-lived access token extends the permission grant for another 90 days only if the user has a public profile. For app users with private profiles, refreshing a token does not extend the permission grant. They must grant permissions to your app again when the grant expires.

## Limitations

* Expired short-lived tokens cannot be exchanged for long-lived tokens. If the user&#039;s token has expired, get a new one before exchanging it for a long-lived token.
* Requests for long-lived tokens include your app secret so should only be made in server-side code, never in client-side code or in an app binary that could be decompiled. Do not share your app secret with anyone, expose it in code, send it to a client, or store it in a device.

## Get a long-lived token

Use the `GET /access_token` endpoint to exchange a short-lived Threads user access token for a long-lived token. Once you have a long-lived token, you can use it in server-side requests or send it to the client for use there.

Your request must be made server-side and include:

* A valid (unexpired) short-lived Threads user access token.
* Your Threads app secret (**App Dashboard** &gt; **App settings** &gt; **Basic** &gt; **Threads App secret**).

### Parameters

Include the following query string parameters to augment the request.

| Name | Description |
| --- | --- |
| `client_secret`&lt;br&gt;&lt;br&gt;string | **Required.**  &lt;br&gt;Your Threads app&#039;s secret, displayed in the **App Dashboard** &gt; **App settings** &gt; **Basic** &gt; **Threads App secret** field. |
| `grant_type`&lt;br&gt;&lt;br&gt;string | **Required.**  &lt;br&gt;Set this to `th_exchange_token`. |
| `access_token`&lt;br&gt;&lt;br&gt;string | **Required.**  &lt;br&gt;The valid (unexpired) short-lived Threads user access token that you want to exchange for a long-lived token. |

### Example request &#123;#sample-request&#125;

```bash
curl -i -X GET &quot;https://graph.threads.com/access_token?grant_type=th_exchange_token&amp;client_secret=&lt;THREADS_APP_SECRET&gt;&amp;access_token=&lt;SHORT_LIVED_ACCESS_TOKEN&gt;&quot;
```

### Example response &#123;#sample-response&#125;

```json
&#123;
  &quot;access_token&quot;: &quot;&lt;LONG_LIVED_USER_ACCESS_TOKEN&gt;&quot;,
  &quot;token_type&quot;: &quot;bearer&quot;,
  &quot;expires_in&quot;: 5183944 // number of seconds until token expires
&#125;
```

## Refresh a long-lived token

Use the `GET /refresh_access_token` endpoint to refresh unexpired long-lived Threads user access tokens. Refreshing a long-lived token makes it valid for 60 days again. Long-lived tokens that have not been refreshed in 60 days expire.

Your request must include:

* A valid (unexpired) long-lived Threads user access token.

### Parameters

| Name | Description |
| --- | --- |
| `grant_type`&lt;br&gt;&lt;br&gt;string | **Required.**  &lt;br&gt;Set this to `th_refresh_token`. |
| `access_token`&lt;br&gt;&lt;br&gt;string | **Required.**  &lt;br&gt;The valid (unexpired) long-lived Threads user access token that you want to refresh. |

### Example request &#123;#sample-request-1&#125;

```bash
curl -i -X GET &quot;https://graph.threads.com/refresh_access_token?grant_type=th_refresh_token&amp;access_token=&lt;LONG_LIVED_ACCESS_TOKEN&gt;&quot;
```

### Example response &#123;#sample-response-1&#125;

```json
&#123;
  &quot;access_token&quot;: &quot;&lt;LONG_LIVED_USER_ACCESS_TOKEN&gt;&quot;,
  &quot;token_type&quot;: &quot;bearer&quot;,
  &quot;expires_in&quot;: 5183944 // number of seconds until token expires
&#125;
```


---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
