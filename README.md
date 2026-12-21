# From one Rapido ride to a product proposal

An independent product-management case study by **Dinesh Sundrani** (M.S. Entrepreneurship, IIT Madras).

On 20 Dec 2026, on a Rapido bike taxi, my Captain kept tapping away Uber and Ola ride requests while riding. Focus Ride is built for bike taxis first: the phone sits on the handlebar, so every tap is a hand off the bars at speed. This site shows how I took that moment through 12 stops of product thinking to **Focus Ride**, a fix Rapido can ship on its own.

**Live site:** https://focus-ride-case-study.vercel.app
**Resume:** [View on Google Drive](https://drive.google.com/file/d/1Mq4L6l6EkmQQOhnbOcXetcEZ7HgBL8z1/view?usp=sharing)
**LinkedIn:** [dinesh-sundrani](https://www.linkedin.com/in/dinesh-sundrani-1258551b4/)

## The problem

Uber and Ola don't know a Captain is on a Rapido trip, so they treat him as free and keep sending requests. The alerts beep and cover his map, and he taps them away without reading them, while moving. Every one of those taps takes his eyes off the road.

## The solution: Focus Ride

Captains touch the phone only when the wheels stop.

1. **Pickup (stopped):** one card offers to take the Captain offline on other apps for this trip. Skipping is just as easy.
2. **Driving (moving):** no Rapido sound and nothing covers the map. Directions are spoken.
3. **About 2 minutes before drop (stopped):** a voice prompt brings him back online, and the next Rapido ride is accepted with a 1-second hold, never a tap.
4. **Drop:** a last back-online reminder if needed; the rider can flag phone use in one tap.

A request that arrives mid-trip is one he cannot take anyway, so focusing costs him almost nothing and Rapido pays nothing.

## What's on the site

| Section | What it shows |
| --- | --- |
| What one glance costs | Interactive calculator and animation: metres driven blind per alert, per trip and per day |
| Thinking path | 12 stops, each with the framework used, what I learned and what I decided, including three points where I changed my mind |
| Solution | The trip drawn as a road: green where the vehicle is stopped, red where it's moving |
| Try the prototype | A working phone prototype: drive one trip as things are today, then with Focus Ride, and compare taps, blind metres and mistaken accepts |
| Screens | Six low-fidelity wireframes of the Captain app and the rider view |
| PRD essentials | Why now, RICE comparison of five options, MVP scope, north star, guardrails, test plan and decision rules |
| Resume | Experience, education and the referral ask |

## Frameworks used

Field observation, blameless postmortem and 5 Whys, Jobs to be Done, stakeholder mapping, How Might We, brainstorming with inversion and SCAMPER, prior-art and competitive research, research synthesis, ICE and RICE prioritisation, assumption testing, north star and guardrail metrics, discovery planning with the Mom Test and a concierge MVP.

## Tech

A single static `index.html` with inline CSS and plain JavaScript. No build step and no dependencies apart from Google Fonts.

- **Run locally:** open `index.html` in a browser.
- **Deploy:** import this repository on [Vercel](https://vercel.com) with the framework preset set to "Other". Every push to `main` redeploys.
- **Edit text:** all copy is plain HTML in `index.html`.

## Disclaimer

Independent product proposal. Not affiliated with or endorsed by Rapido. Public figures on the site link to their sources; RICE inputs, speeds and alert counts are my own estimates.
