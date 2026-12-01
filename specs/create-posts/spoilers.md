# Spoilers



You can create posts with spoilers using the Threads API. Spoilers can be added to text in a post or can be used with media types like images and videos.

This document covers:

* [Text and media spoilers](#text-and-media-spoilers)
* [Single Threads posts with spoilers](#single-threads-posts)
* [Carousel posts with spoilers](#threads-carousel-posts)

## Permissions

Publishing posts with spoilers requires the following permissions:

* `threads_basic` — Required for making any calls to all Threads API endpoints.
* `threads_content_publish` — Required for Threads publishing endpoints only.

If your app has not been approved for advanced access for the `threads_content_publish` permission, you can only post on behalf of [Threads testers](https://developers.facebook.com/documentation/threads/get-started#threads-testers) on your app. After your app is published and approved, you can post on behalf of any Threads user who grants your app the permission.

### Limitations

* Media spoilers only work with a `media_type` of `IMAGE`, `VIDEO`, or `CAROUSEL`.
* The maximum number of text spoiler entities per post is limited to 10.

## Text and media spoilers

### Create a spoiler within a text field

To create a text post with a spoiler, use the `text_entities` parameter. This parameter takes a list of `entity_type`, `offset`, and `length` values. Each entry represents part of the text post where the API applies the spoiler.

#### Parameters

| Name | Description |
| --- | --- |
| `entity_type`&lt;br&gt;&lt;br&gt;string | Indicates the kind of `entity_type`.&lt;br&gt;&lt;br&gt;**Values:** `SPOILER`, `spoiler` |
| `offset`&lt;br&gt;&lt;br&gt;int | The starting position of the spoiler.&lt;br&gt;&lt;br&gt;**Values:** Whole numbers, such as 0 and 7. |
| `length`&lt;br&gt;&lt;br&gt;int | The length of the spoiler text starting from the `offset` position.&lt;br&gt;&lt;br&gt;**Values:** Positive whole numbers, such as 1 and 2. |

### Create a media spoiler

To create a post with spoilers for media objects such as an image or video, use the `is_spoiler_media` parameter.

#### Parameters

| Name | Description |
| --- | --- |
| `is_spoiler_media`&lt;br&gt;&lt;br&gt;Boolean | Whether the media should be a spoiler.&lt;br&gt;&lt;br&gt;**Values:** `true`, `false` |

## Single Threads posts

### Step 1: Create a Threads media container

Spoilers for single Threads posts need to be provided during the [Threads media container creation phase](https://developers.facebook.com/documentation/threads/posts#step-1-create-a-threads-media-container).

* If a spoiler needs to be added in the text field of the post, use the `text_entities` parameter.
* If a spoiler needs to be added to the media object in the post, use the `is_spoiler_media` parameter.
* If a spoiler needs to be added to the text and media objects in the post, use both the `text_entities` and `is_spoiler_media` parameters.

#### Example requests

##### Spoiler only in the text field

```bash
curl -i -X POST \
  -d &quot;access_token=&lt;ACCESS_TOKEN&gt;&quot; \
  -d &quot;media_type=TEXT&quot; \
  --data-urlencode &quot;text=&lt;TEXT&gt;&quot; \
  -d &#039;text_entities=[
    &#123;
      &quot;entity_type&quot;: &quot;SPOILER&quot;,
      &quot;offset&quot;: 0,
      &quot;length&quot;: 2
    &#125;,
    &#123;
      &quot;entity_type&quot;: &quot;SPOILER&quot;,
      &quot;offset&quot;: 2,
      &quot;length&quot;: 7
    &#125;
  ]&#039; \
&quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/threads&quot;
```

##### Spoiler only for a media object (image/video)

```bash
curl -i -X POST \
  -d &quot;access_token=&lt;ACCESS_TOKEN&gt;&quot; \
  -d &quot;media_type=IMAGE&quot; \
  --data-urlencode &quot;image_url=&lt;IMAGE_URL&gt;&quot; \
  --data-urlencode &quot;text=&lt;TEXT&gt;&quot; \
  -d &quot;is_spoiler_media=true&quot; \
&quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/threads&quot;
```

##### Spoiler for both text and a media object (image/video)

```bash
curl -i -X POST \
  -d &quot;access_token=&lt;ACCESS_TOKEN&gt;&quot; \
  -d &quot;media_type=IMAGE&quot; \
  --data-urlencode &quot;image_url=&lt;IMAGE_URL&gt;&quot; \
  --data-urlencode &quot;text=&lt;TEXT&gt;&quot; \
  -d &quot;is_spoiler_media=true&quot; \
  -d &#039;text_entities=[
    &#123;
      &quot;entity_type&quot;: &quot;SPOILER&quot;,
      &quot;offset&quot;: 0,
      &quot;length&quot;: 2
    &#125;,
    &#123;
      &quot;entity_type&quot;: &quot;SPOILER&quot;,
      &quot;offset&quot;: 2,
      &quot;length&quot;: 7
    &#125;
  ]&#039; \
&quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/threads&quot;
```

#### Response

If the API call is successful, the Threads media container ID is returned.

### Step 2: Publish the Threads media container

You can now [publish](https://developers.facebook.com/documentation/threads/posts#step-2-publish-the-threads-media-container) using the returned Threads media container ID to create your single Threads post with spoilers.

## Threads carousel posts

### Step 1: Create a Threads media container

[Create a Threads media container](https://developers.facebook.com/documentation/threads/posts#step-1-create-a-media-container) for each of the items to be included in the carousel.

### Step 2: Create the carousel container

Spoilers for Threads carousel posts need to be provided during the [carousel container creation phase](https://developers.facebook.com/documentation/threads/posts#step-2-create-a-carousel-container).

* If a spoiler needs to be added in the text field of the post, use the `text_entities` parameter.
* If a spoiler needs to be added to the media object in the post, use the `is_spoiler_media` parameter.
* If a spoiler needs to be added to the text and media objects in the post, use both the `text_entities` and `is_spoiler_media` parameters.

*Note:* If `is_spoiler_media` is set to `true`, all attached media, such as images and videos, are marked as spoilers.

#### Example requests

##### Spoiler only in the text field

```bash
curl -i -X POST \
  -d &quot;access_token=&lt;ACCESS_TOKEN&gt;&quot; \
  -d &quot;media_type=CAROUSEL&quot; \
  -d &quot;children=&lt;MEDIA_ID_1&gt;,&lt;MEDIA_ID_2&gt;,&lt;MEDIA_ID_3&gt;&quot; \
  --data-urlencode &quot;text=&lt;TEXT&gt;&quot; \
  -d &#039;text_entities=[
    &#123;
      &quot;entity_type&quot;: &quot;SPOILER&quot;,
      &quot;text&quot;: &quot;spoiler&quot;,
      &quot;offset&quot;: 0,
      &quot;length&quot;: 2
    &#125;,
    &#123;
      &quot;entity_type&quot;: &quot;SPOILER&quot;,
      &quot;text&quot;: &quot;spoiler&quot;,
      &quot;offset&quot;: 2,
      &quot;length&quot;: 7
    &#125;
  ]&#039; \
&quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/threads&quot;
```

##### Spoiler only for a media object (image/video)

```bash
curl -i -X POST \
  -d &quot;access_token=&lt;ACCESS_TOKEN&gt;&quot; \
  -d &quot;media_type=CAROUSEL&quot; \
  -d &quot;children=&lt;MEDIA_ID_1&gt;,&lt;MEDIA_ID_2&gt;,&lt;MEDIA_ID_3&gt;&quot; \
  -d &quot;is_spoiler_media=true&quot; \
&quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/threads&quot;
```

##### Spoiler for both text and a media object (image/video)

```bash
curl -i -X POST \
  -d &quot;access_token=&lt;ACCESS_TOKEN&gt;&quot; \
  -d &quot;media_type=CAROUSEL&quot; \
  -d &quot;children=&lt;MEDIA_ID_1&gt;,&lt;MEDIA_ID_2&gt;,&lt;MEDIA_ID_3&gt;&quot; \
  --data-urlencode &quot;text=&lt;TEXT&gt;&quot; \
  -d &quot;is_spoiler_media=true&quot; \
  -d &#039;text_entities=[
    &#123;
      &quot;entity_type&quot;: &quot;SPOILER&quot;,
      &quot;text&quot;: &quot;spoiler&quot;,
      &quot;offset&quot;: 0,
      &quot;length&quot;: 2
    &#125;,
    &#123;
      &quot;entity_type&quot;: &quot;SPOILER&quot;,
      &quot;text&quot;: &quot;spoiler&quot;,
      &quot;offset&quot;: 2,
      &quot;length&quot;: 7
    &#125;
  ]&#039; \
&quot;https://graph.threads.com/v1.0/&lt;THREADS_USER_ID&gt;/threads&quot;
```

#### Response

If the API call is successful, the Threads media container ID is returned.

### Step 3: Publish the Threads media container

You can now [publish](https://developers.facebook.com/documentation/threads/posts#step-3-publish-the-carousel-container) using the returned Threads media container ID to create your Threads carousel post with spoilers.

## Learn more

* [Posts](https://developers.facebook.com/documentation/threads/posts)
* [Retrieve user posts](https://developers.facebook.com/documentation/threads/retrieve-and-discover-posts/retrieve-posts)


---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
