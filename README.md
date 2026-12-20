# ademismkv.me

Personal site. Plain HTML, CSS and JavaScript — no build step, no dependencies.

```
index.html              home
demos/                  twelve project pages
assets/css/site.css     the whole design system
assets/js/              ornament data, measured run output
assets/img/             renders, screenshots, photographs
assets/video/           screen recordings
```

## Run locally

```bash
python3 -m http.server 4411
```

## Deploy

Any static host; there is nothing to compile.

```bash
npx netlify-cli deploy --prod --dir .
```
