# Breeze Campus Crew

A clickable prototype of a campus ambassador platform for Breeze Airways. It combines an ambassador app in the spirit of SocialLadder with a social listening dashboard in the spirit of Dash Social.

**Live demo:** https://breeze-campus-crew.vercel.app

> Prototype for discussion. This is not an official Breeze Airways tool, and all names and numbers are sample data. Breeze, BreezePoints and Breezy Rewards are trademarks of Breeze Airways.

![Altitude dashboard](screenshots/altitude.png)

## The idea

College ambassadors earn real BreezePoints for posting about Breeze on Instagram, TikTok and X. The app shows those points as **altitude**: 1 ft for every BreezePoint earned. Ambassadors climb through five tiers (Ground, Takeoff, Climb, Cruising and Stratosphere), compete individually and as a campus, and spend their points on flights and crew gear. Spending never lowers their altitude.

The copy plays on Breeze's "nice" voice: "Seriously nice climb, Maya.", "Post something nice." and "Nice people, posting about nice places."

## Two views

The prototype has two views. Switch between them from the profile menu in the top right, or press `\` on a keyboard.

**Ambassador view**
- **Altitude:** a climb chart of the season, with a projected date for the next tier
- **Challenges:** challenges shown as boarding passes, each with a brief, hashtags and a post-link submission form
- **Leaderboard:** every ambassador's points over time on a sky chart, plus campuses drawn as hot air balloons at their altitude
- **Rewards:** tiers drawn as layers of sky with perks at each level, and a crew store
- **Messages:** announcements, an all-ambassador channel, campus channels and DMs with the Breeze team
- **My posts:** each submitted post with its reach and engagement

**Breeze team view**
- **Overview:** reach, engagement rate, estimated media value and weekly reach
- **Social feed:** every ambassador post across platforms, filterable by platform, campus and challenge
- **Review queue:** automatic checks for tags and disclosure, approve with a bonus, or reject with a reason
- **Challenges:** a challenge builder with a live preview
- **Campuses:** campus stats and rosters

Everything is connected. If an ambassador submits a post and the team approves it, the ambassador's altitude, tier progress, leaderboard rank and notifications all update.

## Screenshots

| | |
|---|---|
| ![Leaderboard: ambassadors](screenshots/leaderboard-ambassadors.png) | ![Leaderboard: campuses](screenshots/leaderboard-campuses.png) |
| ![Rewards](screenshots/rewards.png) | ![Challenges](screenshots/challenges.png) |
| ![Team overview](screenshots/team-overview.png) | ![Social feed](screenshots/team-social-feed.png) |

<img src="screenshots/mobile-altitude.png" alt="Altitude on a phone" width="320">

## How it's built

- One self-contained `index.html` file, using plain HTML, CSS and JavaScript with no framework and no build step
- Charts, post images and illustrations are drawn in SVG by the page itself, so there are no image assets
- Breeze's brand system: Poppins for headings, Open Sans for text, navy `#001633` text, Breeze blue `#1F74DF` and pale blue `#ECF4FF`
- Responsive from phone to laptop
- Hosted on Vercel

## Run it locally

Download `index.html` and open it in a browser.

Demo data resets when the page reloads, or from the profile menu under "Reset demo data."
