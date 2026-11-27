# Autobought CRM

The sales pipeline for **signing dealerships**. It sits next to the lead bank
and dealer portal (`autobought-lead-bank-v2`): ads bring in dealer leads, Mike
works them, and a signed dealer is handed to the lead bank with a portal login,
their categories, lead areas and monthly quota, and a welcome email.

Node 22 + Express + SQLite (one file), plain HTML pages. The same stack as the
lead bank, so the same person can look after both.

```
Meta Instant Form ─┐                     ┌─ text + email Mike (Twilio / Resend)
                   ├─► inbox ─► intake ──┤
autobought.ca/     │   (stored    │      └─ "I'm shopping for a vehicle"
dealers (Jotform) ─┘    first)    │          └─► lead bank consumer funnel
                                  ▼
   New ─► Tried to contact ─► Contacted ─► Working ─► Signed ─► lead bank: dealer, contracts,
                                  │            │          │       portal login, welcome email
                                  └── Lost (reason)       └─► Meta CAPI "Signed"
                                               └─► Meta CAPI "Working"
```

## Screens

| Page | What it's for |
|---|---|
| **Leads** (`/index.html`) | One table, stage filter tabs, A/B filter, search. Shows how many signed dealers already cover the lead's area, minutes to first contact (or how long it has been waiting), and a Call button. Average time to first contact at the top. Becomes cards on a phone. |
| **Lead** (`/lead.html?id=`) | Tap-to-call, details, a map of where they are and which signed dealers already cover that spot, stage buttons (Lost asks for a reason, Signed asks for the deal and its lead areas), call/text/email/note log, activity history, where it came from, what was sent to Meta, and the deal + handoff status. |
| **Clients** (`/clients.html`) | Signed dealers as accounts, in tabs: **Active**, **Working** (prospects being worked, with an estimated value from the leads/month they asked for at your average price per lead, and days in Working), **Paused**, **Cancelled**. Per client: monthly value, lifetime value (every month billed since they started), collected, how long they've been a client, payment status, last activity, account manager, Call button. Totals across the top: active clients, monthly value, average client value, lifetime value, pipeline. A signed dealer's own page shows the same customer value at the top. |
| **Coverage map** (`/map.html`) | Canada with every signed dealer's areas: provinces shaded by how many dealers take them, radius circles, dealer leads as pins. Click anywhere to see who covers it; click a dealer to highlight their areas; filter by category. |
| **Overview** (`/dashboard.html`) | **Admins only.** Monthly targets against actuals (with a pace marker), the month's accounting (billed, collected by Stripe, ad spend, commission, margin, leads delivered), dealer accounts (leads sent vs quota, payment status, commission per dealer), commission by account manager, a 12-month trend, the ads breakdown (A vs B, by ad, date filter) and team settings. |

## How each part works

**1. Intake.** Every webhook delivery is written to `inbox` before anything
else, then processed. If processing fails (Meta's API down, an expired token)
the scheduler retries it, so a lead is never lost to a bad minute. Meta and
Jotform retries of the same submission are recognised and ignored.

- **A, Instant Form.** Meta's webhook only carries a lead id; the answers plus
  campaign, ad set and ad are fetched from the Graph API.
- **B, landing page.** Jotform's own webhook. The form for the new lander is
  *Autobought Dealer Partner Program* (Jotform 263114714910046), with hidden
  fields `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`
  and `fbclid` that Jotform fills from the page's URL. When embedding it on the
  lander, pass the page's query string through to the form (Jotform's embed
  does this when the parameter names match the fields' unique names; check
  them under each hidden field's *Advanced › Field Details*). Fields are recognised from the
  question labels (both the *Check AutoBought Lead Availability* and *AutoBought
  Dealer Inquiry* forms map correctly). Campaign and ad come from UTM hidden
  fields: add hidden fields named `utm_source`, `utm_medium`, `utm_campaign`,
  `utm_content`, `utm_term` to the form and have Jotform prefill them from the
  URL. In the ad, set URL parameters such as
  `utm_source=facebook&utm_campaign={{campaign.name}}&utm_term={{adset.name}}&utm_content={{ad.id}}`
  so each lead is credited to the exact ad.
- **Duplicates** merge on phone (digits only, with or without the leading 1)
  or email. The merged lead keeps its first source and ad credit, gains any
  fields it was missing, shows "×2", and Mike is alerted again ("submitted AGAIN").
- **Shoppers.** A role of "I'm shopping for a vehicle" never becomes a dealer
  lead: it is posted to the lead bank's webhook into `CONSUMER_FUNNEL_ID`.

**2. Speed to lead.** Everyone with *Text me new leads* on (Dashboard › Team)
gets a text and an email the moment a lead lands: name, dealership, city, role,
phone, a tap-to-call link and a link to the lead. First contact is recorded
the first time a call, text or email is logged (tapping Call logs one), or when
the lead is moved to Tried to contact / Contacted / Working / Signed. Logging a
call, text or email on a New lead moves it to Tried to contact; move it on to
Contacted once you've actually reached them. Minutes are measured from
when the person submitted.

**3. Pipeline.** New, Tried to contact, Contacted, Working, Signed, Lost. **Signed is final**: a signed lead can't be moved to another stage (they've signed and paid). If a dealer pauses or leaves, change the deal's status instead, which affects billing and the coverage map. Lost requires one of:
Not a dealer, Wrong person, Not interested, Went with competitor, No response,
Other (Other needs a note). Every change, note, call and system event is in the
lead's activity log.

**4. Ad cost.** Once a day (and from the *Sync spend* button) the last week of
spend per ad per day is pulled from the Insights API; Meta revises recent days,
so they are re-pulled. Each ad is A or B from its ad set's destination
(Instant Form = A, website = B); the dashboard lets you correct one. Cost per
Working / Signed means spend on the leads created in the date range divided by
how many of those leads went on to Working / Signed.

**5. Conversions API.** Reaching Working and Signed each sends one event
(`action_source: system_generated`, `event_source: crm`) matched on the Meta
lead id plus hashed email, phone, name and city. `event_id` is fixed per lead
and stage, so retries and moving a lead back and forth never double count.
Uses `META_DATASET_ID` / `META_CAPI_TOKEN`, the same names the dealer portal's
CAPI setup uses; `src/capi.js` has no CRM-specific dependencies beyond the
`db` module and can be dropped into the portal. In Events Manager, set the
dataset up for *conversion leads* and pick **Signed** (or Working) as the
optimisation event.

**6. Lead areas and coverage.** When a dealer signs, you pick where they want
leads from on a map, the way Meta's location targeting works: whole provinces
(click to toggle) and/or a city plus a radius (search a town or click the map,
then drag the radius). Dealers can overlap: nothing is ever "taken". Each lead
is placed on the map from its city (40 Canadian cities and their nearby towns
are built in; anything else is looked up with the free Open-Meteo geocoder and
remembered), so its page shows which signed dealers already cover that spot,
and whether any of them sell the same category. Areas can be changed later from
the deal ("Edit areas").

The lead bank only filters by province, so it receives the provinces the areas
cover (a radius sends its province); the exact areas are written in the
dealer's note there. Province shapes: Natural Earth via `sane-topojson` (MIT,
`public/geo/`). Map: Leaflet (bundled in `public/vendor/`) on CARTO's light
OpenStreetMap tiles.

**7. Signed → portal.** The Signed form takes the package, price, categories
with monthly quotas, lead areas (on a map), account manager and portal email. The CRM then,
through the lead bank's own staff API:
1. creates the dealer (contact details, account manager, start date, and the
   provinces their lead areas cover, so the lead bank only sends them local leads),
2. sets a contract per category (RV/Marine → `rv`, see `LEADBANK_CATEGORY_MAP`)
   with the monthly quota and Essential/Application,
3. creates their dealer portal login with a temporary password,
4. emails the welcome (portal link, login, password, package, lead areas),
   BCC'd to the account manager.

Each step is remembered, so if one fails the lead shows **Retry handoff** and
carries on where it stopped (no duplicate dealers). If the welcome email has to
be resent, a fresh password is issued, because the first one was never stored.

**Payments (Stripe).** With `STRIPE_SECRET_KEY` set, signing a dealer creates a
Stripe Checkout link for a monthly subscription (leads/month × price per lead,
CAD). From the deal panel: **Text link to dealer** (they pay on their phone by
card, Apple Pay or Google Pay), **Email link**, **Copy link**, or **Take payment
now**, which opens Stripe so you can key in their card while you're on the call.
Their portal login is only created once Stripe confirms payment
(`HANDOFF_AFTER_PAYMENT`, on by default); a button lets you hand off without
waiting. Stripe's webhook keeps each deal's status current (paid, payment
failed, cancelled) and records every paid invoice for the Overview's
"Collected" figure. Turn on `STRIPE_AUTOMATIC_TAX` once Stripe Tax is set up for
GST/HST. Tap-to-pay on a phone (card held against the phone) would need a
native app and Stripe Terminal; it isn't built.

**8. Deals and commission.** Per signed dealer: package, leads/month, price per
lead, monthly value (leads × price unless set), start date, status
(active/paused/cancelled), account manager and commission rate (copied from the
account manager when signed; Mike = 20%). Commission isn't part of signing:
it's set on the Overview, per account manager (Team) and per dealer (Dealer
accounts), and only admins can change it. The
revenue report counts a deal in every month from its start date until its end
date. Pausing stops it counting from the current month on; months already past
are unchanged. Months are billed in full (no part-month proration).

Not built, on purpose: automated follow-up sequences.

## Run it locally

```bash
cd autobought-crm
npm install
npm run add-user -- --email you@autobought.ca --name "You" --password "at-least-10-chars" --admin
npm run add-user -- --email mike@autobought.ca --name Mike --password "..." --phone 7805550100 --commission 0.2 --notify
npm start                          # http://localhost:3100
npm test                           # end-to-end, with Meta / Twilio / Resend / lead bank faked
```

To try it with made-up data (an empty `DATA_DIR` only):

```bash
DATA_DIR=./demo-data npm run demo   # 15 leads, 3 signed dealers, 30 days of ad spend
DATA_DIR=./demo-data npm start      # rory@autobought.ca / demo-password-1 (admin), mike@... (rep)
```

Send yourself a test lead:

```bash
curl -X POST localhost:3100/webhooks/lead -H 'x-webhook-secret: <WEBHOOK_SECRET>' \
  -H 'content-type: application/json' \
  -d '{"source":"B","name":"Test Dealer","phone":"7805550142","email":"t@test.ca","city":"Red Deer","dealership":"Test Motors","sells":"used cars","leads_wanted":"20"}'
```

## Deploy (Railway)

Live setup: Railway project **autobought-crm** (its own project, separate from
the lead bank and portal), service `crm`, deploying `main` of this repo, volume
`crm-data` at `/data`, served at **https://crm.autobought.ca**. Pushes to
`main` deploy.

1. New service from this repo (build `npm ci`, start `npm start`, healthcheck
   `/healthz`; `railway.json` has the same). Add a volume mounted at `/data`
   and set `DATA_DIR=/data`.
2. Set the variables in `.env.example`. At minimum: `NODE_ENV`, `APP_URL`,
   `DATA_DIR`, `BOOTSTRAP_ADMIN_*` for the first boot.
3. In the lead bank, create a **staff** login for the CRM (Settings › Users) and
   put it in `LEADBANK_EMAIL` / `LEADBANK_PASSWORD`. Create (or choose) the
   consumer funnel shoppers should go to and set `CONSUMER_FUNNEL_ID`.
   For Stripe, add the webhook endpoint listed in `.env.example`.
4. Point the Meta leadgen webhook and the Jotform webhook at the CRM (URLs in
   `.env.example`). If Zapier currently sends dealer leads anywhere, switch
   that off once these are live, or the CRM will just merge the duplicates.
5. Sign in, open Dashboard › Team, and make sure Mike has his mobile number and
   *Text me new leads* ticked.

## Importing existing dealers from the portal

Overview › **Import clients from the portal** takes a CSV with one row per
dealer contract (template: `docs/portal-import-template.csv`):

| Column | Notes |
|---|---|
| `leadbank_dealer_id` | the dealer's id in the portal; rows with the same id are one client |
| `dealer_name`, `contact_name`, `contact_phone`, `contact_email` | |
| `portal_email` | their portal login / where leads are sent (first address used) |
| `city`, `province` | where the dealership is |
| `provinces` | provinces they take leads from, e.g. `AB;SK`; blank = their own province |
| `category` | `automotive`, `powersport`, `rv` or `trailer` (both become RV/Marine) |
| `package` | `essential` or `application` |
| `monthly_quota` | leads per month for that category |
| `distribution_mode` | `shared` or `exclusive` |
| `price_per_lead` | what they pay per lead (the portal doesn't store this) |
| `start_date` | `YYYY-MM-DD` |
| `status` | `active`, `paused` or `cancelled` |
| `account_manager` | a CRM user's name, e.g. Mike |
| `notes` | anything else |

It previews first and lists problems per dealer; nothing is saved until you
press Import. Imported dealers are marked as already set up in the portal, so
the CRM never creates them there again, and they're left out of the ad and
sign-up numbers (they weren't won through this month's ads). Importing the same
dealer twice is refused.

## Demo mode and going live

The hosted copy currently runs with fictional demo data: `SEED_DEMO=true` loads
it on first boot into an empty database, with both demo logins using the
password in `DEMO_PASSWORD`. Seeding never sends texts or emails or calls Meta,
Stripe or the lead bank, whatever keys are set.

To go live: remove `SEED_DEMO` and `DEMO_PASSWORD`, start from an empty
database (delete `/data/crm.db*` on the volume, or attach a fresh volume), set
`BOOTSTRAP_ADMIN_EMAIL` / `BOOTSTRAP_ADMIN_PASSWORD` for the first real admin,
then add the integration keys.

## API

Webhooks: `GET/POST /webhooks/meta`, `POST /webhooks/jotform?secret=`, `POST /webhooks/stripe`, `POST /webhooks/lead`.
Staff (cookie session): `/api/leads`, `/api/leads/:id` (GET, PATCH),
`/api/leads/:id/stage`, `/api/leads/:id/activities`, `/api/leads/:id/handoff`,
`/api/deals/:id`, `/api/dashboard`, `/api/ads/sync`, `/api/ads/:id/source`,
`/api/revenue?month=`, `/api/overview?month=`, `/api/targets` (PUT), `/api/deals/:id/payment-link`, `/api/map`, `/api/geocode?q=`, `/api/deals/:id/areas` (PUT), `/api/users`.
