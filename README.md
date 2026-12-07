# OpenPocket

**Free browser tools for everyday text and developer tasks. Private by design.**

OpenPocket is a lightweight, open-source toolbox for formatting JSON, cleaning text, encoding URLs and Base64, generating passwords and UUIDs, converting Unix timestamps, and calculating SHA-256 hashes. The tools run in your browser; there is no account, backend, analytics, or upload step.

**Use the app:** [OpenPocket on GitHub Pages](https://fawzankhan-404.github.io/browser-everyday-toolkit/)  
**Source:** [Fawzankhan-404/browser-everyday-toolkit](https://github.com/Fawzankhan-404/browser-everyday-toolkit)

## Related project

[LeanBrowse — Agent Browser Workflow](https://github.com/Fawzankhan-404/agent-browser-workflow) is a separate reusable skill for AI agents that need to inspect websites efficiently. It complements OpenPocket but does not duplicate this browser tools app.

## Tools

| Tool | What it does |
| --- | --- |
| JSON formatter | Validate, pretty-print, or minify JSON |
| Text cleaner | Change case, trim lines, and count words and characters |
| URL encoder | Encode or decode a URL component |
| Base64 | Encode and decode UTF-8 text |
| Password generator | Generate random passwords with the browser's cryptographic random number generator |
| UUID generator | Generate UUID v4 identifiers with Web Crypto |
| Timestamp converter | Convert Unix seconds and local date/time |
| SHA-256 | Calculate a text digest with Web Crypto |

## Use it locally

```sh
python -m http.server 8000
```

Open <http://localhost:8000>. No package installation or build step is needed. HTTPS or localhost is required for browser features such as clipboard access, Web Crypto, service workers, and offline installation.

## Privacy and security

- Text processing happens in the browser. The app has no server-side processing or analytics.
- The service worker caches the static application shell, not your inputs or outputs.
- Password generation uses `crypto.getRandomValues`; SHA-256 uses `crypto.subtle`.
- Use a device and browser you trust. Store generated passwords in a reputable password manager.

## Install as an app

Open the hosted site in a supported browser and use its install option. The app manifest and service worker provide the installable shell and offline access after the first successful load.

## Contributing

Issues and pull requests are welcome. Keep the app dependency-free, keyboard-accessible, mobile-friendly, and local-first. Include reproduction steps for bug reports. Discuss proposed telemetry, remote processing, or third-party scripts before adding them.

## License

MIT. See [LICENSE](LICENSE).
