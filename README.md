# Don’t spill the karak

An interactive car insurance experiment from **Fintech over coffee**, set in Oman.

[Play in your browser](https://omairimaybe.github.io/dont-spill-the-karak/)

![An illustrated road in Muscat, a glass of karak on the dashboard and the question “Should one hard stop add 12 rials to your premium?”](./karak-share.jpg)

## How to play

Tap **Drive home** to begin. Hold **GO** to build speed. Lift off to slow down. Tap **BRAKE** for a gentle stop or hold for a stronger one. Slide up or down on either pedal to adjust the pressure and keep your finger still to maintain it. On a keyboard, hold the right or left arrow to accelerate or brake.

Drive home once. You’ve paid OMR 100 for this year. At home, tap **See my receipt** for your karak score, camera reading, hard stops and fictional renewal quote. **Save report** downloads an illustrated PNG.

Choose **Open the box**. The red lead is already connected. Tap a lead or drag its plug up to connect it and down to disconnect. Each change updates your quote and the prices for other drivers. On a phone, tap **See 10,000 drivers** to see how the rule works across the group. Tap a vehicle to hear about its driver.

Choose **Close the box** to compare your original renewal with the price under your new rule. See how the same rule affects a night nurse. Save your final report or try another drive.

## What the leads measure

- Red counts hard stops. The original price adds OMR 12 per hard stop. We convert this count into a model input that reproduces the first quote.
- Yellow uses time over 30 km/h after the sign, scaled to a moving hour and capped at 30 minutes. The camera is a single reading. Neither the photo nor running a red light triggers a separate charge.
- Blue uses annual distance. We assume 14,000 km for you.
- Purple uses the share of distance driven after midnight. We assume 42% for you.

The model fits its weights to 10,000 simulated profiles. A separate 10,000 profiles drive the chart and the median absolute gap between price and expected cost. No actual driving records, fines or driver identities are used.

## About the example

The drivers, car insurance prices and underlying costs are fictional. A hard brake can be necessary. This game explores what a sensor can miss, and how a rule that improves the typical estimate can still make a particular driver’s estimate worse.

## Run locally

Open `index.html` in a modern browser. All game logic, artwork and fonts are in the page. No build step, account or API key is needed. The JPEG is the social link preview. The embedded fonts include their licence notices.
