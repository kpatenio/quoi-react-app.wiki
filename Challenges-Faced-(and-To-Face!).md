## Cross-Origin Resource Sharing (CORS)
Back when QUOI was intended to be a Chrome extension, the plan was to make QUOI parse through an English-French dictionary site and read it's HTML. The concept of [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS), to me at the time, was completely unheard of. It was then when I made that discovery that I decided to rely on an API.

In the context of using Flask and React, CORS warnings were still encountered. Fortunately, `flask-CORS` allows the Flask backend and React frontend to communicate with each other.

## APIs
I hoped to use Google Cloud Platform's translation API, but there was a required fee during the initial stages of QUOI. Alternatives needed to be considered, and I found the [Collins Dictionary API](https://www.collinsdictionary.com/api/) to be the best option. As of August 16, 2019, it appears that GCP [no longer has a required fee](https://cloud.google.com/translate/pricing) for its translation services, assuming that there is low usage. At the moment, QUOI will only use the Collins API - GCP translate or other APIs may be considered in future releases.

### Other APIs discovered:
- [Glosbe](https://glosbe.com/a-api) -- could not get API key. However, it might be possible to use without it.
- [Yandex API](https://tech.yandex.com/translate/) -- unsure. Translation and dictionary APIs available.
- [Pons](https://en.pons.com/p/online-dictionary/developers/api)
- [FreeDict](https://github.com/freedict/fd-dictionaries/wiki/FreeDict-API)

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

Other ideas in mind:
- user accounts (requires a db)
- toggle dictionaries (if additional APIs used)
- translation (if GCP used)

## Other Languages
Currently, I only have a French-English version in mind. However, if I have the time, I may consider supporting additional languages.