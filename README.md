# Ease Your Lease (EYL): case study

**[Get the Android app on Google Play](https://play.google.com/store/apps/details?id=in.easeyourlease.app)** · [easeyourlease.in](https://easeyourlease.in)

EYL is a home rental platform for Delhi NCR with zero brokerage. People can find a home, book a viewing, pay to reserve it, send their documents and get help after moving in, all in one app.

I'm the founder. I designed the product, directed its build and tested it on real phones, with the help of Claude Code. The product code is private, so this page covers the decisions, the engineering problems and the results.

## At a glance

| | |
|---|---|
| **My role** | Product, UX and UI design, build direction, testing, launch, SEO |
| **Live** | Android app, website, tenant and admin dashboards, shared backend |
| **In development** | iOS app in SwiftUI |
| **Prototype** | Lead CRM, on demo data |
| **Android app** | Kotlin and Jetpack Compose, about 21,000 lines |
| **Backend** | Supabase, Postgres, TypeScript functions |
| **Payments** | Razorpay: UPI and cards |

## The problem

Renting in Delhi NCR often means paying a broker, seeing a price that leaves things out, and chasing people on calls for every step after that. EYL aims to make three things clear at every point: what the home costs, whether it is really available, and what happens next.

## What the app does

| Stage | What people can do |
|---|---|
| **Find** | Browse by area, search, filter, save homes, and turn on female exclusive homes |
| **Decide** | See photos, the full cost, nearby places and commute directions, and book a viewing |
| **Book** | Pay 20% of one month's rent. The home is held for 10 minutes while they pay |
| **Move in** | Upload documents and follow each step to the day they get the keys |
| **Live** | Pay rent, get receipts, ask to extend the stay, and send support requests with photos |

## Design decisions

- **Show all the money before asking for any.** Each listing separates what is paid today, before move-in and every month after. Maintenance is labelled as separate.
- **Say when nothing was charged.** If checkout is closed or a payment fails, the app says so and shows how long the home is still held.
- **Let people look around first.** Browsing and saving homes need no account. Sign-in comes when someone books, and then returns them to the same home.
- **Always show the next step.** After booking, one tracker runs from documents to move-in. A step is only marked done when every step before it is done.

<p>
<img src="images/app-home.png" width="190" alt="EYL app home screen with search, a featured home and areas">
<img src="images/app-listing.png" width="190" alt="A listing with its rent, booking amount and details">
<img src="images/app-costs.png" width="190" alt="The full cost breakdown on a listing">
</p>

*Screens from version 1.2.3 on a Pixel 10a, in dark mode.*

## How it fits together

```mermaid
flowchart LR
  CMS[Website CMS] -- webhook --> Sync[Sync]
  Sync --> DB[(Postgres)]
  DB <--> Android[Android app]
  DB <--> iOS[iOS app]
  DB <--> Web[Website and dashboards]
  Pay[Razorpay] <--> DB
```

One backend serves every product, so the rules for prices, holds and bookings live in one place. Amounts always come from the server, never from the app.

## Engineering problems

### Two people, one home

**Risk:** two people try to pay for the same home at the same time.
**Approach:** the server places a 10-minute hold before payment starts. If someone leaves checkout, they can come back and finish while the hold lasts. After payment, the server confirms the booking, and the app keeps checking until it does.

### Two sources of truth

**Risk:** homes are edited in the website's CMS, while bookings change the database. A missed webhook would leave the app showing old details.
**Approach:** a webhook syncs each edit, and a job reconciles everything every 15 minutes. The sync never overwrites a home that is reserved.

### Filters that reset on Back

**Symptom:** people lost their search filters after opening a home and going back.
**Cause:** the filter code listened to the whole preference store, and opening a home saved "recently viewed" to that same store.
**Fix:** react only when the relevant answers change.

### A slow first moment

**Symptom:** opening a home felt slow.
**Measured on a Pixel 10a:** the first frames took 75 to 80 ms before the fix, and 9 to 31 ms after.

### Fields hidden by the keyboard

**Symptom:** on sign-in and sign-up, the keyboard covered the box people were typing in.  
**Fix:** the photos shrink to a strip when the keyboard opens, and the form scrolls the active box into view.

### No password to reset

**Symptom:** people who joined with Google never had a password, so the usual reset did not fit them.  
**Fix:** the first version let them set one in the app. The next replaced it with one button that emails a link to choose a password.

## Search and AI search

SEO work began on 30 October 2026: an audit, structured data, local renting guides, clearer titles, business listings and links.

| Website visitors from | October | November | 1 to 27 December |
|---|---|---|---|
| Search engines | 35 | 204 | **296** |
| AI assistants, including ChatGPT and Gemini | 4 | 18 | **20** |

*Source: PostHog, with internal and test accounts filtered out.*

- **Google clicks** over 28 days rose from 65 (5 November) to 108 (18 November), and appearances in results from 4,860 to 8,820.
- **Brand search:** on 30 October the site was outside Google's top 20 for its own name. By 18 November it was first.
- **What worked:** practical guides on police verification and rent agreements.
- **What hasn't yet:** as of the November review, most search visits went to guides rather than homes. Moving readers from a guide to a home is the next job.

These are early numbers from a small base.

## How I work with coding agents

1. **Write the brief:** the goal, the rules and what must not change.
2. **Review the result** against the design and the rules.
3. **Test it on a real phone.**
4. **Send it back with evidence:** a screenshot, a measurement or exact steps.

The product decisions, design and testing are mine. The app is built with the help of Claude Code.
