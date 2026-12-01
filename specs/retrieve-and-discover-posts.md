# Retrieve and discover posts



You can search for posts using the keyword search or retrieve posts and mentions related to a specific user.

## Pagination

Retrieving a user&#039;s posts and mentions supports cursor-based pagination, so the response includes `before` and `after` cursors if the response contains multiple pages of data. Unlike standard cursor-based pagination, however, the response does not include previous or next fields, so you have to use the `before` and `after` cursors to construct previous and next query strings manually to page through the returned data set.

### Example request

```bash
curl -s -X GET \
  &quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/mentions?fields=id,username&amp;access_token=&lt;ACCESS_TOKEN&gt;&quot;
```

### Example response

```json
&#123;
  &quot;data&quot;: [
    &#123;
      &quot;id&quot;: &quot;18038...&quot;,
      &quot;username&quot;: &quot;keldo...&quot;
    &#125;,
    &#123;
      &quot;id&quot;: &quot;17930...&quot;,
      &quot;username&quot;: &quot;ashla...&quot;
    &#125;,
    &#123;
      &quot;id&quot;: &quot;17931...&quot;,
      &quot;username&quot;: &quot;jaypo...&quot;
    &#125;
  ]
&#125;
```

## Next steps

* [Retrieve posts](https://developers.facebook.com/documentation/threads/retrieve-and-discover-posts/retrieve-posts)
* [Mentions](https://developers.facebook.com/documentation/threads/threads-mentions)
* [Keyword search](https://developers.facebook.com/documentation/threads/keyword-search)


---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
