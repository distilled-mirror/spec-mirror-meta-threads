# Share posts to Instagram Stories



You can enable cross-sharing of a Threads post as a Story on your linked Instagram account by including the `crossreshare_to_ig` parameter when you create content using any of the Threads [publishing](https://developers.facebook.com/documentation/threads/create-posts) endpoints.

## Limitations

* The user must have a linked Instagram account. If no linked account exists, the cross-share fails but the Threads post is still published.
* Cross-sharing creates an Instagram Story, which expires after 24 hours per standard Instagram Story behavior.
* The cross-shared Story is created through the standard Instagram Story flow, so it respects the user&#039;s existing Instagram account privacy settings and Story audience controls.

## Permissions

Sharing Threads posts to Instagram Stories requires an appropriate [access token](https://developers.facebook.com/documentation/threads/get-started/get-access-tokens-and-permissions) and permissions. While you are testing, you can generate tokens and grant your app permissions by using the [Graph API Explorer](https://developers.facebook.com/tools/explorer/).

The following permissions are required:

* `threads_basic` — Required for making calls to all Threads API endpoints.
* `threads_content_publish` — Required for Threads publishing endpoints only.
* `threads_share_to_instagram` — Required for cross-sharing the Threads post to the user&#039;s linked Instagram account as a Story.

If your app has not been approved for advanced access for the `threads_content_publish` permission, you can only post on behalf of [Threads testers](https://developers.facebook.com/documentation/threads/get-started#threads-testers) on your app. After your app is published and approved, you can post on behalf of any Threads user who grants your app the permission.

## Create a cross-shared post

To cross-share a Threads post to Instagram Stories, include either the `crossreshare_to_ig` or `crossreshare_to_ig_dark_mode` parameter set to `true` when creating a Threads media container. You can use these parameters with any supported media type (text, image, video, or carousel).

### Parameters

| Name | Description |
| --- | --- |
| `crossreshare_to_ig`&lt;br&gt;&lt;br&gt;Boolean | Cross-shares a Threads post to a linked Instagram account as a Story when set to `true`.&lt;br&gt;&lt;br&gt;**Values:** `true`, `false` *(default)* |
| `crossreshare_to_ig_dark_mode`&lt;br&gt;&lt;br&gt;Boolean | Cross-shares a Threads post to a linked Instagram account as a Story in dark mode when set to `true`.&lt;br&gt;&lt;br&gt;**Values:** `true`, `false` *(default)* |

### Response fields

When you enable cross-sharing, the publish response includes the `crossreshare_to_ig_status` field:

| Name | Description |
| --- | --- |
| `id`&lt;br&gt;&lt;br&gt;numeric string | The ID of the published Threads media. |
| `crossreshare_to_ig_status`&lt;br&gt;&lt;br&gt;string | The status of the cross-share to Instagram Stories.  &lt;br&gt;**Values:** `SUCCESS`, `FAILED` |

**Note:** The Threads post is published even if the cross-share to Instagram fails. Check the `crossreshare_to_ig_status` field to confirm whether the Story was created successfully.

### Step 1: Create a Threads media container

Include the `crossreshare_to_ig` parameter when you create the media container.

#### Example request

```bash
curl -X POST \
  -d &quot;media_type=TEXT&quot; \
  --data-urlencode &quot;text=&lt;POST_TEXT&gt;&quot; \
  -d &quot;crossreshare_to_ig=true&quot; \
  -d &quot;access_token=&lt;ACCESS_TOKEN&gt;&quot; \
&quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/threads&quot;
```

#### Example response

```json
&#123;
  &quot;id&quot;: &quot;&lt;MEDIA_CONTAINER_ID&gt;&quot;
&#125;
```

### Step 2: Publish the media container

Use the `POST /&#123;threads-user-id&#125;/threads_publish` endpoint to publish the media container. The response includes the `crossreshare_to_ig_status` field.

#### Example request

```bash
curl -X POST \
  -d &quot;creation_id=&lt;MEDIA_CONTAINER_ID&gt;&quot; \
  -d &quot;access_token=&lt;ACCESS_TOKEN&gt;&quot; \
&quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/threads_publish&quot;
```

#### Example response

```json
&#123;
  &quot;id&quot;: &quot;&lt;THREADS_MEDIA_ID&gt;&quot;,
  &quot;crossreshare_to_ig_status&quot;: &quot;SUCCESS&quot;
&#125;
```


---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
