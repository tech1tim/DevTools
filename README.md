# DevTools

A classic, responsive collection of browser-based developer utilities. No AI features, account requirement, or backend processing.

## Current tools

The site currently includes **99 tools**:

- **Code:** JSON formatter/minifier, regex tester and escaper, XML text escaper, SQL string escaper
- **Text:** text counter, case converters, slug generator, reverser, duplicate-line remover, line sorter, line numberer, word-frequency counter
- **Encoding:** Base64, URL, HTML entity encoder/decoder, JSON string escaper
- **Data:** CSV to JSON, JSON to CSV, XML validation/formatting, XML to JSON, JSON key sorting/diff, TSV to JSON, JSON array splitting, JSON date converter, basic YAML/JSON and TOML/JSON converters
- **Web:** query-string parser and builder, basic Markdown-to-HTML and HTML-to-Markdown converters, HTTP request snippet builder, HTTP status reference, URL parser, basic User-Agent hint parser, HTTP header analyzer, HTML meta and Open Graph tag generators, robots.txt and XML sitemap generators
- **Generators:** UUID v4 generator
- **Converters:** HEX/RGB/HSL color converter, temperature and bytes converters, scientific calculator, percentage and fraction calculators, number-base and binary converters, Roman numerals, angle, length, mass, area, volume and speed converters
- **Security:** SHA-1, SHA-256, SHA-384 and SHA-512 hash generator, JWT decoder (no signature verification), unsigned JWT claims preview, HTTP Basic Authorization header generator
- **Validation:** email syntax, URL, IPv4, UUID, Luhn checksum, ISBN, MAC address, SemVer, port
- **Date & Time:** Unix timestamp converter/generator, leap-year checker, date difference and date addition calculators, time zone converter and basic cron field explainer
- **HTML tools:** tag counter, link extractor, image extractor, heading outline and HTML-to-text
- **CSS tools:** color extractor, selector counter, declaration counter and custom-property extractor
- **JavaScript:** identifier syntax checker
- **Additional utilities:** HTML attribute escaper, px/rem converter, JSON Pointer lookup and JSON depth analyzer

The scientific calculator uses a restricted arithmetic parser (not JavaScript evaluation). The measurement converters use standard unit factors; US volume units are explicitly labeled.\n\nThe YAML and TOML converters intentionally support only basic scalar formats; they are not full standards-compliant parsers. The cron tool explains five-field expressions but does not calculate future run times. Markdown converters support a limited subset of syntax.\n\nAll listed tools execute in the browser. Validators check syntax or checksums only where applicable; they do not verify remote services, accounts, or real-world ownership. The HTTP request builder only generates sample code and does not send requests. JWT decoding does not verify signatures; the claims builder creates an unsigned preview only. Basic Auth is reversible encoding, not encryption, and should be used only over HTTPS. User-Agent parsing is heuristic.

## Run locally

No build step or package installation is required.

1. Clone this repository.
2. Open `index.html` in a modern browser, or serve the folder with a static HTTP server.
3. Use localhost or HTTPS for browser APIs such as Web Crypto and clipboard.

## Deploy with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/(root)`, then save.
4. Wait for GitHub Pages to finish publishing.

## Privacy

Tool inputs are processed locally in the browser. Favorites and theme preference are stored in local browser storage.

## License

MIT. See [LICENSE](LICENSE).
