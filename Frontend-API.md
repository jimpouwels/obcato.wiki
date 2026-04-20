

## Template Variable Reference

### WebsiteVisual
| Key            | Type   | Description                        |
|----------------|--------|------------------------------------|
| website_title  | string | The title of the website           |
| page           | Page   | The current page object            |
| article        | Article| The current article (if any)       |

### PageVisual
| Key            | Type   | Description                        |
|----------------|--------|------------------------------------|
| title          | string | The title of the page              |
| description    | string | The meta/SEO description           |
| seoTitle       | string | The SEO title (was h1)             |
| url            | string | The URL of the page                |
| is_homepage    | bool   | True if this is the homepage       |
| navigation_title| string| The navigation title               |
| children       | array  | List of child pages                |

### ArticleVisual
| Key            | Type   | Description                        |
|----------------|--------|------------------------------------|
| title          | string | The title of the article           |
| description    | string | The meta/SEO description           |
| seoTitle       | string | The SEO title (was h1)             |
| url            | string | The URL of the article             |

---


## Element Visuals Variable Reference

### TextElementFrontendVisual
| Key          | Type   | Description                |
|--------------|--------|----------------------------|
| title        | string | The element's title        |
| text         | string | The element's text (HTML)  |
| text_wysiwyg | string | Raw WYSIWYG content        |

### ImageElementFrontendVisual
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

---

## 5. Form Visuals

Form visuals (e.g., `FormFrontendVisual`, `FormItemVisual`, `FormFieldVisual`) expose form and field data to templates.

### Example: FormFrontendVisual
| Key           | Type   | Description                  |
|---------------|--------|------------------------------|
| webform_id    | int    | The webform's ID             |
| captcha_key   | string | Captcha key (if enabled)     |
| title         | string | Webform title                |
| form_html     | string | Rendered form HTML           |
| is_submitted  | bool   | True if form was submitted   |
| has_captcha_error | bool | Captcha error present      |

### Example: FormItemVisual/FormFieldVisual
| Key           | Type   | Description                  |
|---------------|--------|------------------------------|
| label         | string | Field label                  |
| name          | string | Field name                   |
| value         | mixed  | Field value                  |
| has_error     | bool   | Field has error              |
| mandatory     | bool   | Field is mandatory           |
| form_item_html| string | Rendered item HTML           |
| form_field_html| string| Rendered field HTML          |

---


## 7. Template Example

```smarty
{* Example: page.tpl *}
<h1>{$seoTitle|escape}</h1>
<div>{$description|escape}</div>
{foreach $children as $child}
  <a href="{$child.url}">{$child.title}</a>
{/foreach}
```

---


