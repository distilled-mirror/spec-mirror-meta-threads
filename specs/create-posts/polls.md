# Threads poll attachments



You can use the Threads API to create posts with polls.

## Permissions

Publishing posts with polls requires the following permissions:

* `threads_basic` — Required for making any calls to all Threads API endpoints.
* `threads_content_publish` — Required for Threads publishing endpoints only.

If your app has not been approved for advanced access for the `threads_content_publish` permission, you can only post on behalf of [Threads testers](https://developers.facebook.com/documentation/threads/get-started#threads-testers) on your app. After your app is published and approved, you can post on behalf of any Threads user who grants your app the permission.

## Limitations

* You can attach polls only to text-only posts.

## Create a post with a poll

You can attach a poll when making a request to the `POST /threads` endpoint to create a media object. Include the following parameter in your request:

* `poll_attachment` — A JSON object containing the options for the poll.

The `poll_attachment` object must be of the form:

```json
&#123;
  &quot;option_a&quot;: &quot;first option&quot;,
  &quot;option_b&quot;: &quot;second option&quot;,
  &quot;option_c&quot;: &quot;third option&quot;, // Optional
  &quot;option_d&quot;: &quot;fourth option&quot; // Optional
&#125;
```

The `poll_attachment` object must contain at least 2 options and no more than 4 options. Each option must be between 1 and 25 characters long.

### Example request

```bash
curl -i -X POST \
&quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/threads?media_type=TEXT&amp;text=MyText&amp;access_token=&lt;ACCESS_TOKEN&gt;&quot; \
-d poll_attachment=&#039;&#123;&quot;option_a&quot;:&quot;first option&quot;, &quot;option_b&quot;:&quot;second option&quot;&#125;&#039;
```

### Example response

```json
&#123;
  &quot;id&quot;: &quot;1234567&quot; // Threads Media Container ID
&#125;
```

The request above creates a Threads media container. After you [publish](https://developers.facebook.com/documentation/threads/posts#step-2-publish-the-threads-media-container) it, the post contains a poll attachment with the provided options.

## Media retrieval

Make a request to the `GET /threads` or `GET /&#123;threads-media-id&#125;` endpoint to retrieve media objects. Make sure to include the following field with your API request:

* `poll_attachment` — The poll attachment for the post.

### Example request

```bash
curl -i -G \
&quot;https://graph.threads.com/v1.0/&lt;THREADS_MEDIA_ID&gt;?access_token=&lt;ACCESS_TOKEN&gt;&quot; \
-d &quot;fields=id,poll_attachment&#123;option_a,option_b,option_c,option_d,option_a_votes_percentage,option_b_votes_percentage,option_c_votes_percentage,option_d_votes_percentage,total_votes,expiration_timestamp&#125;&quot;
```

### Example response

```json
&#123;
  &quot;id&quot;: &quot;1234567&quot;, // Threads Media ID
  &quot;poll_attachment&quot;: &#123;
    &quot;option_a&quot;: &quot;first option&quot;,
    &quot;option_b&quot;: &quot;second option&quot;,
    &quot;option_c&quot;: &quot;third option&quot;,
    &quot;option_d&quot;: &quot;fourth option&quot;,
    &quot;option_a_votes_percentage&quot;: 0.10, // Percentage of votes for first option
    &quot;option_b_votes_percentage&quot;: 0.20,
    &quot;option_c_votes_percentage&quot;: 0.15,
    &quot;option_d_votes_percentage&quot;: 0.55,
    &quot;total_votes&quot;: 100,
    &quot;expiration_timestamp&quot;: &quot;2025-01-01T23:00:00+0000&quot; // Time when the poll expires
  &#125;
&#125;
```

**Note:** The API returns the fields for option C and option D only when they are available for the poll being retrieved.


---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
