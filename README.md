# Saqi · ساقي

**A hardware-free irrigation advisor for Liwa's date farms.** Saqi uses the weather forecast and date palm water research to tell the farm worker exactly how long to run each valve, and follows up if the valve is opened late or left open.

Built for the **Tatweer Hackathon Edition 2, Track 1: Environment**.

> Status: in development (December 2026). Numbers below are goals, not results. Real results will be added from our pilot.

## The problem

Liwa's farms depend on groundwater that is drawn down faster than it refills and is getting saltier. Many farms still water the same amount every day of the year. UAE research reports common practice of roughly 300 litres per palm per day, while a palm's estimated water use is about 150 L/day at the summer peak and about 50 L/day in mid-winter. Smart irrigation systems exist, but they need sensors, motorised valves and English dashboards, which many family farms and their workers don't have.

> Team: check the exact figures and sources in `EXISTING_SOLUTIONS.md` before final submission.

## How Saqi works

1. **Set up in about 5 minutes:** farm location, palms per valve (zone), palm size, space per palm and a bucket test of water flow (time to fill 1 litre).
2. **Daily calculation:** litres per palm = 0.95 × light interception × reference evapotranspiration × space per palm, adjusted for rain, salty water and yesterday's over- or under-watering. Run time = litres ÷ measured flow.
3. **Reminders in the worker's language** (Arabic, Urdu, Hindi, Bengali or English): when to start, then when to close.
4. **Human error is handled:** the countdown starts when the worker taps START, not at a fixed clock time. If they don't start, Saqi nudges, then alerts the owner. If they don't stop, it repeats every 5 minutes, then alerts the owner. Extra water is subtracted from the next day.
5. **Alerts:** strong wind, extreme heat and rain.
6. **Owner dashboard:** litres used compared with the old routine, and how often waterings ran to plan.

## Who benefits

- Farm owners: lower pumping costs and healthier palms
- Farm workers: clear instructions in their own language
- Al Dhafra: less groundwater drawn down, less salt build-up

## What we measure (honestly)

- Litres used vs. the old routine, estimated from logged valve times × the flow rate measured in the bucket test (not metered)
- Waterings completed within 5 minutes of plan
- Farms and zones using Saqi

## Limits

- Savings are estimates until a flow meter is added.
- A worker must tap START and STOP; Saqi can't see the valve.
- Reminders use Telegram in the prototype. WhatsApp needs business approval and is a next step.
- Plant factors are defaults from the literature and need calibration with local agronomists.
- No dust forecast yet, only wind.

## Sustainability

Runs free on GitHub Pages, Google Sheets and Apps Script, with a free weather API. See `SUSTAINABILITY.md`.

## Tech stack

- Web app: plain HTML, CSS and JavaScript on GitHub Pages
- Backend: Google Apps Script, with Google Sheets as the database
- Weather: Open-Meteo API (evapotranspiration, temperature, wind, rain)
- Reminders: Telegram Bot API
- Tokens are stored in Apps Script settings, never in this repo

## Repository structure

- `index.html` farm setup, today's plan, savings dashboard
- `backend/Code.gs` Apps Script backend
- `SETUP.md` setup guide
- `EXISTING_SOLUTIONS.md`, `AI_TOOLS.md`, `SUSTAINABILITY.md` required notes
- `proof/` anonymized pilot data
- `partnership/` proof of partnership with a local farm or entity
- `docs/` pitch deck, demo video, screenshots

## Roadmap

- [x] Daily plan and valve timing
- [x] Late-start and late-stop handling
- [ ] Pilot on a Liwa farm
- [ ] WhatsApp reminders and voice notes
- [ ] Flow meter option for metered savings
- [ ] Dust-storm alerts

## Privacy

Chat IDs and farm data live in a private Google Sheet, not in this repo. Remove names and chat IDs from anything placed in `proof/`.

## Team

- Amal,
- Christy.

## License

MIT. Open source, as required by the Tatweer Hackathon.
