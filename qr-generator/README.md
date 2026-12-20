# OpenQR

Turn any link into a QR code. Free, unlimited and private. No sign-up, no cookies, no watermark. Only anonymous page-view counts are collected (Vercel Web Analytics).

> Any link. One scan away.

Everything runs in the browser, so the links you enter never leave your device.

## Features

- Live QR code as you type
- Download as PNG (up to 4096 px) or SVG, or copy the image
- Custom foreground and background colors, margin and error correction level
- Link validation with helpful errors (typos, bad endings, unsafe links)
- Light, dark and System theme (follows your device)
- Clean, Apple-inspired design that works on phones and desktops

## Run it

It's a single static file. Open `index.html` in a browser. An internet connection is needed because Tailwind CSS, DaisyUI and the QR library load from CDNs.

## Deploy with GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Push to `main`. The included workflow publishes the site.

## Built with

- [DaisyUI](https://daisyui.com/) 4.12.14: UI components, loaded from jsDelivr
- [Tailwind CSS](https://tailwindcss.com/) 3.4.16: utility styles, loaded from the Tailwind CDN
- [node-qrcode](https://github.com/soldair/node-qrcode) 1.4.4: generates the QR codes in the browser, loaded from jsDelivr
- [Vercel Web Analytics](https://vercel.com/docs/analytics): anonymous page-view counts
- Hosting: [Vercel](https://vercel.com/), with an optional GitHub Pages workflow (`.github/workflows/pages.yml`)

## License

[MIT](LICENSE) © 2026 Raiven Ramos
