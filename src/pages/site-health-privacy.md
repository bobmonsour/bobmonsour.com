---
layout: grid.njk
whichgrid: feature
title: Site health privacy policy
description: Privacy policy for Site health, a personal dashboard that reads Google Search Console data for sites I maintain.
keywords: privacy, Site health, Search Console
permalink: /site-health/privacy/
eleventyExcludeFromCollections: true
---

# {{ title }}

_Last updated: December 10, 2026_

Site health is a small personal tool I built to check on the websites I maintain. It runs on my own computer, inside the Claude desktop app, and is used only by me.

## What it accesses

When you sign in with Google, Site health asks for one permission: read-only access to Google Search Console (`webmasters.readonly`). It uses that to read search performance numbers (clicks, impressions, click-through rate, average position, top pages and search terms) and sitemap status for the Search Console properties the signed-in account can see.

It cannot change anything in Search Console, and it does not ask for your name, email address, contacts or any other Google data.

## Where the data goes

- Search Console data is downloaded directly from Google to the computer running the app and stored there, in a local cache file, so the dashboard opens quickly.
- The sign-in token that lets the app keep reading Search Console is stored in a file on that computer that only the signed-in user's computer account can read.
- Nothing is sent to me, to any server I run, or to any third party. The app has no analytics, advertising or tracking.

## Google API Services User Data Policy

Site health's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Removing access and data

- **Sign out** in the app moves the sign-in token to the Trash.
- You can remove Site health's access to your Google account at any time at [myaccount.google.com/permissions](https://myaccount.google.com/permissions).
- Deleting the `~/.config/sitedash` folder removes everything the app has stored.

## Contact

Questions about this policy can reach me through [my About page](/about/).
