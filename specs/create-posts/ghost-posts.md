# Ghost posts



You can create ghost posts using the Threads API. Ghost posts allow you to create text posts that are automatically archived after 24 hours.

## Permissions

Publishing ghost posts requires the following permissions:

* `threads_basic` — Required for making any calls to all Threads API endpoints.
* `threads_content_publish` — Required for Threads publishing endpoints only.

If your app has not been approved for advanced access for the `threads_content_publish` permission, you can only post on behalf of [Threads testers](https://developers.facebook.com/documentation/threads/get-started#threads-testers) on your app. After your app is published and approved, you can post on behalf of any Threads user who grants your app the permission.

## Limitations

* Ghost posts are text-only posts.
* You cannot reply to any post with a ghost post.
* The only feature supported with ghost posts is [text spoilers](https://developers.facebook.com/documentation/threads/create-posts/spoilers).

## Create a ghost post

### Step 1: Create a media container

Use the `POST /&#123;threads-user-id&#125;/threads` endpoint to create a media container with the `is_ghost_post` parameter.

#### Example request

```bash
curl -i -X POST \
  -d &quot;media_type=TEXT&quot; \
  --data-urlencode &quot;text=&lt;TEXT&gt;&quot; \
  -d &quot;access_token=&lt;ACCESS_TOKEN&gt;&quot; \
  -d &quot;is_ghost_post=true&quot; \
&quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/threads&quot;
```

#### Example response

```json
&#123;
  &quot;id&quot;: &quot;&lt;MEDIA_CONTAINER_ID&gt;&quot;
&#125;
```

The `POST /&#123;threads-user-id&#125;/threads` request creates a Threads media container that, once [published](https://developers.facebook.com/documentation/threads/posts#step-2-publish-the-threads-media-container), creates a ghost post.

### Step 2: Publish the media container

You can [publish](https://developers.facebook.com/documentation/threads/posts#step-2-publish-the-threads-media-container) using the returned Threads media container ID to create your ghost post.

## Learn more

* [Retrieve a list of an app-scoped user&#039;s ghost posts](https://developers.facebook.com/documentation/threads/retrieve-and-discover-posts/retrieve-posts#retrieve-a-list-of-an-app-scoped-user-s-ghost-posts)


---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
