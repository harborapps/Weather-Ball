# Weather Ball

Ask the ball about the weather. It answers from 25 years of history, not a forecast.

Enter a US zip code, pick a day and a question, shake your phone, then hold it still while the answer floats up. No motion sensor? Tap the ball.

Live: https://harborapps.github.io/Weather-Ball/

## How it guesses

- Looks at the last 25 years for your date, plus the 5 days either side (about 275 days)
- Each shake pulls one of those real days, so weather that happens more often comes up more often. A day isn't repeated until you reload or change the date or zip
- Days closer to your date are likelier, and so are recent years (a year's weight halves every 12 years)
- The text under the ball gives the best overall guess and the odds
- Rain: 0.05 in or more. Snow: 0.2 in or more. Windy: gusts over 40 mph

## Data

- Weather history: [Open-Meteo](https://open-meteo.com/) (CC BY 4.0), from Copernicus ERA5. Free for non-commercial use, no key
- Zip codes: [Zippopotam.us](https://api.zippopotam.us/), with Open-Meteo's search as backup

Shaking needs an https page. One self-contained `index.html`, with no build step.

Fonts: Dela Gothic One and Golos Text, SIL Open Font License.
