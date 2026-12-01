# Create replies



## Permissions

Creating replies requires the following permissions:

* `threads_basic` — Required for making any calls to all Threads API endpoints.
* `threads_content_publish` — Required for Threads publishing endpoints only.
* `threads_manage_replies` — Required for creating replies with the `reply_to_id` parameter.

If your app has not been approved for advanced access for the `threads_content_publish` permission, you can only post on behalf of [Threads testers](https://developers.facebook.com/documentation/threads/get-started#threads-testers) on your app. After your app is published and approved, you can post on behalf of any Threads user who grants your app the permission.

In addition, to reply to a thread, you must meet one of the following requirements:

* You are the owner of the root Threads post.
* Your app has either the `threads_keyword_search` or the `threads_manage_mentions` permission.

## Respond to replies

### Step 1: Create a reply container &#123;#step-1-use-the-reply_to_id-parameter-to-reply-to-a-specific-reply-under-the-root-post&#125;

Use the `reply_to_id` parameter to reply to a specific reply under the root post.

#### Example request

```bash
curl -X POST \
  -F &quot;media_type=&lt;MEDIA_TYPE&gt;&quot; \
  -F &quot;text=&lt;TEXT&gt;&quot; \
  -F &quot;reply_to_id=&lt;THREADS_ID&gt;&quot; \
  -F &quot;access_token=&lt;ACCESS_TOKEN&gt;&quot; \
&quot;https://graph.threads.com/v1.0/me/threads&quot;
```

#### Example response

```json
&#123;
  &quot;id&quot;: &quot;1234567890&quot;
&#125;
```

### Step 2: Publish the reply container &#123;#step-2-use-the-post-threads-user-idthreads_publish-endpoint-to-publish-the-reply-container-id-returned-in-the-previous-step&#125;

Use the `POST /&#123;threads-user-id&#125;/threads_publish` endpoint to publish the reply container ID returned in the previous step. Wait about 30 seconds before publishing to allow the Threads media pipeline to finish processing the upload. See the [media container status endpoint](https://developers.facebook.com/documentation/threads/troubleshooting#publishing-does-not-return-a-media-id) for more details.

#### Parameters

* `creation_id` — Identifier of the Threads media container created from the `/threads` endpoint.

#### Example request

```bash
curl -i -X POST \
  -F &quot;creation_id=&lt;MEDIA_CONTAINER_ID&gt;&quot; \
  -F &quot;access_token=&lt;ACCESS_TOKEN&gt;&quot; \
&quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/threads_publish&quot;
```

#### Example response

```json
&#123;
  &quot;id&quot;: &quot;1234567&quot; // Threads Reply Media ID
&#125;
```


---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
