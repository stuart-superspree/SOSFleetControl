# ConnectLoop Fleet Control

**Head office dashboard for Storage on Site.**
Live fleet map, unit search, and the full record behind every unit.

Built by **Superspree** · https://superspree.com

> This is a **separate deployment** from the ConnectLoop unit app.
> The unit app is what a site worker sees when they tap the NFC device on a
> hire unit. This is what SOS staff see internally. Keep them on different
> URLs so the two audiences never collide.

---

## What's in this repo

| File | Purpose |
|---|---|
| `index.html` | The entire dashboard — HTML, CSS, JS and logo in one file (~122KB) |
| `favicon.png`, `apple-touch-icon.png`, `icon-192.png` | Icons |
| `robots.txt` | Blocks search indexing |
| `nixpacks.toml` | Tells Railway to install Caddy and serve statically |
| `railway.json` | Railway service configuration |
| `Caddyfile.auth.example` | Optional password protection — see below |
| `.gitignore` / `.gitattributes` | Repo hygiene |

No build step. No backend. Static files only.

---

## Step 1 — Publish to GitHub

Create a **new repository**, separate from the unit app. Something like
`sos-fleet-control`.

```bash
# from inside this folder
git init
git add .
git commit -m "ConnectLoop Fleet Control — demonstration build"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/sos-fleet-control.git
git push -u origin main
```

Prefer drag-and-drop? Create the repo on GitHub, choose **uploading an existing
file**, and drag everything in this folder across. The files must sit at the
**root** of the repo, not inside a subfolder — Caddy serves from `/app`, so
`index.html` has to be top-level.

> `.gitignore` and `.gitattributes` start with a dot and are hidden by default.
> On Mac press `Cmd + Shift + .` to reveal them; on Windows use
> View → Show → Hidden items. Neither is essential — the deploy works without
> them.

---

## Step 2 — Deploy to Railway

1. Go to https://railway.app and sign in.
2. **New Project → Deploy from GitHub repo**, and pick `sos-fleet-control`.
3. Railway reads `nixpacks.toml`, installs Caddy and starts automatically.
   No environment variables needed for a basic deploy.
4. **Settings → Networking → Generate Domain.**
5. **Settings → Region** → Europe West (Amsterdam or Frankfurt) for UK latency.

First deploy takes 60–90 seconds. Opening the URL loads the dashboard directly.

### Custom domain

Under **Settings → Networking → Custom Domain**, add something like
`fleet.storageonsite.co.uk`, then add the CNAME record Railway gives you to the
SOS DNS. TLS is issued automatically.

---

## Step 3 — Lock it down

**Read this before sending the URL to anyone.**

Fleet Control shows every unit, every customer name, every site address and
where all the stock is. Out of the box there is **no login** — anyone with the
link sees the lot.

For a short client demo on an unguessable Railway URL, that is a judgement call.
For anything beyond that, turn on password protection:

1. Rename `Caddyfile.auth.example` to exactly **`Caddyfile`**
2. Generate a password hash. In Railway's shell, or anywhere Caddy is installed:
   ```
   caddy hash-password --plaintext 'choose-a-strong-password'
   ```
   Copy the `$2a$14$…` string it prints.
3. In Railway → **Variables**, add:
   - `FC_USER` = the username
   - `FC_HASH` = that hash (paste it exactly)
4. In Railway → **Settings → Deploy**, change the start command to:
   ```
   caddy run --config /app/Caddyfile --adapter caddyfile
   ```
5. Redeploy. The browser will now prompt for credentials.

Basic auth over HTTPS is fine for internal use by a handful of staff. If this
ever becomes a real operational tool, move to proper SSO.

---

## Using the dashboard

**Map.** All 10,481 units clustered across the SOS trading area, both depots
marked. Toggle depot pins, switch clustering off for individual pins, reset the
view.

**KPI strip.** Utilisation, stock at depot, in transit, off-hire due, geofence
breaches, missed beacon reports, low batteries, overdue collections. Every tile
is clickable and filters the fleet below it.

**Search.** Asset ID, hire reference, ConnectLoop tag, customer, site or
postcode. Try `A-021`, `Bryce`, or `SO30`.

**Filters.** Status, unit category, unit type, home depot, and exception flags.

**Unit record.** Click any unit on the map or in the list. The right panel opens
with six tabs mirroring the ConnectLoop modules — Hire, Beacon, Asset, Safety,
Report, Access.

**Export.** CSV of the current filtered set, up to 5,000 rows.

`A-021` is the same unit shown in the ConnectLoop tap app, with matching hire
dates, compliance register, site access restrictions and open action — useful
for demonstrating both ends of one record.

---

## Requirements and limits

Unlike the unit app, the dashboard **needs an internet connection**. Leaflet and
its marker-cluster plugin load from unpkg, and map tiles come from CARTO. If the
map library fails to load, the dashboard says so plainly and everything else
keeps working — but plan for connectivity before you demo.

Best on a desktop or laptop, 1400px wide or more. It reflows down to tablet and
phone, but the three-column layout is the point.

If you want it to work offline, or if CARTO tile usage grows, self-host Leaflet
alongside `index.html` and move to a licensed tile provider.

---

## Demonstration data

The fleet of 10,481 units is **generated in the browser from a fixed seed**, so
it looks identical on every load and on every machine. Nothing connects to a
live system. Customers, sites, hire dates, beacon batteries and positions are
all invented. This is stated in the footer of the dashboard.

Real and verified against storageonsite.co.uk as of August 2026:

- Southampton depot: North Road, Marchwood Industrial Estate, SO40 4BL
- Kent depot: Plot 8, Invicta Park, New Hythe Lane, Aylesford, ME20 7FG
- Phone `023 8033 2266`
- Unit types and categories across the real SOS range
- Brand palette `#00205C` navy, `#FFCB05` yellow, `#0042BF` blue

---

## Going live — what's still needed

- **Authentication** — SSO, or basic auth as above at minimum
- A backend holding real hire, asset and compliance records
- Beacon telemetry ingest — an endpoint receiving positions and writing them to
  a database, which the dashboard reads instead of generating them
- Geofence definitions captured per hire at delivery, and alerting when broken
- Write-back for the panel actions (book collection, extend, raise job)
- Self-hosted Leaflet and a licensed tile provider
