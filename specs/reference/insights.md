# Threads API insights



The Threads insights endpoints allow you to retrieve insights for Threads media objects and users. See [Threads Insights API](https://developers.facebook.com/documentation/threads/insights) for more information.

## `GET /&#123;threads-media-id&#125;/insights`

Retrieve insights for a Threads media object. See [Media insights](https://developers.facebook.com/documentation/threads/insights#media-insights) for more information.

### Parameters

| Name | Description |
| --- | --- |
| `access_token`&lt;br&gt;&lt;br&gt;string | **Required.**  &lt;br&gt;Threads API user access token. |
| `threads-media-id`&lt;br&gt;&lt;br&gt;numeric string | **Required.**  &lt;br&gt;The path parameter of the Threads media identifier. |
| `metric`&lt;br&gt;&lt;br&gt;string | **Required.**  &lt;br&gt;A comma-separated list of the metrics to be returned. Must be at least one of the metric values.  &lt;br&gt;**Values:** `views`, `likes`, `replies`, `reposts`, `quotes`, `shares` |

## `GET /&#123;threads-user-id&#125;/threads_insights`

Retrieve insights for a Threads user. See [User insights](https://developers.facebook.com/documentation/threads/insights#user-insights) for more information.

### Parameters

| Name | Description |
| --- | --- |
| `access_token`&lt;br&gt;&lt;br&gt;string | **Required.**  &lt;br&gt;Threads API user access token. |
| `threads-user-id`&lt;br&gt;&lt;br&gt;numeric string | **Required.**  &lt;br&gt;The path parameter of the Threads user identifier. |
| `since`&lt;br&gt;&lt;br&gt;datetime | **Optional.**  &lt;br&gt;Used in conjunction with the `until` parameter to define a range. If you omit `since` and `until`, it defaults to a 2-day range: yesterday through today.  &lt;br&gt;**Format:** A Unix timestamp (such as `1767225600`) or a date (such as `2026-01-01`) |
| `until`&lt;br&gt;&lt;br&gt;datetime | **Optional.**  &lt;br&gt;Used in conjunction with the `since` parameter to define a range. If you omit `since` and `until`, it defaults to a 2-day range: yesterday through today.  &lt;br&gt;**Format:** A Unix timestamp (such as `1767225600`) or a date (such as `2026-01-01`) |
| `metric`&lt;br&gt;&lt;br&gt;string | **Required.**  &lt;br&gt;A comma-separated list of the metrics to be returned. Must be at least one of the metric values.  &lt;br&gt;**Values:** `views`, `likes`, `replies`, `reposts`, `quotes`, `clicks`, `followers_count`, `follower_demographics`  &lt;br&gt;**Note:** `follower_demographics` is not compatible with the `since` and `until` parameters. |



---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
