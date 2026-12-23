# Welly weather

The forecast for Wellington, Florida, written for people with horses.

**[See today's forecast](https://lucieoken-create.github.io/wellyweather/)** · Made by [Lucie Oken](https://www.linkedin.com/in/lucieoken/)

![Wellington Weather, with a horse by a paddock fence above the current temperature](docs/readme/forecast.jpg)

*The numbers in this picture are sample weather.*

## The idea

A regular weather app tells you it's 95 degrees. This one tells you what that means at the barn. It covers one town, Wellington, and turns the forecast into a line of advice about water, footing, blankets and when to ride.

| When it's | It suggests |
| --- | --- |
| Raining | Checking the arena footing before heading out |
| 95°F or hotter | Riding early or late, and watching for heat stress |
| 45°F or colder | Blankets overnight and a slow warm-up |
| Windy, 25 mph or more | Expecting spookier horses and checking the jumps |
| High UV, 8 or more | Fly masks and shade |

You also get current conditions, an hourly view and the week ahead. The advice is a friendly nudge and doesn't replace a vet or severe weather alerts.

## How it's made

One HTML file with plain CSS and JavaScript, including the horse and fence. Weather comes from [Open-Meteo](https://open-meteo.com/), which is free and needs no API key, and refreshes every 15 minutes.

**One interesting thing:** the advice is a short list of rules checked in order, and the first match wins. That's why a rainy, windy day talks about rain.

## Run it

Open `index.html` in a browser. You need to be online to load the weather.

## Change it

In `index.html`, `LAT` and `LON` set the location and `horseAdvice` holds the rules and wording. Every push to `main` publishes to GitHub Pages.
