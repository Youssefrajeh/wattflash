# WattFlash

A home display for Ontario electricity prices, in English and Arabic. It shows the price right now, what each appliance load costs now and at peak, the weather and weather alerts, on large screens you swipe between.

**Live:** https://youssefrajeh.github.io/wattflash/

## Features

- Time-of-Use, Ultra-Low Overnight and Tiered plans, with winter and summer hours, weekends and Ontario holidays
- Shows when the price changes next, and how much you save by waiting
- Cost per load for a washer, dishwasher, dryer or any appliance you add
- Weather and alerts for any city in Ontario
- English and Arabic, with full right-to-left layout
- Works on phones, tablets and wall displays, with full screen and automatic screen changes

## Run it

Open `index.html` in a browser. There is nothing to install or build.

## Data

- Electricity prices: [Ontario Energy Board](https://www.oeb.ca/consumer-information-and-protection/electricity-rates), valid November 1, 2026 to October 31, 2027. To update them, edit `rate()` and `top_()` in `index.html`.
- Weather: [Open-Meteo](https://open-meteo.com/)
- Alerts: [Environment and Climate Change Canada](https://weather.gc.ca/)

Prices exclude delivery, tax and the Ontario Electricity Rebate. Appliance costs are estimates.
