# PC-24 weight and balance

A single-file, offline-capable weight and balance calculator for the Pilatus PC-24. No build step, no dependencies, no server: `index.html` is the whole app. It runs on GitHub Pages, on a laptop, or from a file on an iPad.

> **Not an approved flight-planning tool.** The loading-station arms, LEMAC/MAC, and CG envelope shipped in this repository are placeholders. Replace them with the values from your aircraft's AFM (Section 6) and the current weighing report for your serial number, and verify every result against the AFM before flight. The pilot in command remains responsible for weight and balance.

## Deploy to GitHub Pages

1. Create a new repository on GitHub and push this folder to it.
2. In the repository, open **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push to `main`. The workflow in `.github/workflows/deploy.yml` publishes the site to `https://<user>.github.io/<repo>/`.

Every later push to `main` redeploys automatically.

## Run locally

Open `index.html` in a browser, or:

```bash
npx serve .
```

## Configure for your aircraft

Click **Aircraft setup** in the app and enter:

- Weight limits (MRW, MTOW, MLW, MZFW, max usable fuel)
- Basic empty weight and arm from the weighing report
- Station arms for each seat, the cargo compartment, and fuel
- LEMAC and MAC length (for % MAC)
- CG envelope corner points

Settings persist in the browser (localStorage) and can be exported to a JSON file and imported on another device. `aircraft.example.json` shows the format.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The complete app (HTML, CSS, JS) |
| `aircraft.example.json` | Example configuration file for import |
| `.github/workflows/deploy.yml` | GitHub Pages deployment |
| `package.json` | Optional: `npm start` serves the folder locally |

## License

MIT — see `LICENSE`.
