# tylertolbert-links

Private source for Tyler Tolbert's personal link hub. A single static page with his headshot, signature line, a short bio, and links to LinkedIn, GitHub, X, Instagram, the public Sovereign MCP Auditor, and email.

This repository is private on purpose. Do not make it public or turn on GitHub Pages until Tyler approves.

## Local preview

Open `index.html` in a browser, or from this folder:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## How to publish (needs Tyler's OK)

GitHub Pages on a private repo requires GitHub Pro. The usual path is to make this repository public, then enable Pages.

1. On GitHub: **Settings → General → Danger Zone → Change repository visibility → Public**. Only do this when Tyler says to.
2. **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set **Branch** to `main` and the folder to `/ (root)`. Save.
5. The site will be at `https://shatteredsovereign.github.io/tylertolbert-links/`.

After the first Pages deploy succeeds, the profile README and social bios can link here. If a custom domain is added later, use that URL instead.

## Custom domain (do not buy or change DNS yet)

To point a domain at this page after Pages is on:

1. Add a `CNAME` file in the repo root containing only the domain, for example `tylertolbert.ai`.
2. In **Settings → Pages → Custom domain**, enter the same name and wait for DNS checks, then enable **Enforce HTTPS**.
3. At the registrar, either:
   - Apex (`tylertolbert.ai`): `A` records to GitHub Pages IPs `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`, and `AAAA` records to `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`.
   - Or `www`: a `CNAME` to `shatteredsovereign.github.io`.

### Domain check (2026-12-05, RDAP / DNS only — nothing was purchased)

- **tylertolbert.com** is already registered. Registrar: Namecheap. Registered 2020-07-07, expires 2027-07-07. Nameservers: `dns1.namecheaphosting.com` / `dns2.namecheaphosting.com`. Registrant is privacy-protected, so it is not confirmed whether Tyler already owns it. Do not buy a second copy. If it is his, it can be pointed at Pages later.
- **tylertolbert.ai** is not registered (RDAP 404, DNS NXDOMAIN). Available to buy if Tyler wants it. Do not buy without his OK.
- Also unregistered on RDAP as of this check: `tylertolbert.net`, `tylertolbert.org`, `tylertolbert.io`, `tylertolbert.dev`.

## Placeholders to update after the handle rename

X and Instagram links currently use obvious placeholders:

- `https://x.com/HANDLE_X`
- `https://www.instagram.com/HANDLE_IG/`

Replace those in `index.html` once the new matching handles are live, then commit on a branch (do not push straight to `main` of an already-published site without approval).
