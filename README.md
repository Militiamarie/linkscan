# LinkScan

QR + barcode scanner for Cash App pay links and NFT / marketplace URLs.

Sister of **I AM** — Melitiamarie’s temple.

**Live:** https://militiamarie.github.io/linkscan/

**House:** https://melitiamarie.netlify.app/scan

## Handshake with I AM

I AM Scan opens LinkScan with the house cashtag and a return booth:

```
https://militiamarie.github.io/linkscan/?cashtag=TAG&return=https://melitiamarie.netlify.app/scan
```

After a scan, **Send to I AM** lands the hit on:

```
https://melitiamarie.netlify.app/scan?from=linkscan&q=…
```

Query params LinkScan reads: `cashtag`, `amount`, `return` (or `iam`).

## Turn on GitHub Pages (one time)

1. Open https://github.com/Militiamarie/linkscan/settings/pages
2. Source: **GitHub Actions** (workflow `.github/workflows/pages.yml`) or **Deploy from a branch** · **main** / **/** (root)
3. Save. Wait 1–2 minutes, then open the live link.

Camera needs HTTPS, which Pages provides.
