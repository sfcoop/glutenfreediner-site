---
layout: default
title: Privacy Policy
permalink: /privacy/
---

# Privacy Policy

**Gluten Free Diner**
*Last updated: April 21, 2026*

Gluten Free Diner ("the app") helps people with celiac disease and gluten sensitivity find gluten-free dining options. This page explains what information the app collects, why it collects it, and what it does with it.

We designed the app to collect as little as possible. There are no third-party analytics, tracking pixels, advertising networks, or behavioral profiling tools in the app.

## What we collect and why

### Location
- **What:** Your device's approximate location (latitude/longitude), while the app is open, and only with your explicit permission.
- **Why:** To show you restaurants near you on the map and to sort results by distance.
- **How long:** Location data is used in-memory on your device to query nearby restaurants. Your location is never stored on our servers and never shared with third parties.

### Account information
- **What:** Your email address, display name, and optional profile photo.
- **Why:** To let you sign in, attribute reviews to an identity, and let other users see who wrote a review.
- **How long:** Stored on our backend (see Supabase below) for as long as you have an account. You can delete your account at any time (see "Your rights").

### Reviews and favorites
- **What:** The text, ratings, and timestamps of reviews you write, plus the restaurants you mark as favorites.
- **Why:** Reviews are public by design — they help other gluten-free diners. Favorites are private to your account.
- **How long:** Stored for as long as you have an account, or until you delete the individual review or favorite.

### Technical logs
- **What:** Basic server logs (timestamp, endpoint, IP address) when the app contacts our backend.
- **Why:** Security monitoring, debugging, and abuse prevention.
- **How long:** Rotated out after 30 days.

## What we do NOT collect

- Contacts, calendar events, or other device content
- Microphone or audio
- Browsing activity outside the app
- Third-party login history
- Health or medical records (including anything about your celiac diagnosis)
- Payment or financial information

## Third-party services we use

The app relies on a small set of third-party services to function. Each one only receives the minimum data it needs:

| Service | What they receive | Why |
| --- | --- | --- |
| **Supabase** (supabase.com) | Account info, reviews, favorites, profile photos | Backend database and authentication |
| **Apple Maps / MapKit** | Your location (only when the map is open) | Map display and address lookup |
| **Google Sign-In** | Your Google email, only if you choose "Sign in with Google" | Optional sign-in method |
| **Apple TestFlight** (beta only) | Your Apple ID, crash reports, performance data | Beta distribution (Apple's TestFlight policy applies: [apple.com/legal/privacy](https://www.apple.com/legal/privacy)) |

We do not sell or trade any of this information.

## Children's privacy

Gluten Free Diner is not directed at children under 13. We do not knowingly collect personal information from children under 13. If you believe a child has signed up, please email us and we will delete the account.

## Your rights

You have the right to:

- **Access** the data we hold about you
- **Correct** inaccurate information
- **Delete** your account and associated data at any time
- **Export** your reviews and favorites

To exercise any of these rights, email **jay.andrew.cooper@gmail.com**. We'll respond within 30 days.

## Data retention

- Active account data: kept until you delete your account.
- Deleted account data: removed from our database within 30 days; backups are purged on a 90-day rotation.
- Server logs: 30 days.

## Security

Connections to our backend use HTTPS. Passwords are never stored — we rely on Supabase's hashed-password storage and OAuth tokens for Google sign-in. Profile photos are stored in encrypted cloud storage.

No system is perfectly secure. If we ever suffer a security breach affecting your data, we will notify affected users via the email on file within 72 hours of discovering it.

## Changes to this policy

If we materially change this policy, we will update the "Last updated" date at the top and — for material changes — send a notice to the email on your account.

## Contact

Questions about this policy or the app's data practices:

**Email:** jay.andrew.cooper@gmail.com

**Entity:** Gluten Free Diner is operated by an individual developer (not a company) at this stage. This will be updated if that changes.
