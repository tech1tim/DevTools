# DevTools

A classic, responsive collection of browser-based developer utilities. No AI features, account requirement, or backend processing.

## Current tools

The site currently includes **149 tools**:

- **Code:** JSON formatter/minifier, regex tester and escaper, XML text escaper, SQL string escaper, Git command reference, .gitignore generator, conventional commit message builder, Dockerfile starter, JSON-to-TypeScript type generator
- **Text:** text counter, case converters, slug generator, reverser, duplicate-line remover, line sorter, line numberer, word-frequency counter, Markdown table generator, changelog entry builder
- **Encoding:** Base64, URL, HTML entity encoder/decoder, JSON string escaper
- **Data:** CSV to JSON, JSON to CSV, XML validation/formatting, XML to JSON, JSON key sorting/diff, TSV to JSON, JSON array splitting, JSON date converter, basic YAML/JSON and TOML/JSON converters, simple .env key-value parser
- **Web:** query-string parser and builder, basic Markdown-to-HTML and HTML-to-Markdown converters, HTTP request snippet builder, HTTP status reference, URL parser, basic User-Agent hint parser, HTTP header analyzer, HTML meta and Open Graph tag generators, robots.txt and XML sitemap generators
- **Generators:** UUID v4 generator
- **Converters:** HEX/RGB/HSL color converter, temperature and bytes converters, scientific calculator, percentage and fraction calculators, number-base and binary converters, Roman numerals, angle, length, mass, area, volume and speed converters
- **Security:** SHA-1, SHA-256, SHA-384 and SHA-512 hash generator, JWT decoder (no signature verification), unsigned JWT claims preview, HTTP Basic Authorization header generator
- **Validation:** email syntax, URL, IPv4, UUID, Luhn checksum, ISBN, MAC address, basic SemVer comparison, package.json metadata checks, port
- **Date & Time:** Unix timestamp converter/generator, leap-year checker, date difference and date addition calculators, time zone converter and basic cron field explainer
- **HTML tools:** tag counter, link extractor, image extractor, heading outline, HTML-to-text and accessible HTML form generator
- **SVG tools:** SVG shape code generator and basic SVG markup optimizer
- **DevOps and backend helpers:** basic SQL formatter, SQL IN-clause builder, HTTP cache-header builder, CORS response-header builder, starter Content Security Policy builder, Nginx reverse-proxy location generator, Docker Compose starter, GitHub Actions Node.js CI workflow, JavaScript array method explorer, and safe .env.example template generator
- **JavaScript and documentation additions:** basic JavaScript minifier and beautifier, JSON-to-TypeScript interface generator, common HTML entity reference, CSS specificity estimator and px/rem/em converter, limited Markdown-to-HTML preview helper, JSON Schema generator, basic XML-to-YAML converter, and API endpoint Markdown documentation generator
- **CSS tools:** color extractor, selector counter, declaration counter, custom-property extractor, gradient and box-shadow generators, Flexbox and Grid generators, color palette generator, CSS animation generator and responsive breakpoint helper
- **JavaScript:** identifier syntax checker
- **Additional utilities:** HTML attribute escaper, px/rem converter, JSON Pointer lookup and JSON depth analyzer
- **Stage 12 additions:** regex replacement, JSON Lines converter, basic CSV validator, basic YAML validator, basic HTML validator, basic CSS validator, JavaScript string escape/unescape, SQL query builder, OpenAPI YAML snippet generator and Git branch-name generator

CSS and HTML/SVG generators produce starter snippets that should be reviewed before production use. The SVG optimizer is a lightweight text-based cleanup tool, not a full SVG sanitizer or standards-aware optimizer. The SQL formatter is heuristic and does not parse the full SQL grammar; the SQL IN-clause helper is for manually reviewed snippets, not a substitute for parameterized queries. CORS, CSP, Nginx, Docker Compose and GitHub Actions outputs are starter configurations and must be reviewed and tested in the target environment. The .env.example generator copies variable names only and does not validate application configuration. The JavaScript minifier and beautifier are lightweight formatters, not full parsers; avoid using them blindly on complex source. TypeScript and JSON Schema generators infer types from one sample, so optional fields and heterogeneous arrays may need manual edits. The HTML entity reference covers a curated common subset. CSS specificity is an estimate for common selectors. The Markdown preview helper supports only a small subset, and XML-to-YAML handles simple flat child elements rather than arbitrary XML. API endpoint documentation is a starter template. The scientific calculator uses a restricted arithmetic parser (not JavaScript evaluation). The measurement converters use standard unit factors; US volume units are explicitly labeled.\n\nThe YAML and TOML converters intentionally support only basic scalar formats; they are not full standards-compliant parsers. The cron tool explains five-field expressions but does not calculate future run times. Markdown converters support a limited subset of syntax.\n\nAll listed tools execute in the browser. Validators check syntax or checksums only where applicable; they do not verify remote services, accounts, or real-world ownership. The HTTP request builder only generates sample code and does not send requests. JWT decoding does not verify signatures; the claims builder creates an unsigned preview only. Basic Auth is reversible encoding, not encryption, and should be used only over HTTPS. User-Agent parsing is heuristic. Git and Docker utilities generate reference text or starter files only; they do not execute commands, build images, or modify repositories. The .env parser does not evaluate shell expressions and may display secrets locally, so never share its output. The package.json checker performs only common metadata checks, and the SemVer comparator supports a basic subset.


The Stage 12 validators are deliberately lightweight checks, not complete standards-compliant parsers: CSV validation checks quoting and column counts, YAML validation checks a few common indentation and quote issues, HTML validation checks common tag nesting and duplicate IDs, and CSS validation checks basic brace balance and empty declarations. Regex replacement uses the browser's JavaScript regular-expression engine. The SQL query builder creates templates only; review all clauses and use parameterized queries for values. The OpenAPI generator emits a small YAML operation snippet, not a complete OpenAPI document. The JavaScript unescape helper supports common escapes and JSON-compatible quoted strings.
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
