# Website
| Key      | Type | Description | IsGlobal |
| -------- | ------- | -------| -------|
| page | Page | The current page | yes |
| article | Artilce | The current article | yes |
| website_title | string | The title of the website | yes |

# Page

| Key      | Type | Description | IsGlobal |
| -------- | ------- | -------| -------|
| website_title | string | The title of the website. | |
| title | string | The title of this page. | |
| crumb_path | dictionary | List of parents for this page. For articles, this includes the parent article. | |
| sitewide_pages | arr(dict(sitewide_page)) | The pages that have been configured as sitewide pages | |
| -> sitewide_page.id | int | The ID of the sitewide page | |
| -> sitewide_page.title | string | The title of the sitewide page | |
| -> sitewide_page.url | string | The URL of the sitewide page | |
| page | dict | The current page | |
| -> page.id | string | The ID of the current page | |
| -> page.title | string | The title of this page | |
| -> page.is_current_page | boolean | _true_ if it is the currently rendered page, _false_ if it's not | |
| -> page.is_homepage | boolean | _true_ if the current page is configured as homepage | |
| -> page.navigation_title | string | The navigation title for the current page | |
| -> page.description | string | The page description, or the article description when an article is rendered | |
| -> page.url | string | The URL of the current page | |
| -> page.keywords | array(string) | List of keywords that are filled in for this page. To be put in the `<meta name="keywords"/>` property.| |  
| page.children | array(dict(page)) | List of subpages | |
