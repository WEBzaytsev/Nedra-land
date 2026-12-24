# Nedra landing page

Static marketing site for Nedra (`nedra.zip`). Plain HTML/CSS, no JS framework,
no bundler — there's nothing here a bundler would improve.

## Build

```sh
npm run build   # copies src/ -> dist/ (static output)
```

## Local preview

```sh
npm run serve   # serves dist/ on http://localhost:8080
```

## Docker

```sh
docker build -t nedra-land .
docker run --rm -p 18080:80 nedra-land
curl localhost:18080
```

Fonts (Martian Grotesk Variable, Martian Mono) are self-hosted under
`src/fonts/` — no third-party font CDN, consistent with the page's own
"no tracking" claim.
