# Quote posts



You can use the Threads API to quote another post.

## Permissions

Publishing quote posts requires the following permissions:

* `threads_basic` — Required for making any calls to all Threads API endpoints.
* `threads_content_publish` — Required for Threads publishing endpoints only.

If your app has not been approved for advanced access for the `threads_content_publish` permission, you can only post on behalf of [Threads testers](https://developers.facebook.com/documentation/threads/get-started#threads-testers) on your app. After your app is published and approved, you can post on behalf of any Threads user who grants your app the permission.

## Publishing

To quote a post when you [create a media container](https://developers.facebook.com/documentation/threads/posts#step-1-create-a-threads-media-container) with `POST /threads`, set `quote_post_id` to the ID of the post you want to quote.

For a text post, you can alternatively quote a post by setting `link_attachment` to the post’s permalink or share link.

If you set both `quote_post_id` and `link_attachment`, `quote_post_id` takes precedence over a Threads post link. The request fails if the post you want to quote doesn’t exist or you can’t quote it.

### Example request

```bash
curl -i -X POST \
  &quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/threads?media_type=IMAGE&amp;image_url=https://www.example.com/images/bronz-fonz.jpg&amp;text=BronzFonz&amp;access_token=&lt;ACCESS_TOKEN&gt;&quot; \
  -d quote_post_id=&quot;1234567&quot;
```

### Example response

```json
&#123;
  &quot;id&quot;: &quot;1234567&quot; // Threads Media Container ID
&#125;
```

The request above creates a Threads media container that, once [published](https://developers.facebook.com/documentation/threads/posts#step-2-publish-the-threads-media-container), has a quote reference to the specified post.

## Media retrieval

All quote posts are labeled accordingly when retrieved. Make a request to the `GET /threads` or `GET /&#123;threads-media-id&#125;` endpoint to [retrieve media object(s)](https://developers.facebook.com/documentation/threads/retrieve-and-discover-posts/retrieve-posts). Make sure to include the following fields with your API request:

* `is_quote_post` — A Boolean field indicating whether a post is a quote post.
* `quoted_post` — Media ID of the post that was quoted.

### Example request

```bash
curl -s -X GET \
  &quot;https://graph.threads.com/v1.0/&lt;THREADS_MEDIA_ID&gt;?fields=id,is_quote_post,quoted_post&amp;access_token=&lt;ACCESS_TOKEN&gt;&quot;
```

### Example response

```json
&#123;
  &quot;id&quot;: &quot;12312312312123&quot;,
  &quot;is_quote_post&quot;: true,
  &quot;quoted_post&quot;: &#123;
    &quot;id&quot;: &quot;22312312312123&quot;
  &#125;
&#125;
```


---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
