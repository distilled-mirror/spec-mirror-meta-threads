# oEmbed



The Threads oEmbed endpoint allows you to embed a public Threads post or profile in external websites and apps. See [Embed a Threads post](https://developers.facebook.com/documentation/threads/tools-and-resources/embed-a-threads-post) for more information.

## `GET /oembed?url=...`

Retrieve the embed HTML code snippet and metadata of a post or profile.

### Parameters

| Name | Description |
| --- | --- |
| `url`&lt;br&gt;&lt;br&gt;URL string | **Required.**  &lt;br&gt;URL of the Threads post or profile to embed. For posts, you can use a permalink or a share link that points to a public, embeddable post.&lt;br&gt;&lt;br&gt;**Accepted formats:**&lt;br&gt;&lt;br&gt;* `https://www.threads.com/&#064;&#123;username&#125;/post/&#123;media-shortcode&#125;`&lt;br&gt;* `https://www.threads.com/t/&#123;media-shortcode&#125;`&lt;br&gt;* `https://www.threads.com/share/&#123;share-code&#125;` (post share link)&lt;br&gt;* `https://www.threads.com/&#064;&#123;username&#125;`&lt;br&gt;&lt;br&gt;**Examples:**&lt;br&gt;&lt;br&gt;* https://www.threads.com/&#064;meta/post/DDzbnVKx57R&lt;br&gt;* https://www.threads.com/t/DDzbnVKx57R&lt;br&gt;* https://www.threads.com/share/NTMbbBtgS&lt;br&gt;* https://www.threads.com/&#064;meta |
| `maxwidth`&lt;br&gt;&lt;br&gt;int | **Optional.**  &lt;br&gt;Maximum width of returned media. Must be between 320 and 658 pixels.  &lt;br&gt;**Note:** The `maxheight` parameter is not supported because the embed code is responsive and its height varies depending on its width. |
| `theme`&lt;br&gt;&lt;br&gt;string | **Optional.**  &lt;br&gt;Display mode for the embed. Accepted values:&lt;br&gt;&lt;br&gt;* `light`: Always use light mode. This is the default if you omit `theme`.&lt;br&gt;* `dark`: Always use dark mode.&lt;br&gt;* `auto`: Automatically use light or dark mode based on the viewer&#039;s preferred appearance settings. |

### Fields

| Name | Description |
| --- | --- |
| `html`&lt;br&gt;&lt;br&gt;string | The HTML used to display the post or profile. |
| `provider_name`&lt;br&gt;&lt;br&gt;string | Name of the provider (Threads). |
| `provider_url`&lt;br&gt;&lt;br&gt;URL string | URL of the provider ([https://www.threads.com/](https://www.threads.com/)). |
| `type`&lt;br&gt;&lt;br&gt;string | The oEmbed resource type. See [https://oembed.com/](https://oembed.com/). |
| `version`&lt;br&gt;&lt;br&gt;string | Always `1.0`. See [https://oembed.com/](https://oembed.com/). |
| `width`&lt;br&gt;&lt;br&gt;int | The width in pixels required to display the HTML. |



---

Full documentation index for this product: https://developers.facebook.com/documentation/threads/llms.txt
