# Retrieve and manage replies



The Threads Reply Management API allows you to read and manage replies to users&#039; own Threads posts.

## Permissions

The Threads Reply Management API requires an appropriate access token and permissions based on the endpoint you are calling. While you are testing, you can generate tokens and grant your app permissions by using the Graph API Explorer.

* `threads_basic` — Required for making any calls to all Threads API endpoints.
* `threads_content_publish` — Required for Threads publishing endpoints only.
* `threads_manage_replies` — Required for making `POST` calls to reply endpoints.
* `threads_read_replies` — Required for making `GET` calls to reply endpoints.

## Rate limits

Threads profiles are limited to 1,000 API-published replies within a rolling 24-hour period. You can retrieve a profile&#039;s current Threads replies rate limit usage with the `GET /&#123;threads-user-id&#125;/threads_publishing_limit` endpoint.

**Note:** This endpoint requires the `threads_basic`, `threads_content_publish`, and `threads_manage_replies` permissions.

### Fields

| Name | Description |
| --- | --- |
| `reply_quota_usage` | Threads reply publishing count over the last 24 hours. |
| `reply_config` | Threads reply publishing rate limit config object, which contains the `quota_total` and `quota_duration` fields. |

### Example request

```bash
curl -s -X GET \
  &quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/threads_publishing_limit?fields=reply_quota_usage,reply_config&amp;access_token=&lt;ACCESS_TOKEN&gt;&quot;
```

### Example response

```json
&#123;
  &quot;data&quot;: [
    &#123;
      &quot;reply_quota_usage&quot;: 1,
      &quot;reply_config&quot;: &#123;
        &quot;quota_total&quot;: 1000,
        &quot;quota_duration&quot;: 86400
      &#125;
    &#125;
  ]
&#125;
```

## Next steps

* [Create replies](https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies/create-replies)
* [Retrieve media replies and conversations](https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies/replies-and-conversations)
* [Reply management](https://developers.facebook.com/documentation/threads/reply-management)


---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
