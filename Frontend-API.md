



## Template Variable Reference


## Note

The page template is the highest-level template. All variables are accessed via their parent object, e.g. `page.title`, `page.children`, `article.title`, etc. There is no separate website template.


### PageVisual (page scope)
| Key                   | Type   | Description                        |
|-----------------------|--------|------------------------------------|
| page.title            | string | The title of the page              |
| page.description      | string | The meta/SEO description           |
| page.seoTitle         | string | The SEO title (was h1)             |
| page.url              | string | The URL of the page                |
| page.is_homepage      | bool   | True if this is the homepage       |
| page.navigation_title | string | The navigation title               |
| page.children         | array  | List of child pages (see below)    |

Each item in `page.children`:
| Key                   | Type   | Description                        |
|-----------------------|--------|------------------------------------|
| id                    | string | The ID of the child page           |
| title                 | string | The title of the child page        |
| url                   | string | The URL of the child page          |
| navigation_title      | string | The navigation title               |
| is_current_page       | bool   | True if this is the current page   |
| is_homepage           | bool   | True if this is the homepage       |



#### TextElementFrontendVisual (text_element scope)
| Key                | Type   | Description                |
|--------------------|--------|----------------------------|
| element.title      | string | The element's title        |
| element.text       | string | The element's text (HTML)  |
| element.text_wysiwyg | string | Raw WYSIWYG content      |

#### PhotoAlbumElementFrontendVisual (photo_album_element scope)
| Key    | Type   | Description                |
|--------|--------|----------------------------|
| title  | string | The album's title          |
| images | array  | List of images (see below) |

Each item in `images`:
| Key         | Type   | Description                  |
|-------------|--------|------------------------------|
| id          | int    | Image ID                     |
| title       | string | Image title                  |
| alt_text    | string | Image alt text               |
| location    | string | Image file location          |
| url         | string | Full image URL               |
| url_mobile  | string | Mobile image URL             |
| width       | int    | Image width                  |
| height      | int    | Image height                 |

#### ImageElementFrontendVisual (image_element scope)
| Key           | Type   | Description                  |
|---------------|--------|------------------------------|
| element.title         | string | The element's title          |
| element.img_title     | string | Image title                  |
| element.img_alt_text  | string | Image alt text               |
| element.img_location  | string | Image file location          |
| element.align         | string | Alignment (left/center/right)|
| element.width         | int    | Image width                  |
| element.height        | int    | Image height                 |
| element.image_url     | string | Full image URL               |
| element.image_url_mobile | string | Mobile image URL           |
| element.extension     | string | File extension               |
| element.link.open_tag | string | Opening <a> tag if linked    |
| element.link.close_tag| string | Closing </a> tag if linked   |

### ArticleVisual (article scope)
| Key            | Type   | Description                        |
|----------------|--------|------------------------------------|
| article.title          | string | The title of the article           |
| article.description    | string | The meta/SEO description           |
| article.seoTitle       | string | The SEO title (was h1)             |
| article.url            | string | The URL of the article             |

### FormFrontendVisual (form scope)
| Key           | Type   | Description                  |
|---------------|--------|------------------------------|
| form.webform_id    | int    | The webform's ID             |
| form.captcha_key   | string | Captcha key (if enabled)     |
| form.title         | string | Webform title                |
| form.form_html     | string | Rendered form HTML           |
| form.is_submitted  | bool   | True if form was submitted   |
| form.has_captcha_error | bool | Captcha error present      |

#### FormItemVisual/FormFieldVisual (webform_textfield/webform_textarea/webform_dropdown/webform_button scope)
| Key           | Type   | Description                  |
|---------------|--------|------------------------------|
| field.label         | string | Field label                  |
| field.name          | string | Field name                   |
| field.value         | mixed  | Field value                  |
| field.has_error     | bool   | Field has error              |
| field.mandatory     | bool   | Field is mandatory           |
| field.form_item_html| string | Rendered item HTML           |
| field.form_field_html| string| Rendered field HTML          |


