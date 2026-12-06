# Location tagging



You can use the Threads API to search for and tag locations when creating media.

## Permissions

Searching for and tagging locations requires an appropriate access token and permissions. While you are testing, you can generate tokens and grant your app permissions by using the Graph API Explorer.

* `threads_basic` — Required for making any calls to all Threads API endpoints.
* `threads_content_publish` — Required for Threads publishing endpoints only.
* `threads_location_tagging` — Required for making `GET` calls to the location search endpoint and for making `POST` calls to the publishing endpoints with a location tag.

If your app has not been approved for advanced access for the `threads_content_publish` permission, you can only post on behalf of [Threads testers](https://developers.facebook.com/documentation/threads/get-started#threads-testers) on your app. After your app is published and approved, you can post on behalf of any Threads user who grants your app the permission.

## Search

Use [`GET /location_search`](https://developers.facebook.com/documentation/threads/reference/location-search) to find locations by text or coordinates. Provide `q` for a text search or both `latitude` and `longitude` for a coordinate search. You can also combine all three parameters.

**Note:** With standard access to `threads_location_tagging`, the endpoint searches for &quot;Menlo Park&quot; instead of using the submitted query or coordinates. With advanced access, it uses the search parameters you send.

### Example request with query

```bash
curl -i -G \
  &quot;https://graph.threads.com/v1.0/location_search?access_token=&lt;ACCESS_TOKEN&gt;&quot; \
  --data-urlencode &quot;q=some place&quot; \
  -d &quot;fields=id,name,address,city,country,latitude,longitude,postal_code&quot;
```

### Example request with latitude and longitude

```bash
curl -i -G \
  &quot;https://graph.threads.com/v1.0/location_search?access_token=&lt;ACCESS_TOKEN&gt;&quot; \
  -d &quot;latitude=12.3456&quot; \
  -d &quot;longitude=12.3456&quot; \
  -d &quot;fields=id,name,address,city,country,latitude,longitude,postal_code&quot;
```

### Example response

```json
&#123;
  &quot;data&quot;: [
    &#123;
      &quot;id&quot;: &quot;12345&quot;,
      &quot;name&quot;: &quot;Facebook Headquarters&quot;,
      &quot;address&quot;: &quot;1 Hacker Way&quot;,
      &quot;city&quot;: &quot;Menlo Park&quot;,
      &quot;country&quot;: &quot;USA&quot;,
      &quot;latitude&quot;: 37.48375115774628,
      &quot;longitude&quot;: -122.14892131843617,
      &quot;postal_code&quot;: &quot;94025&quot;
    &#125;
  ]
&#125;
```

Location IDs are returned as strings. If you omit `fields`, the response includes `id` and `name` by default. The `location_search` response is not paginated.

## Tagging

You can attach a location tag when making a request to the `POST /threads` endpoint to create a media object. Include the following parameter in your request:

* `location_id` — The ID of the location being tagged.

### Example request

```bash
curl -i -X POST \
  &quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/threads?media_type=TEXT&amp;access_token=&lt;ACCESS_TOKEN&gt;&quot; \
  --data-urlencode &quot;text=&lt;TEXT&gt;&quot; \
  -d location_id=12345
```

### Example response

```json
&#123;
  &quot;id&quot;: &quot;1234567&quot; // Threads Media Container ID
&#125;
```

The request above creates a Threads media container that, once [published](https://developers.facebook.com/documentation/threads/posts#step-2-publish-the-threads-media-container), contains a location tag.

## Media retrieval

Make a request to the `GET /threads` or `GET /&#123;threads-media-id&#125;` endpoint to retrieve media object(s). Make sure to include the following fields with your API request:

* `location_id` — The ID of the location tagged to the media.
* `location` — The location tagged to the media.

### Example request

```bash
curl -i -G \
  &quot;https://graph.threads.com/v1.0/&lt;THREADS_MEDIA_ID&gt;?access_token=&lt;ACCESS_TOKEN&gt;&quot; \
  -d &quot;fields=id,location_id,location&#123;id,address,city,country,name,latitude,longitude,postal_code&#125;&quot;
```

### Example response

```json
&#123;
  &quot;id&quot;: &quot;12345&quot;, // Threads Media ID
  &quot;location_id&quot;: &quot;12345&quot;, // Location Tag ID
  &quot;location&quot;: &#123;
    &quot;data&quot;: [
      &#123;
        // Location Tag Object
        &quot;id&quot;: &quot;12345&quot;,
        &quot;address&quot;: &quot;1 Hacker Way&quot;,
        &quot;name&quot;: &quot;Facebook Headquarters&quot;,
        &quot;city&quot;: &quot;Menlo Park&quot;,
        &quot;country&quot;: &quot;USA&quot;,
        &quot;latitude&quot;: 37.48375115774628,
        &quot;longitude&quot;: -122.14892131843617,
        &quot;postal_code&quot;: &quot;94025&quot;
      &#125;
    ]
  &#125;
&#125;
```

## Location retrieval

Make a request to the [`GET /&#123;location-id&#125;` endpoint](https://developers.facebook.com/documentation/threads/reference/locations) to retrieve a location object.

### Available fields

| Name | Description |
| --- | --- |
| `id` | The location&#039;s ID. |
| `address` | Address of the location. |
| `name` | Name of the location. |
| `city` | City of the location. |
| `country` | Country of the location. |
| `latitude` | Latitude of the location. |
| `longitude` | Longitude of the location. |
| `postal_code` | Postal Code of the location. |

### Example request

```bash
curl -i -G \
  &quot;https://graph.threads.com/v1.0/&lt;THREADS_LOCATION_ID&gt;?access_token=&lt;ACCESS_TOKEN&gt;&quot; \
  -d &quot;fields=id,address,name,city,country,latitude,longitude,postal_code&quot;
```

### Example response

```json
&#123;
  &quot;id&quot;: &quot;12345&quot;,
  &quot;address&quot;: &quot;1 Hacker Way&quot;,
  &quot;name&quot;: &quot;Facebook Headquarters&quot;,
  &quot;city&quot;: &quot;Menlo Park&quot;,
  &quot;country&quot;: &quot;USA&quot;,
  &quot;latitude&quot;: 37.48375115774628,
  &quot;longitude&quot;: -122.14892131843617,
  &quot;postal_code&quot;: &quot;94025&quot;
&#125;
```


---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
