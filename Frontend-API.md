
# Frontend Visuals API & Template Manual

This document serves as a comprehensive guide and template for developing frontend visuals in the Obcato CMS. It covers:
- The base class API and conventions
- Data assignment and template exposure
- Visual and element structure
- Template variable conventions
- Best practices and examples

---

## 1. Visual Class Structure

All frontend visuals extend from `FrontendVisual` or `ElementFrontendVisual` (for element visuals). The main responsibilities are:
- Assigning data to templates (via `$this->assign()` or `$data[...]`)
- Defining the template file (via `getTemplateFilename()`)
- Loading and preparing data (via `loadVisual()` or `loadElement()`)

### Example: PageVisual
```php
class PageVisual extends FrontendVisual {
	public function getTemplateFilename(): string { ... }
	public function loadVisual(?array &$data): void {
		$this->assign('title', $this->page->getTitle());
		// ...
	}
}
```

### Example: TextElementFrontendVisual
```php
class TextElementFrontendVisual extends ElementFrontendVisual {
	public function loadElement(array &$data): void {
		$data['title'] = $this->toHtml($this->getElement()->getTitle());
		$data['text'] = $this->toHtml($this->getElement()->getText());
	}
}
```

---

## 2. Data Assignment & Template Exposure

### Methods
- `$this->assign($key, $value)`: Assigns a variable to the template scope.
- `$this->assignGlobal($key, $value)`: Assigns a variable globally (available in all templates).
- `$data[$key] = $value`: Used in element visuals for direct assignment.

### Template Variables
Variables assigned via `assign`/`assignGlobal` or `$data[...]` are available in the corresponding Smarty-like template as `{$key}`.

---

## 3. Template Variable Reference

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

## 4. Element Visuals

Element visuals extend `ElementFrontendVisual` and implement `loadElement(array &$data)`.

### Example: TextElementFrontendVisual
| Key      | Type   | Description                |
|----------|--------|----------------------------|
| title    | string | The element's title        |
| text     | string | The element's text (HTML)  |
| text_wysiwyg | string | Raw WYSIWYG content   |

### Example: ImageElementFrontendVisual
| Key         | Type   | Description                  |
|-------------|--------|------------------------------|
| title       | string | The element's title          |
| img_title   | string | Image title                  |
| img_alt_text| string | Image alt text               |
| img_location| string | Image file location          |
| align       | string | Alignment (left/center/right)|
| width       | int    | Image width                  |
| height      | int    | Image height                 |
| image_url   | string | Full image URL               |
| image_url_mobile | string | Mobile image URL         |
| extension   | string | File extension               |
| link.open_tag | string | Opening <a> tag if linked |
| link.close_tag| string | Closing </a> tag if linked |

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

## 6. Best Practices

- Always use `assign`/`assignGlobal` for template variables in visuals.
- Use `toHtml()` for escaping user content.
- Keep template variable names consistent and descriptive.
- Document all variables exposed to templates in the visual class docblock or here.
- Use `loadVisual()` for main visuals, `loadElement()` for element visuals.
- Prefer `$data[...]` for element visuals, `assign` for main visuals.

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

## 8. Adding a New Visual

1. Extend `FrontendVisual` or `ElementFrontendVisual`.
2. Implement `getTemplateFilename()` and `loadVisual()`/`loadElement()`.
3. Assign all variables needed by the template.
4. Document the variables in this file.
5. Create the corresponding template file in `/frontend/templates/`.

---

## 9. Reference: Visual Class List

See `/src/frontend/` for all available visuals:
- WebsiteVisual
- PageVisual
- ArticleVisual
- BlockVisual
- ElementFrontendVisual (base)
- TextElementFrontendVisual
- ImageElementFrontendVisual
- ListElementFrontendVisual
- FormFrontendVisual
- FormItemVisual
- FormFieldVisual
- FormTextfieldVisual
- FormTextAreaVisual
...and more.

---

For further details, see the source code in `/src/frontend/`.
