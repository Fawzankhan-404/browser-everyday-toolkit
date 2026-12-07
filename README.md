# OpenPocket

**Useful tools. Your data stays on your device.**

OpenPocket is a free, open-source, offline-capable collection of small tools for everyday web and text tasks. It runs as a static website, needs no account, and sends no input to a server. It has no runtime dependencies or build step.

## Tools

- JSON formatter and validator
- Text case, line cleanup, word and character counts
- URL component encoder and decoder
- UTF-8 Base64 encoder and decoder
- Cryptographically generated passwords
- UUID v4 generator
- Unix timestamp and local date converter
- SHA-256 text hashing using Web Crypto

## Run it

Open `index.html` in a browser for the core tools. To enable installability and offline caching, serve the folder over HTTPS or localhost. For example:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Privacy and security

OpenPocket processes text in your browser. It has no backend, analytics, accounts, or upload endpoint. The password generator uses `crypto.getRandomValues`; SHA-256 uses `crypto.subtle`. Use a password manager to store generated passwords. As with any browser app, only use a device and browser you trust.

The service worker caches the static app shell for offline use. It does not cache tool inputs or outputs. The UI uses system font fallbacks; remote fonts are not required.

## Contributing

Issues and pull requests are welcome. Keep tools dependency-free, accessible by keyboard, usable on mobile, and local-first. Include a clear reproduction or manual verification steps with bug reports. Please do not add telemetry, remote processing, or third-party scripts without discussing the privacy impact first.

## License

MIT. See [LICENSE](LICENSE).
