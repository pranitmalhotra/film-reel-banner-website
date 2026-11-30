# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS/JS with no build step, hosted on GitHub Pages.

The user is supplying an HTML file as the starting point for the website. It has not been received yet.

## Users

People on X/Twitter who already use Claude or another agent and want a film-reel profile banner. Their job on the website is to understand what it does and leave installing it.

## Product Purpose

film-reel-banner is an open-source agent skill that plays a whole film in an X/Twitter profile banner, one strip of film per day. This project is its website. Success means a visitor installs the skill.

## Positioning

The banner advances every day, and each day opens on the frame where the previous day's strip ended, so anyone who visits the profile daily watches the film go by.

## Operating Context

- The user gives their agent a video (attached, by path, or from the Downloads folder) and asks for a film-reel banner.
- The agent checks the film's rights status once, asks about trimming logos and credits, builds every banner, shows a preview (days 1–2 and the last two) for approval, posts Day 1 while the user watches, then schedules the daily advance.
- Install routes: a zip from GitHub Releases uploaded to the Claude app; `npx skills add pranitmalhotra/film-reel-banner`; or the Claude Code plugin (`/plugin marketplace add pranitmalhotra/film-reel-banner`, then `/plugin install film-reel-banner@film-reel-banner`).

## Capabilities and Constraints

- Banners are 1500×500, styled as 35mm still film, with an optional `DAY 002 / 007` label.
- Frames per banner and run length are chosen automatically from the film's aspect ratio and length. A typical copy of *Nosferatu* runs about 70 days.
- Film look is on by default; a clean look is available.
- A missed or failed day shifts the end date; nothing is skipped. Repeated failures raise a warning.
- Requires `ffmpeg`, Python 3.9+, Pillow and NumPy to build, and a browser the agent can drive while signed in to X/Twitter.
- Made for public-domain films or films the user has the rights to share. The project supplies no films and gives no legal advice.
- Source of truth for product facts: `../film-reel-banner` (README, `skills/film-reel-banner/`, CHANGELOG). Version 1.3.1 as of 2026-12-01.

## Brand Commitments

- Name: film-reel-banner.
- Existing tagline: "A whole film, one strip a day, in your X/Twitter banner."
- Write "X/Twitter".
- MIT license.

## Evidence on Hand

- `../film-reel-banner/docs/preview.jpg`: real output showing days 2 and 3 of 7 of *Steamboat Willie* (1928, US public domain).
- Public-domain film suggestions: `../film-reel-banner/skills/film-reel-banner/references/films.md`.
- No testimonials, user counts, press or case studies are on hand; do not invent them.

## Product Principles

- Show the daily continuity with real output; it is the point of the product.
- Get an agent user from understanding to installing with little effort.
- State rights limits and requirements plainly.
- Claim only what the skill does.
