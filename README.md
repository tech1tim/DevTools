# DevTools

A classic, responsive collection of browser-based developer utilities. No AI features, account requirement, or backend processing.

## Current tools

The site currently includes **159 tools**:

- **Code:** JSON formatter/minifier, regex tester, regex match extractor, regex replacement, JSON string and JavaScript escaping, SQL helpers and Git utilities
- **Text:** text counters, case converters, line utilities, Markdown table and table-of-contents generators
- **Encoding:** Base64, URL and query-string encoding/decoding, HTML entity tools
- **Data:** CSV/JSON converters, JSON Lines converter, JSON diff viewer, JSON path query, CSV column extractor, JSON Schema generator and XML/YAML helpers
- **Web:** query-string tools, HTTP header builder, API documentation and OpenAPI snippet generators, URL utilities
- **HTML and CSS:** HTML formatter and basic validator, CSS validator and prefix helper, plus markup and style generators
- **Generators:** UUID, Git branch names and Conventional Commit messages
- **Converters, Security, Validation, Date & Time:** color, unit, number and date converters; hash and JWT helpers; syntax and checksum checks

The collection also includes tools for SVG, DevOps, JavaScript, Docker, GitHub Actions, HTTP configuration and CSS layout generation. All 159 tools run in the browser.

## Reliability and safety

Tool names, descriptions, field labels, default values and option values are HTML-escaped before being rendered into the interface. Tool results and runtime error messages are displayed as text rather than interpreted as HTML. This reduces the risk of markup injection through tool metadata or generated output. It does not replace security review of individual tool algorithms.

## Important limitations

Some tools intentionally implement a limited subset rather than a complete standards-compliant parser. The CSV column extractor supports simple comma-separated rows and does not handle quoted commas. The HTML formatter is a basic indentation helper, not a standards-aware formatter. The CSS prefix helper covers only a small set of legacy properties; review generated declarations and check current browser support. The Markdown TOC generator uses a simple heading slug algorithm, which may differ from some Markdown renderers. The JSON path tool supports simple dot paths and numeric array indexes, not the full JSONPath standard. The JSON diff tool reports value changes and is not a visual merge tool. The regex extractor uses the browser's JavaScript regular-expression engine. The URL query encoder/decoder processes query-string components, not complete URLs. The HTTP header builder formats text only and does not send requests. The Conventional Commit helper generates a message; it does not create a Git commit.

Other generated HTML, CSS, SVG, SQL, API, Docker, Nginx, CSP, CORS and CI snippets are starting points and should be reviewed and tested in their target environments. SQL templates are not a substitute for parameterized queries. JWT decoding does not verify signatures. Hash generation uses the browser Web Crypto API. Validators perform only the checks described by their tool names and do not verify remote services, accounts or ownership.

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
