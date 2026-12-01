# Alt text on Threads



To aid users who are visually impaired, you can use the Threads API to set the accessibility label or alt text for each image or video that is attached to your post.

## Permissions

Publishing posts with alt text requires the following permissions:

* `threads_basic` — Required for making any calls to all Threads API endpoints.
* `threads_content_publish` — Required for Threads publishing endpoints only.

If your app has not been approved for advanced access for the `threads_content_publish` permission, you can only post on behalf of [Threads testers](https://developers.facebook.com/documentation/threads/get-started#threads-testers) on your app. After your app is published and approved, you can post on behalf of any Threads user who grants your app the permission.

### Limitations

This feature is not available for text-only posts. It only works on image, video, and carousel posts.

## Publishing

Alt text can be configured when making a request to the `POST /threads` endpoint to [create a media object](https://developers.facebook.com/documentation/threads/posts#step-1-create-a-threads-media-container). Make sure to include the following parameter with your API request:

* `alt_text` — (For images and videos only.) The accessibility text label or description for an image or video in a Threads post.

### Example request

```bash
curl -i -X POST \
  -d &quot;media_type=IMAGE&quot; \
  --data-urlencode &quot;image_url=https://www.example.com/images/bronz-fonz.jpg&quot; \
  --data-urlencode &quot;text=BronzFonz&quot; \
  --data-urlencode &quot;alt_text=Photograph of Bronze Fonz Statue&quot; \
  -d &quot;access_token=&lt;ACCESS_TOKEN&gt;&quot; \
  &quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/threads&quot;
```

### Example response

```json
&#123;
  &quot;id&quot;: &quot;1234567&quot; // Threads Media Container ID
&#125;
```

The request above creates a Threads media container that, [once published](https://developers.facebook.com/documentation/threads/posts#step-2-publish-the-threads-media-container), adds a custom accessibility label to your media.

## Media retrieval

The value for alt text can be retrieved when making a request to the `GET /threads` or `GET /&#123;threads-media-id&#125;` endpoint to retrieve media object(s). Make sure to include the following field with your API request:

* `alt_text` — The accessibility text label or description for an image or video in a Threads post.

### Example request

```bash
curl -s -X GET \
  &quot;https://graph.threads.com/v1.0/&lt;THREADS_MEDIA_ID&gt;?fields=id,alt_text&amp;access_token=&lt;ACCESS_TOKEN&gt;&quot;
```

### Example response

```json
&#123;
  &quot;id&quot;: &quot;12312312312123&quot;,
  &quot;alt_text&quot;: &quot;Photograph of Bronze Fonz Statue&quot;
&#125;
```


---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
