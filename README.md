# Karen.com

**Someone has to complain. We'll send a professional.**

Karen.com is a mobile-first prototype for a two-sided marketplace that connects customers with consenting comedy performers for staged complaint performances at approved venues and events.

## Current prototype (v0.1)

- Customer booking flow for on-demand and scheduled requests
- Performer dashboard with online/offline availability
- Adjustable service radius
- Configurable quiet hours, evaluated using the performer's device-local time
- Accept, skip, and complete booking actions
- Local browser persistence using localStorage
- Responsive mobile-first layout

## Run locally

Open `index.html` in a modern browser, or serve this folder with any static web server.

## Important prototype limitations

This version stores demo data in the current browser only. It does **not** yet provide cross-device accounts, real performer discovery, push notifications, live location matching, payments, or a production booking backend. The customer and performer views can demonstrate the flow on the same browser.

To launch the static site with GitHub Pages, open the repository's **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/(root)**, then save.

## Safety and trust

Bookings are intended for consensual entertainment at locations where the host or venue has agreed. The service must not be used to harass, intimidate, threaten, or disrupt unsuspecting people. A production version should include identity and performer verification, clear booking boundaries, cancellation/refund policies, reporting, and safety support.

## Next engineering milestones

1. Add a shared backend and customer/performer authentication.
2. Add geospatial performer matching and configurable radius.
3. Add push notifications with quiet-hour enforcement on the server.
4. Add scheduled booking reservations and conflict prevention.
5. Add payments, payouts, reviews, moderation, and an admin dashboard.
