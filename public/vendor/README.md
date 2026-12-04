# Vendored browser libraries

These files are served by this app at `/vendor/...` so `/strategy` has no third-party runtime dependencies. They used to be loaded from `cdn.tailwindcss.com` and `unpkg.com`; they are the exact versions the page was loading from those CDNs, unmodified.

Do not edit these files. File names carry the version, and the server sends them with a one-year `immutable` cache header, so a changed file must get a new name.

| File | Library | License | Original source | Notes |
|---|---|---|---|---|
| `tailwindcss-3.4.17.js` | Tailwind CSS (Play CDN script) 3.4.17 | MIT ([text](LICENSE-tailwindcss.txt)) | <https://cdn.tailwindcss.com/3.4.17> | Not published as a standalone npm file; pinned by sha256 only. |
| `react-18.3.1.production.min.js` | React 18.3.1 (UMD) | MIT ([text](LICENSE-react.txt)) | <https://unpkg.com/react@18.3.1/umd/react.production.min.js> | Byte-identical to `umd/react.production.min.js` in the `react@18.3.1` npm package. |
| `react-dom-18.3.1.production.min.js` | ReactDOM 18.3.1 (UMD) | MIT ([text](LICENSE-react-dom.txt)) | <https://unpkg.com/react-dom@18.3.1/umd/react-dom.production.min.js> | Byte-identical to `umd/react-dom.production.min.js` in the `react-dom@18.3.1` npm package. |
| `lucide-react-0.383.0.js` | lucide-react 0.383.0 (UMD) | ISC ([text](LICENSE-lucide-react.txt)) | <https://unpkg.com/lucide-react@0.383.0/dist/umd/lucide-react.js> | Byte-identical to `dist/umd/lucide-react.js` in the `lucide-react@0.383.0` npm package. |

## SHA-256

```
176e894661aa9cdc9a5cba6c720044cbbf7b8bd80d1c9a142a7c24b1b6c50d15  tailwindcss-3.4.17.js
d949f1c3687aedadcedac85261865f29b17cd273997e7f6b2bfc53b2f9d4c4dd  react-18.3.1.production.min.js
35f4f974f4b2bcd44da73963347f8952e341f83909e4498227d4e26b98f66f0d  react-dom-18.3.1.production.min.js
9348daedde6018e1799f256163b2e79a70c08ced5548215aba8796ac1f18b3df  lucide-react-0.383.0.js
```

Verify with:

```bash
cd public/vendor && sha256sum -c SHA256SUMS
```

## Updating a library

1. Download the new exact-version file from the source above and add it under a new, versioned name.
2. For React, ReactDOM and lucide-react, confirm it is byte-identical to the file in the official npm package (`npm pack <name>@<version>`, then `cmp`).
3. Copy the package's `LICENSE` file, update `SHA256SUMS` and the table above, and point `public/strategy/index.html` at the new file.
4. Delete the old file, then run the page and check the browser console for errors.

## Notes

- `lucide-react-0.383.0.js` ends with a `//# sourceMappingURL=lucide-react.js.map` comment. The 4 MB map is not vendored, so browser DevTools will report a missing source map when open. This does not affect the page. The file is left byte-identical to the npm package on purpose.
- The npm package also ships a minified build (`lucide-react.min.js`, about 480 KB instead of 738 KB). It is not used here because the page was already loading the non-minified file; switching is a possible later optimisation.
- The Tailwind Play CDN script compiles CSS in the browser and logs a "should not be used in production" console warning. Replacing it with a Tailwind CLI build that emits a static stylesheet is a separate change.
