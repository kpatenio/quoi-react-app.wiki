## Cross-Origin Resource Sharing (CORS)
Back when QUOI was intended to be a Chrome extension, the plan was to make QUOI parse through an English-French dictionary site and read its HTML. The concept of [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS), to me at the time, was completely unheard of. It was then when I made that discovery that I decided to rely on an API.

In the context of using Flask and React, CORS warnings were still encountered. Fortunately, `flask-CORS` allows the Flask backend and React frontend to communicate with each other.

## APIs
I hoped to use Google Cloud Platform's translation API, but there was a required fee during the initial stages of QUOI. Alternatives needed to be considered, and I found the [Collins Dictionary API](https://www.collinsdictionary.com/api/) to be the best option. As of August 16, 2019, it appears that GCP [no longer has a required fee](https://cloud.google.com/translate/pricing) for its translation services, assuming that there is low usage. At the moment, QUOI will only use the Collins API - GCP translate or other APIs may be considered in future versions of the app.

### Other APIs discovered:
- [Glosbe](https://glosbe.com/a-api) -- could not get API key. However, it might be possible to use without it.
- [Yandex API](https://tech.yandex.com/translate/) -- unsure. Translation and dictionary APIs available.
- [Pons](https://en.pons.com/p/online-dictionary/developers/api)
- [FreeDict](https://github.com/freedict/fd-dictionaries/wiki/FreeDict-API)

## HTML content safety and styling concerns
The API sends a long string of HTML content to the frontend. To display the content in React, using the DOM attribute `dangerouslySetInnerHTML` is the only known and official way to do so. This attribute isn't always safe to use due to potential exposure to cross-site scripting (XSS); the [official React documentation especially states this](https://reactjs.org/docs/dom-elements.html#dangerouslysetinnerhtml). In addition, the semantic markup of the content, in my opinion, wasn't the best structured - using only `<div>` and `<span>` tags with `id` and `class` selectors.

To address XSS vulnerabilities, I used [DOMPurify](https://github.com/cure53/DOMPurify) to sanitize received content. As for styling, I considered 2 different approaches:
1. Study how the content is structured and attempt to CSS style accordingly using the provided class selectors.
2. Use another library like [html-react-parser](https://www.npmjs.com/package/html-react-parser) to parse through the content and replace tags and/or attributes when needed.

I still haven't decided how to address the issues with styling.

## Overall structure (patterns, classes, etc.)
Currently WIP. Some patterns to consider:
- [MVC](https://www.tutorialspoint.com/design_pattern/mvc_pattern)
- [Proxy](https://refactoring.guru/design-patterns/proxy)
- [Other patterns](https://refactoring.guru/design-patterns/catalog)

## Features
Planned features:
- English-French and French-English toggle
- Search bar
- Recently viewed terms
- Favourites
- Personal notes
- collections
- tags

Other ideas in mind:
- user accounts (requires a db)
- toggle dictionaries (if additional APIs used)
- translation (if GCP used)

## Other Languages
Currently, I only have a French-English version in mind. However, if I have the time, I may consider supporting additional languages.