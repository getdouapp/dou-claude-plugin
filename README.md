# Dou for Claude

Dou is the booking and business app for independent service providers such as salons, therapists and trainers. This plugin connects Claude to your own Dou business so you can ask about it in plain language.

## What it does

- Read: your business profile, services, staff and hours, upcoming bookings, clients, revenue, booking counts, analytics and running costs.
- Prepare for your review: bookings, services, packages, memberships and client records. Claude returns a review link, and nothing is created until you confirm it in Dou.
- Act, with confirmation where it matters: reschedule or cancel a booking, add a client note, block calendar time, set a revenue goal, save an email campaign draft.

## Skills

Three short guides help Claude use Dou well: **weekly-review** (review last week and plan the next), **fill-quiet-slots** (find diary gaps and ways to fill them) and **win-back-clients** (find clients who went quiet and prepare a message for you to review). They only call the Dou tools above, and nothing is sent to a client unless you confirm it in Dou.

## What it connects to

The plugin declares one remote server, `https://pro.getdou.app/api/mcp`, run by Dou. It runs no code on your computer, installs no packages and reads no files or credentials from your machine. Claude sends your requests to that server, and the server returns data from your Dou account only.

## Signing in

You sign in with your own Dou account through OAuth and approve the access Claude asks for. Access follows your permissions in Dou. You can disconnect all assistant connections under Settings, AI Connections in Dou.

## Requirements

A Dou account on the Premium plan.

## Privacy and support

Privacy policy: https://getdou.app/privacy
Terms: https://getdou.app/terms
Support: https://getdou.app/support
