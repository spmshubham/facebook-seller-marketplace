# Tracker and dashboard

The dashboard is both the seller's analytics portal and the tracker's storage, so scheduled runs can pick up where the last one stopped.

## Set up
1. If the session offers artifact types, list them and create one from the dashboard type ("Data"), titled "Marketplace seller dashboard". Follow the type's own instructions; where they differ from this file, they win.
2. Write in one batch: `dash/meta` `{"title": "Marketplace seller dashboard"}`, the datasets below, and `files/index.html` as `{"text": <the page you write from "The dashboard page" below>}`.

Datasets, each `datasets/<id>` = `{title, description, source: {kind: "store", path: <id>}}` for ids `items`, `buyers`, `queries`, `traffic`, `runs`.

3. Give the seller the link and tell them to keep it private: it holds their selling data.

No artifact tools: keep the same collections in one local `seller-data.json` and report the metrics in chat.

## Collections
Times are ISO 8601 with offset. Money is a number; one currency per seller.

| Path | Fields |
|---|---|
| `seller/profile` | mode, savedPlaces, currency, languages, timezone, pickupWindows, meetingPlace, payments, delivery, checkEvery, quietHours, consentDate |
| `items/<id>` | title, category, status (draft, listed, pending, sold, removed), suggestedPrice, listPrice, priceSteps, floor, checkBelow, salePrice, listedAt, soldAt, location (country, city, area), meets, pickupWindows, groups, url, facts |
| `buyers/<id>` | itemId, label (first name only), channel ("Marketplace" or group name), stage (inquired, replied, negotiating, pickup_proposed, pickup_confirmed, sold), lost, firstMessageAt, firstReplyAt, followUps, noShow, scamFlag |
| `queries/<id>` | itemId, buyerId, topic, askedAt, answeredAt, answeredBy (listing, saved_answer, seller; empty while waiting) |
| `faqs/<id>` | itemId, question, answer, updatedAt |
| `traffic/<itemId>_<date>` | itemId, date, views, saves, clicks |
| `runs/<timestamp>` | at, threadsChecked, repliesSent, waitingOnSeller, errors, warning |

`stage` is the furthest step a buyer reached and never moves back; set `lost` when they drop out.

Do not store phone numbers, exact addresses, payment details or message transcripts. To update a document, read it first and pass its version.

Traffic: once a day, record what Facebook shows the seller for each listing (views or clicks, saves). Record only what is shown; leave a field out if it is not.

## Metrics and what they mean

| Metric | Definition | If weak |
|---|---|---|
| Items listed / sold | ever published / handed over and paid | |
| Sell-through rate | sold / listed | price, photos, groups |
| Median days to sell | listedAt to soldAt | price or reach |
| Price realised | sale price / list price, sold items | pricing too high or negotiation too soft |
| Buyers followed up | buyers who got a reply | |
| Queries addressed | questions answered | |
| Answered without seller | by listing or saved answer / answered | add facts to listings |
| Waiting on seller | open questions | answer them |
| Median first reply | first message to first reply | check more often |
| Chat rate | chats / views | price or first photo |
| Funnel | inquired, replied, negotiating, pickup proposed, pickup confirmed, sold | fix the biggest drop |
| Channel results | chats and sales per channel | drop groups that bring nothing |
| Health | no-shows, scam flags, run errors | |

## The dashboard page
Write one self-contained page to this layout, using the dashboard type's own components and theme. No external scripts, images or network requests. Show every value from the data as text, never as markup.

From top to bottom:
1. Title, then one line: "N of M listed items sold; open questions for you: N." With no listings, say the numbers appear after the first item is listed.
2. Four cards: items listed, buyers followed up, items sold, queries addressed.
3. "Speed and outcome" cards: sell-through, median days to sell, price realised, value sold, median hours to first reply, answered without you, waiting on you, no-shows / scam flags.
4. "Buyer funnel": one bar per stage in order; each counts the buyers who reached that stage or a later one.
5. "Traffic by item" table: item, status, days listed, views, saves, chats, chat rate. Use the latest traffic record for each item.
6. "Where buyers come from" table: channel, chats, sales.
7. Time of the last buyer check, replies sent and any warning.

Calculate metrics as the table above defines them. Show a dash where there is nothing to divide by or a value was not recorded. The page must stay readable on a phone, so let tables scroll sideways. Before sharing the link, check that the page loads with no data.
