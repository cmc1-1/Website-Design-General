# Taking Screenshots

Use Puppeteer to screenshot the rendered page:

```bash
npx puppeteer@latest screenshot index.html --fullpage --output screenshot.png
```

- Always use `--fullpage` to capture the entire page
- Save to `screenshot.png` (overwrite each round)
- For specific sections, use a separate filename (e.g., `screenshot2.png`)
- Take a new screenshot after every edit before comparing
