# cringesliterator

Swaps letters for look-alike characters (Latin/Cyrillic ⇄ 升乃匚…) and back.

```js
const { transliterate, identifyLanguage, LANGUAGES } = require("cringesliterator");

transliterate("hello");                  // "卄仨乚乚口"
transliterate("卄仨乚乚口", LANGUAGES.LAT_CRI); // "hello"
identifyLanguage("卄仨乚乚口");           // "LAT_CRI"
```
