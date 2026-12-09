# Threads trending topics



The Threads Trending Topics API provides businesses with data on current trending topics being surfaced on the Threads app, and lets you retrieve the top and recent posts for each trend.

## Before you begin

* All API requests must include the app&#039;s [Threads access token](https://developers.facebook.com/documentation/threads/get-started/app-access-tokens).

## Limitations

* The Threads Trending Topics API is only for retrieving public trends and their related Threads posts. You may not transfer or modify trending Threads data, and you must restrict your app users from transferring or modifying trending Threads data.
* Only trending topics being surfaced on the Threads app for the following jurisdictions are available through the API:
    * Brazil (BR)
    * Japan (JP)
    * Taiwan (TW)
    * USA (US)
    * Vietnam (VN)

## Permissions

The Threads Trending Topics API requires an appropriate access token and feature approval.

* **Threads Trending Topics** feature — Required for making `GET` calls to the `/trending_topics` and `/&lt;trend_id&gt;/posts` endpoints.

If your app has not been approved for the **Threads Trending Topics** feature, you can only call the `/trending_topics` endpoint with **basic** access. Calling `/&lt;trend_id&gt;/posts` endpoint to retrieve posts related to a trending topic requires **advanced** access for the **Threads Trending Topics** feature.

## Rate limiting

* Standard [Threads API rate limits](https://developers.facebook.com/documentation/threads/overview#rate-limiting) apply.
* Trending topics only change at most once every hour.

## Retrieve trending topics by country code

**Endpoint:** `GET graph.threads.com/trending_topics?country_code=...`

### Parameters

| Name | Description |
| --- | --- |
| `access_token`&lt;br&gt;&lt;br&gt;string | **Required.**&lt;br&gt;Threads API [app access token](https://developers.facebook.com/documentation/threads/get-started/app-access-tokens).&lt;br&gt;&lt;br&gt;**Example:** `&quot;TH\|&lt;THREADS_APP_ID&gt;\|&lt;THREADS_APP_SECRET&gt;&quot;` |
| `country_code`&lt;br&gt;&lt;br&gt;string | **Required.**&lt;br&gt;The country code of the country to fetch trending topics from.&lt;br&gt;&lt;br&gt;**Values:** `BR`, `JP`, `TW`, `US`, `VN` |

### Returned fields

These are the **fields** for each object in the returned `trends` list.

| Name | Description |
| --- | --- |
| `title`&lt;br&gt;&lt;br&gt;string | The display name of the trend. |
| `description`&lt;br&gt;&lt;br&gt;string | A description of the trend.&lt;br&gt;&lt;br&gt;**Note:** This field is not available in the Japan jurisdiction. |
| `trend_id`&lt;br&gt;&lt;br&gt;numeric string | The identifier of the trend object. |

### Example request

```bash
curl -i -G \
  -d &quot;country_code=US&quot; \
  -d &quot;access_token=&lt;APP_ACCESS_TOKEN&gt;&quot; \
&quot;https://graph.threads.com/v1.0/trending_topics&quot;
```

### Example response

```json
&#123;
  &quot;trends&quot;: [
    &#123;
      &quot;title&quot;: &quot;Solar eclipse 2026&quot;,
      &quot;description&quot;: &quot;Total solar eclipse visible across parts of Europe and North Africa on August 12&quot;,
      &quot;trend_id&quot;: &quot;9876543210123456&quot;
    &#125;,
    &#123;
      &quot;title&quot;: &quot;World Cup draw&quot;,
      &quot;description&quot;: &quot;Groups revealed for the 2026 FIFA World Cup&quot;,
      &quot;trend_id&quot;: &quot;1234567890987654&quot;
    &#125;,
    &#123;
      &quot;title&quot;: &quot;Cherry blossom season&quot;,
      &quot;description&quot;: &quot;Peak cherry blossom season arrives early in several cities&quot;,
      &quot;trend_id&quot;: &quot;4567890123456789&quot;
    &#125;,
    &#123;
      &quot;title&quot;: &quot;New album Friday&quot;,
      &quot;description&quot;: &quot;Highly anticipated album releases dropping this Friday&quot;,
      &quot;trend_id&quot;: &quot;7890123456789012&quot;
    &#125;,
    &#123;
      &quot;title&quot;: &quot;Mars rover update&quot;,
      &quot;description&quot;: &quot;Mars rover captures high-resolution images of ancient river delta&quot;,
      &quot;trend_id&quot;: &quot;3210987654321098&quot;
    &#125;
  ]
&#125;
```

## Retrieve trending posts by trend ID

**Endpoint:** `GET graph.threads.com/&#123;trend-id&#125;/posts?trending_post_type=...`

### Parameters

| Name | Description |
| --- | --- |
| `access_token`&lt;br&gt;&lt;br&gt;string | **Required.**&lt;br&gt;Threads API [app access token](https://developers.facebook.com/documentation/threads/get-started/app-access-tokens).&lt;br&gt;&lt;br&gt;**Example:** `&quot;TH\|&lt;THREADS_APP_ID&gt;\|&lt;THREADS_APP_SECRET&gt;&quot;` |
| `trending_post_type`&lt;br&gt;&lt;br&gt;string | **Optional.**&lt;br&gt;Whether to fetch recent or top posts associated with a trend.&lt;br&gt;&lt;br&gt;**Values:** `recent`, `top` |

### Returned fields

These are commonly requested fields for a post object. You can also request other fields from the
[Media retrieval](https://developers.facebook.com/documentation/threads/reference/media-retrieval) reference section, except for
the [unsupported fields](#unsupported-fields) listed below.

| Name | Description |
| --- | --- |
| `username`&lt;br&gt;&lt;br&gt;string | Username of the Threads user who created the post. |
| `id`&lt;br&gt;&lt;br&gt;numeric string | Unique identifier of the Threads post. |
| `text`&lt;br&gt;&lt;br&gt;string | The text of the Threads post. Returned for text-only posts, but optional for image, video, and carousel posts. |
| `timestamp`&lt;br&gt;&lt;br&gt;string | The date and time when the post was published returned in ISO 8601 format. |
| `media_type`&lt;br&gt;&lt;br&gt;string | The media type for the Threads post.&lt;br&gt;&lt;br&gt;**Values:** `TEXT_POST`, `IMAGE`, `VIDEO`, `CAROUSEL_ALBUM`, `AUDIO`, `REPOST_FACADE` |
| `media_url`&lt;br&gt;&lt;br&gt;URL string | The post&#039;s media URL (if any). This is only returned for posts with images, videos, or both. |
| `gif_url`&lt;br&gt;&lt;br&gt;URL string | The URL of a GIF attached to the post (if any). This is only returned for posts that have a GIF attachment. |
| `permalink`&lt;br&gt;&lt;br&gt;URL string | Permanent link to the Threads post. |

### Unsupported fields

The following fields are not supported on this endpoint:

* **Reply fields:** `conversation`, `has_replies`, `hide_status`, `is_reply`, `is_reply_owned_by_me`, `replied_to`, `replies`, `reply_approval_status`, `reply_approvals_enabled`, `reply_audience`, `root_post`
* **Owner and visibility fields:** `owner`, `allowlisted_country_codes`, `ghost_post_status`, `ghost_post_expiration_timestamp`
* **Content and attachment fields:** `children`, `poll_attachment`, `text_attachment`, `text_entities`
* **Other fields:** `deleted_at`, `insights`, `location_id`

### Example request

```bash
curl -i -G \
  -d &quot;trending_post_type=top&quot; \
  -d &quot;fields=id,media_url,text,media_type&quot; \
  -d &quot;access_token=&lt;APP_ACCESS_TOKEN&gt;&quot; \
&quot;https://graph.threads.com/v1.0/&lt;TREND_ID&gt;/posts&quot;
```

### Example response

```json
&#123;
  &quot;data&quot;: [
    &#123;
      &quot;id&quot;: &quot;18012345678901234&quot;,
      &quot;media_url&quot;: &quot;https://scontent.cdninstagram.com/...&quot;,
      &quot;text&quot;: &quot;Just witnessed the most incredible solar eclipse from my rooftop. The way the sky changed colors was unreal&quot;,
      &quot;media_type&quot;: &quot;IMAGE&quot;
    &#125;,
    &#123;
      &quot;id&quot;: &quot;18098765432109876&quot;,
      &quot;text&quot;: &quot;Fun fact: the next total solar eclipse visible from the same path won&#039;t happen for another 375 years!&quot;,
      &quot;media_type&quot;: &quot;TEXT_POST&quot;
    &#125;,
    &#123;
      &quot;id&quot;: &quot;18056789012345678&quot;,
      &quot;media_url&quot;: &quot;https://scontent.cdninstagram.com/...&quot;,
      &quot;text&quot;: &quot;Time-lapse of today&#039;s eclipse from start to finish. 4 hours compressed into 60 seconds&quot;,
      &quot;media_type&quot;: &quot;VIDEO&quot;
    &#125;,
    &#123;
      &quot;id&quot;: &quot;18034567890123456&quot;,
      &quot;media_url&quot;: &quot;https://scontent.cdninstagram.com/...&quot;,
      &quot;text&quot;: &quot;Our astronomy club set up 12 telescopes in the park for public viewing. Over 500 people showed up!&quot;,
      &quot;media_type&quot;: &quot;CAROUSEL_ALBUM&quot;
    &#125;
  ],
  &quot;paging&quot;: &#123;
    &quot;cursors&quot;: &#123;
      &quot;after&quot;: &quot;QVFIUnpKR0x2ZDZAMVXN0RjBnME1YekFEbW...&quot;
    &#125;,
    &quot;next&quot;: &quot;https://graph.threads.com/v1.0/9876543210123456/posts?access_token=&lt;ACCESS_TOKEN&gt;&amp;fields=id%2Cmedia_url%2Ctext%2Cmedia_type&amp;pretty=0&amp;trending_post_type=top&amp;limit=25&amp;after=QVFIUnpK...&quot;
  &#125;
&#125;
```


---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
