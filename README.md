# 🤖 Are You Part of the Botnet?

A client-side **proof-of-concept** network load testing tool that runs entirely in the browser. Configure a target URL, HTTP method, and optional random body — then unleash your browser as a node in a simulated botnet.

> **⚠️ Disclaimer:** This project is for **educational and authorized testing purposes only**. Using this tool against systems you do not own or have explicit permission to test is illegal. The author assumes no liability for misuse.

## Live Demo

🌐 [formaspartedelabotnet.manalejandro.com](https://formaspartedelabotnet.manalejandro.com)

## Features

- **Zero-infrastructure** — runs 100% in the browser, no server required
- **Configurable HTTP methods** — GET, POST, PUT, DELETE, PATCH, HEAD
- **Random body generation** — specify a body size in bytes for non-GET requests
- **Real-time stats** — live requests/second counter with color-coded speed indicator
- **URL parameter support** — pass `?target=<url>` to auto-populate and auto-start
- **Dark UI** — cyberpunk-styled interface with animated stats

## Tech Stack

- [React 19](https://react.dev/)
- [Create React App](https://create-react-app.dev/)
- [Cloudflare Pages](https://pages.cloudflare.com/) (hosting)

## Getting Started

### Prerequisites

- Node.js ≥ 18
- npm ≥ 9

### Install & Run

```bash
git clone https://github.com/manalejandro/formaspartedelabotnet.git
cd formaspartedelabotnet
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build

```bash
npm run build
```

Outputs a production-ready bundle to `./build`.

## Deployment

This project is deployed to **Cloudflare Pages** using [Wrangler](https://developers.cloudflare.com/workers/wrangler/).

### One-command deploy

```bash
npm run deploy
```

This runs `npm run build` and then deploys `./build` to the `formaspartedelabotnet` Cloudflare Pages project.

### First-time setup

1. Install Wrangler and authenticate:

   ```bash
   npx wrangler login
   ```

2. Create the Pages project (once):

   ```bash
   wrangler pages project create formaspartedelabotnet
   ```

3. Add the custom domain in the [Cloudflare Dashboard](https://dash.cloudflare.com/) under  
   **Pages → formaspartedelabotnet → Custom domains → Add domain**  
   and enter `formaspartedelabotnet.manalejandro.com`.

4. From then on, deploy with:

   ```bash
   npm run deploy
   ```

## URL Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `target`  | Pre-fills the target URL and auto-starts | `?target=https://example.com` |

## Project Structure

```
src/
  App.js          # Main component — request loop, controls, stats
  App.css         # Dark cyberpunk styling
public/
  favicon.svg     # Custom bot icon
  manifest.json   # PWA manifest
  index.html      # HTML shell with meta / OG / Twitter tags
```

## License

[MIT](LICENSE)
