# Page

| Key      | Type | Description | 
| -------- | ------- | -------|
| website_title | string | The title of the website that is configured in the _Settings_ module. |
| title | string | The title of this page. |
| page | dictionary | The current page |
| page.id | string | The ID of the current page |
| page.title | string | The title of this page |
| page.is_current_page | boolean | Returns _true_ if it is the currently rendered page, _false_ if it's not |
| page.url | string | The URL of the current page |
| page.keywords | array(string) | List of keywords that are filled in for this page. To be put in the `<meta name="keywords"/>` property.|  
| crumb_path | dictionary | List of parents for this page. For articles, this includes the parent article. |