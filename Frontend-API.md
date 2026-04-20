



## Template Variable Reference

### WebsiteVisual (global scope)
| Key            | Type   | Description                        |
|----------------|--------|------------------------------------|
| website_title  | string | The title of the website           |
| page           | Page   | The current page object            |
| article        | Article| The current article (if any)       |

### PageVisual (page scope)
| Key              | Type   | Description                        |
|------------------|--------|------------------------------------|
| title            | string | The title of the page              |
| description      | string | The meta/SEO description           |
| seoTitle         | string | The SEO title (was h1)             |
| url              | string | The URL of the page                |
| is_homepage      | bool   | True if this is the homepage       |
| navigation_title | string | The navigation title               |
| children         | array  | List of child pages                |

#### TextElementFrontendVisual (text_element scope)
| Key          | Type   | Description                |
|--------------|--------|----------------------------|
| title        | string | The element's title        |
| text         | string | The element's text (HTML)  |
| text_wysiwyg | string | Raw WYSIWYG content        |

#### ImageElementFrontendVisual (image_element scope)
| Key           | Type   | Description                  |
|---------------|--------|------------------------------|
| title         | string | The element's title          |
| img_title     | string | Image title                  |
| img_alt_text  | string | Image alt text               |
| img_location  | string | Image file location          |
| align         | string | Alignment (left/center/right)|
| width         | int    | Image width                  |
| height        | int    | Image height                 |
| image_url     | string | Full image URL               |
| image_url_mobile | string | Mobile image URL           |
| extension     | string | File extension               |
| link.open_tag | string | Opening <a> tag if linked    |
| link.close_tag| string | Closing </a> tag if linked   |

### ArticleVisual (article scope)
| Key            | Type   | Description                        |
|----------------|--------|------------------------------------|
| title          | string | The title of the article           |
| description    | string | The meta/SEO description           |
| seoTitle       | string | The SEO title (was h1)             |
| url            | string | The URL of the article             |

### FormFrontendVisual (form scope)
| Key           | Type   | Description                  |
|---------------|--------|------------------------------|
| webform_id    | int    | The webform's ID             |
| captcha_key   | string | Captcha key (if enabled)     |
| title         | string | Webform title                |
| form_html     | string | Rendered form HTML           |
| is_submitted  | bool   | True if form was submitted   |
| has_captcha_error | bool | Captcha error present      |

#### FormItemVisual/FormFieldVisual (webform_textfield/webform_textarea/webform_dropdown/webform_button scope)
| Key           | Type   | Description                  |
|---------------|--------|------------------------------|
| label         | string | Field label                  |
| name          | string | Field name                   |
| value         | mixed  | Field value                  |
| has_error     | bool   | Field has error              |
| mandatory     | bool   | Field is mandatory           |
| form_item_html| string | Rendered item HTML           |
| form_field_html| string| Rendered field HTML          |


