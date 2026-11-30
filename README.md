# Altschhof website

Static rebuild of the public Altschhof farm site (formerly the SELISE Page Builder / Wright site). One HTML page, local CSS, fonts and images. No build step.

- Live after DNS is pointed: [https://www.altschhof.ch/](https://www.altschhof.ch/)
- GitHub Pages: [https://julwebe.github.io/altschof-site/](https://julwebe.github.io/altschof-site/)

The old published site was a single German page (`/`, `/de`, `/de/home`), last updated 6 October 2022. Content, structure and navigation are preserved. Page-builder JavaScript, trackers and SELISE API calls are not included.

## DNS (Hostpoint)

Do not change mail (MX) records. Nameservers are `ns.hostpoint.ch`, `ns2.hostpoint.ch`, `ns3.hostpoint.ch`.

Current records (before the cutover):

- `www.altschhof.ch` — CNAME `cname.selise.site` (the old Page Builder host, 144.126.245.75)
- `altschhof.ch` — A `144.126.245.75`

Change them to GitHub Pages:

1. `www.altschhof.ch` — CNAME `julwebe.github.io.`
2. `altschhof.ch` (apex) — replace the A record with these four A records (and, if Hostpoint allows AAAA, the IPv6 records too):

   | Type | Host | Value |
   | --- | --- | --- |
   | A | `@` / `altschhof.ch` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |
   | AAAA | `@` | `2606:50c0:8000::153` |
   | AAAA | `@` | `2606:50c0:8001::153` |
   | AAAA | `@` | `2606:50c0:8002::153` |
   | AAAA | `@` | `2606:50c0:8003::153` |

3. In the GitHub repo, Pages is already set to the `main` branch with custom domain `www.altschhof.ch`. After DNS has propagated, wait for the TLS certificate in the repo Pages settings (GitHub issues it automatically). Then turn on “Enforce HTTPS” if it is not already on.

Leave this repo’s `CNAME` file as `www.altschhof.ch`.

## Contact

- Familie Etienne und Annemie Straumann, Altshof 2, 8566 Engelswilen / Dotnacht, Kemmental TG
- [071 699 10 81](tel:+41716991081)
- [info@altschhof.ch](mailto:info@altschhof.ch)

## Preview before the DNS change

Because this repo has a `CNAME` for `www.altschhof.ch`, [https://julwebe.github.io/altschof-site/](https://julwebe.github.io/altschof-site/) already redirects to that domain. Until the Hostpoint records above are changed, that address still shows the old Page Builder site.

The new site is already built on GitHub Pages and will go live on `www.altschhof.ch` as soon as DNS is pointed. Until then, review the source in this repository, or open `index.html` locally (no build step).
