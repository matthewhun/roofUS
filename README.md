# roofus

test yours. protect theirs.

Class pitch project. roofus is a concept for a discreet NFC drink test strip that pairs with a phone app. Every scan can feed an anonymous, crowdsourced safety map so people can see which spots around Westwood have had reports. This repo has the working web demo, the standalone map page, the pitch deck, and the written contribution report.

Live demo: https://roofus-app.vercel.app

## What's in here

- `index.html`: the app demo. One file, no build step. Scan screen with a simulated NFC scan, safety map, profile, and a waitlist popup.
- `roofus-map.html`: standalone version of the safety map. Loads Chart.js from a CDN.
- `deck/roofus-final-deck.pdf`: the final pitch deck as presented.
- `deck/generated/`: the PowerPoint files generated along the way (first full build, the science and unit economics slide, and a set of blank card layouts).
- `docs/contribution_report.docx`: who worked on what.
- `assets/app-screenshot.png`: app screenshot used on the solution slide.

## Run it

Open `index.html` in a browser, or serve the folder with `npx serve .`

## Deploy

From the repo root:

    vercel --prod

Vercel serves `index.html` at the root and the map at `/roofus-map.html`.

## Brand

- Background: `#000000`
- Red: `#DF1917`
- App fonts: DM Sans and Bebas Neue (Google Fonts)
- Everything is lowercase, including the logo

## Team

Matthew H., Chris T., Roshan T., Iain M.

## Notes

- All report counts, venue numbers, waitlist numbers, and unit costs are placeholders made up for the class pitch. None of it is real incident data.
- The venue names on the map are real places paired with made-up counts. Label it as demo data or use fictional names before making anything public.
- The waitlist popup is front end only. It does not store emails.
- The 1 in 13 stat comes from Swan et al. (2016), "Just a Dare or Unaware? Outcomes and Motives of Drugging ('Drink Spiking') Among Students at Three College Campuses," Psychology of Violence, doi:10.1037/vio0000060. The final deck slide still credits the National Institute of Justice, which should be corrected.
