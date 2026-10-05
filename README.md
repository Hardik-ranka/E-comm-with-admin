# Aapki Apni Dukan Jodhpur — Product Catalogue

A fast, mobile-first product catalogue for a Jodhpur retail/wholesale shop. Customers browse by
category, add items to a cart and send the order as a WhatsApp message. Everything in the catalogue
is managed from an admin panel — nothing is hardcoded.

Built with the MERN stack: **MongoDB · Express · React · Node.js**

---

## Table of contents

- [What's inside](#whats-inside)
- [Quick start](#quick-start)
- [Running it every day (this machine, Windows `cmd.exe`)](#running-it-every-day-this-machine-windows-cmdexe)
- [Environment variables](#environment-variables)
- [Available scripts](#available-scripts)
- [Project structure](#project-structure)
- [API reference](#api-reference)
- [Design decisions](#design-decisions)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)

---

## What's inside

| Area | Summary |
| --- | --- |
| **Storefront** | Banner slider, announcement bar, category grid, featured rail, discounted-items rail, category/all-products pages with filters + debounced search + sort + infinite scroll, product page with gallery zoom and share, localStorage cart, WhatsApp order builder, floating call/WhatsApp buttons. |
| **Admin** | Login, dashboard counters, product table (search / filter / paginate / bulk actions / quick toggles), product form with multi-image upload and drag-to-reorder, category manager with drag-and-drop ordering, settings, CSV import/export. Usable on a phone. |
| **API** | Public read endpoints, JWT-protected admin endpoints, Cloudinary image pipeline that converts everything to WebP, zod validation, helmet/CORS/rate limiting/mongo-sanitize, gzip + caching headers, consistent JSON envelopes. |
| **Quality** | 76 Jest + Supertest API tests, ESLint (flat config) + Prettier, seed script with the shop's real category list and ~49 products. |

---

## Quick start

**Prerequisites**

- Node.js **20.11+** (tested on 22.x)
- MongoDB running locally, or a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster
- A free [Cloudinary](https://cloudinary.com) account (only needed for real image uploads)

**1. Install**

```bash
npm install          # installs both client and server (npm workspaces)
```

**2. Configure the environment**

```bat
:: Windows (cmd.exe)
copy server\.env.example server\.env
copy client\.env.example client\.env
```

```bash
# macOS / Linux
cp server/.env.example server/.env
cp client/.env.example client/.env
```

Edit `server\.env` — the only values you must change to start locally:

```env
MONGODB_URI=mongodb://127.0.0.1:27017/aapki-dukan
JWT_SECRET=<paste a long random string>
```

Generate a secret with:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

**3. Seed the database** (admin account + 17 categories + ~49 products)

```bash
npm run seed
```

Default login: `admin@test.com` / `Admin@12345` (dummy development credentials —
change `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` in `server/.env` before going live).

**4. Run both apps**

```bash
npm run dev
```

- Storefront → <http://localhost:5173>
- API → <http://localhost:5000/api/health>
- Admin panel → <http://localhost:5173/admin>

**5. (Optional) Check the real production build**

`npm run dev` serves unminified modules with hot reload, so it is not a fair
performance or SEO test. To audit what actually ships:

```bat
npm run build
npm run preview --workspace client
```

- Production storefront → <http://localhost:4173>
- Keep `npm run dev:server` running: `vite preview` serves only the static
  bundle, so `client/vite.config.js` proxies `/api`, `/robots.txt` and
  `/sitemap.xml` to the API on port 5000 — the same rewrites that Vercel and
  Netlify apply in production.

**No local MongoDB?** The test suite and the seed script both run against an
in-memory MongoDB, so you can try everything before installing the database:

```bash
npm test             # 80 API tests, no setup needed
npm run seed:verify --workspace server   # runs the real seed against a throwaway DB
```

---

## Running it every day (this machine, Windows `cmd.exe`)

Everything is already set up locally — no accounts, no internet services, no
Cloudinary. MongoDB is installed as a Windows service and starts automatically,
so there is nothing to launch by hand.

**Start everything**

```bat
cd /d "C:\Users\Dell\Desktop\New folder"
npm run dev
```

Leave that window open. Then open:

| What | Address |
| --- | --- |
| Storefront | <http://localhost:5173> |
| Admin panel | <http://localhost:5173/admin> |
| API health | <http://localhost:5000/api/health> |

**Admin login**

```text
admin@test.com
Admin@12345
```

These are throwaway development credentials stored in `server/.env`.

**Stop everything**

Press `Ctrl+C` in the `npm run dev` window. To stop it from another window:

```bat
taskkill /F /IM node.exe
```

**MongoDB** (already running, auto-start, localhost only)

You should never need this — the service starts itself with Windows. If you ever
stopped it, open an **Administrator** command prompt (right-click → *Run as
administrator*); a normal prompt gets `Access is denied`.

```bat
net start MongoDB          :: only if you ever stopped it (needs Administrator)
net stop MongoDB           :: to stop it (needs Administrator)
```

Your data is real and persistent — it lives in the database `aapki-dukan`, stored
on disk at `C:\Program Files\MongoDB\Server\8.0\data`. Nothing is thrown away
when you close the terminal or restart Windows.

```bat
:: check what is in there without installing any extra tool
node -e "const{MongoClient}=require('mongodb');(async()=>{const c=new MongoClient('mongodb://127.0.0.1:27017');await c.connect();const d=c.db('aapki-dukan');console.log('products',await d.collection('products').countDocuments(),'categories',await d.collection('categories').countDocuments());await c.close()})()"
```

> `mongosh` is **not** installed on this machine (MongoDB Server 8.0 installs only
> `mongod.exe`/`mongos.exe`), which is why the command above uses `node`
> instead. If you ever want a graphical browser, install
> [MongoDB Compass](https://www.mongodb.com/try/download/compass) separately.

**Re-seed the sample catalogue** (safe to run any time — it upserts)

```bat
npm run seed
```

Restores the 17 categories, 49 products and the `admin@test.com` login.

**Reset to a clean slate** (⚠️ deletes all products, categories, settings **and
admin accounts**, then re-seeds them — only the admin named in `SEED_ADMIN_EMAIL`
comes back, so an admin left over from an older email stops working)

```bat
npm run seed:fresh --workspace server
```

Use this after experimenting in the admin panel when you want the original demo
data back.

**Images: uploads are off locally**

`server/.env` intentionally leaves the three `CLOUDINARY_*` values empty, so:

- the site runs completely normally — there is simply no image hosting account
- the admin product form shows an **“Image upload disabled”** notice instead of
  the drag-and-drop box
- you can still add an image to any product by pasting its **image URL** into the
  “Ya image URL paste karein” field
- all 49 seeded products already have placeholder images served from
  `server/public/seed`, so nothing ever looks broken
- every WhatsApp button uses the dummy number `919999999999` and only builds a
  `wa.me` link — nothing is actually sent anywhere

If you ever want real uploads, fill in `CLOUDINARY_CLOUD_NAME`,
`CLOUDINARY_API_KEY` and `CLOUDINARY_API_SECRET` in `server/.env` and restart;
the dropzone reappears on its own.

---

## Environment variables

### `server/.env`

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `NODE_ENV` | no | `development` | `development` \| `test` \| `production` |
| `PORT` | no | `5000` | HTTP port |
| `API_URL` | prod | `http://localhost:5000` | Public API base URL (no trailing slash) |
| `CLIENT_URL` | prod | `http://localhost:5173` | Allowed browser origin(s), comma separated |
| `MONGODB_URI` | **yes** | — | MongoDB connection string |
| `JWT_SECRET` | **yes** | — | ≥16 chars. `JWT_EXPIRES_DAYS` (default 7) controls session length |
| `BCRYPT_ROUNDS` | no | `12` | Password hashing cost |
| `CLOUDINARY_CLOUD_NAME` | for uploads | — | From the Cloudinary dashboard |
| `CLOUDINARY_API_KEY` | for uploads | — | |
| `CLOUDINARY_API_SECRET` | for uploads | — | |
| `CLOUDINARY_FOLDER` | no | `aapki-apni-dukan` | Folder inside your Cloudinary account |
| `SHOP_WHATSAPP_NUMBER` | no | — | Digits only with country code, e.g. `919876543210`. Used until you save one in Admin → Settings |
| `RATE_LIMIT_WINDOW_MS` / `RATE_LIMIT_MAX` | no | `900000` / `600` | Public API rate limit |
| `AUTH_RATE_LIMIT_MAX` | no | `10` | Failed logins per window |
| `UPLOAD_MAX_FILES` / `UPLOAD_MAX_FILE_SIZE_MB` | no | `10` / `8` | Multipart limits |
| `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` | no | `admin@test.com` / `Admin@12345` | Dummy credentials created by `npm run seed` |

### `client/.env`

| Variable | Purpose |
| --- | --- |
| `VITE_API_URL` | API base URL. **Leave blank in dev** — Vite proxies `/api`. Required in production. |
| `VITE_SITE_URL` | Public site URL. Used for canonical links, Open Graph tags and the sitemap pointer. |
| `VITE_SHOP_NAME` | Fallback shop name for the manifest and titles. |

---

## Available scripts

Run from the repository root:

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts server (watch) + client together |
| `npm run dev:server` / `npm run dev:client` | One at a time |
| `npm run build` | Production client build into `client/dist` |
| `npm start` | Runs the API in production mode |
| `npm run seed` | Seeds admin, settings, categories and products |
| `npm run seed:fresh --workspace server` | Wipes catalogue data first, then seeds |
| `npm test` | Jest + Supertest API tests (in-memory MongoDB) |
| `npm run test:coverage --workspace server` | Coverage report |
| `npm run lint` / `npm run lint:fix` | ESLint across both workspaces |
| `npm run format` | Prettier write |
| `npm run probe --workspace server -- GET /api/products` | Debug helper: hits any endpoint against a throwaway DB and prints the full response |

---

## Project structure

```
.
├── client/                     React 18 + Vite + Tailwind (storefront + admin in one SPA)
│   ├── public/                 robots.txt, icons, PWA assets
│   └── src/
│       ├── components/         layout/, product/, common/, admin/
│       ├── context/            CartContext, ThemeContext, ToastContext
│       ├── hooks/              useDebounce, useCart, useLockBodyScroll
│       ├── lib/                api client, React Query setup, Cloudinary helpers, formatters
│       ├── pages/              storefront pages (lazy loaded)
│       │   └── admin/          admin pages (separate lazy chunk)
│       └── routes/             public route table + admin route table
├── server/
│   ├── scripts/                probe.js (API debugger), seed-check.js
│   └── src/
│       ├── config/             env.js (zod-validated), db.js, cloudinary.js
│       ├── controllers/        one file per resource
│       ├── middleware/         auth, error, validate, rateLimit, upload
│       ├── models/             Category, Product, Admin, Settings
│       ├── routes/             thin routing layer
│       ├── services/           image.service.js (sharp + Cloudinary)
│       ├── utils/              ApiError, response envelopes, slugify, csv, product helpers
│       ├── validators/         zod schemas per resource
│       ├── seed/               seed.js, data.js, placeholders.js
│       └── tests/              auth, product, catalogue + helpers
├── eslint.config.js            flat config, separate Node and browser profiles
├── .prettierrc.json
└── package.json                npm workspaces
```

---

## API reference

Base URL `/api`. Every response uses one shape:

```jsonc
// success
{ "success": true, "data": <payload>, "meta": { "page": 1, "limit": 20, "total": 48, "...": "..." } }
// failure
{ "success": false, "error": { "message": "…", "details": [ /* field errors */ ] } }
```

### Public

| Method | Path | Notes |
| --- | --- | --- |
| `GET` | `/api/health` | Liveness + DB status |
| `GET` | `/api/categories` | Active categories with live product counts |
| `GET` | `/api/categories/:slug` | One category |
| `GET` | `/api/products` | `page` `limit` `category` `categoryId` `search` `tag` `sort` `featured` `discounted` `inStock` `minPrice` `maxPrice` `fields` |
| `GET` | `/api/products/filters` | Categories + live price range for the filter UI |
| `GET` | `/api/products/:slug` | Full product detail |
| `GET` | `/api/products/:slug/related` | Same category / shared tags |
| `GET` | `/api/settings` | Shop identity, banners, announcement, WhatsApp number |
| `GET` | `/api/seo/sitemap.xml` | Server-rendered sitemap with every live slug |
| `GET` | `/api/seo/robots.txt` | Crawl rules |

`sort` accepts `newest` (default), `oldest`, `price_asc`, `price_desc`, `name_asc`, `name_desc`, `discount`.

### Auth (`/api/auth`)

| Method | Path | Notes |
| --- | --- | --- |
| `POST` | `/login` | Sets an httpOnly cookie; rate limited |
| `POST` | `/logout` | Clears the cookie |
| `GET` | `/me` | Current admin |
| `PATCH` | `/profile` | Name / email |
| `POST` | `/change-password` | Admin role only |

### Admin (JWT cookie or `Authorization: Bearer <token>`)

| Method | Path |
| --- | --- |
| `GET` | `/api/admin/stats` |
| `GET/POST/PATCH/DELETE` | `/api/admin/categories`, `/api/admin/categories/:id` |
| `PUT` | `/api/admin/categories/reorder` |
| `PATCH` | `/api/admin/categories/:id/toggle` |
| `GET` | `/api/admin/categories/:id/products` |
| `GET/POST/PATCH/DELETE` | `/api/admin/products`, `/api/admin/products/:id` |
| `PATCH` | `/api/admin/products/:id/toggle` |
| `PUT` | `/api/admin/products/:id/images` |
| `POST` | `/api/admin/products/bulk` |
| `GET` | `/api/admin/products/export`, `/api/admin/products/template` |
| `POST` | `/api/admin/products/import` |
| `GET/PATCH` | `/api/admin/settings` |
| `GET/POST/DELETE` | `/api/admin/upload`, `/api/admin/upload/status` |

---

## Design decisions

Anything ambiguous in the brief was resolved as follows.

**Prices are whole rupees.** `price` and `mrp` are integers. Indian kirana pricing has no paise in
practice, and it keeps sorting, CSV and WhatsApp messages unambiguous. When an `mrp` below `price`
is submitted, it is raised to `price` so the discount badge can never show a negative.

**Search is substring matching, not word matching.** `?search=kett` finds "Kettle". A MongoDB text
index requires whole words and misses most of what a customer types. Input is regex-escaped and
capped at 80 characters. The compound text index on `name`/`tags`/`description` is still created
and remains available for future server-side suggestions.

**Deleting a category with products is refused.** The response says how many products are in the
way. Auto-moving them would silently reshuffle a live catalogue.

**Category order is a number, not an array position.** Drag-and-drop in the admin writes an
explicit `order`, so reordering is a single `bulkWrite`.

**Product images are stored as descriptors, not strings.** `{ url, publicId, width, height, alt }`
lets the client request exactly the pixel size it needs from Cloudinary's CDN, and lets deleting a
product actually free the storage.

**Product detail responses do not include `viewCount`.** The counter still increments server-side,
but leaving it out keeps the cached payload identical between requests.

**CSV import creates missing categories.** A shopkeeper should not have to build the whole category
tree before their first import. Rows are validated individually — one typo cannot fail the file —
and unknown columns are ignored.

**The JWT is never returned in the JSON body.** It lives only in an httpOnly cookie (with
`SameSite=None; Secure` in production, because the SPA and API are on different domains).

**Tailwind 3, not 4.** The stable v3 toolchain is predictable across contributors and CI.

**Seed placeholder images are generated, not downloaded.** `npm run seed` renders WebP placeholders
with sharp and serves them from `/static/seed/…`, so a fresh clone works offline. If Cloudinary
keys are present, the same images are uploaded to Cloudinary instead.

---

## Deployment

See **[DEPLOYMENT.md](./DEPLOYMENT.md)** for the full walkthrough: Vercel/Netlify for the client,
Render/Railway for the API, MongoDB Atlas for the database, Cloudinary for images, plus the exact
environment variable lists.

Quick version:

```bash
npm run build                                   # builds client/dist
# client → Vercel or Netlify (build: npm run build, output: dist, root: client)
# server → Render or Railway (root: server, build: npm install, start: npm start)
# db     → MongoDB Atlas (add your IP to the access list)
# images → Cloudinary
```

---

## Troubleshooting

**`MONGODB_URI is required` / `Invalid environment configuration`**
The server validates its environment on boot. Copy `server/.env.example` to `server/.env` and fill
in `MONGODB_URI` and `JWT_SECRET`.

**`MongoDB server selection timed out`**
MongoDB is not running or the connection string is wrong. Check that MongoDB Compass can reach the
same URI. On Windows, `net start MongoDB` if you installed it as a service.

**Login works in dev but 401s in production**
Cross-site cookies need `SameSite=None; Secure`, which the server sets automatically when
`NODE_ENV=production`. On plain HTTP production traffic the browser drops the cookie — use HTTPS
(both Render/Railway and Vercel/Netlify provide it free).

**Images do not upload**
`GET /api/admin/upload/status` returns `{ "configured": false }` when the Cloudinary keys are missing
or wrong. The rest of the app keeps working; only uploads are disabled.

**Jest hangs on the first run**
`mongodb-memory-server` downloads a MongoDB binary (~65 MB) on first use. Subsequent runs reuse the
cached copy. The download needs outbound network access once.

---

## Suggested future improvements

1. **Online payments** — add a payment gateway (Razorpay is the obvious fit) so customers can pay
   before the order is confirmed, and record the payment id against the order.
2. **Order tracking** — orders currently live only in the WhatsApp thread. Persisting them in Mongo
   gives the shop a real order history, status (`placed` → `packed` → `delivered`) and a
   pickup-date field.
3. **Customer accounts** — saved addresses, order history, wishlists and a reorder button.
4. **Multi-language (Hindi / English)** — a language toggle with `react-i18next`, plus `nameHi` /
   `descriptionHi` fields on Product so the same item can be listed bilingually.