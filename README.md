# Rain (DWD)

It works with either of two HACS integrations: [DWD Precipitation Forecast](https://github.com/stoppegp/ha-dwd-precipitation-forecast)
(tile **Rain**) or [DWD Precipitation](https://github.com/Hoffmann77/ha-dwd-precipitation) (tile **Rain (DWD
Precipitation)**).

When it rains in the next two hours, from a DWD precipitation forecast sensor in Home Assistant: the icon in a circle
that turns blue while it rains or will within the hour, a sentence such as "In 25 min. it rains for 20 min." or "No
rain in the next two hours", the rain now in mm/h, and under it the forecast of the next two hours as bars (light rain
blue, a downpour purple).

## Set up

1. Have a [DWD precipitation forecast sensor](https://github.com/stoppegp/ha-dwd-precipitation-forecast) in Home Assistant whose attributes are `next_start`, `next_end`,
   `next_length` (minutes) and `forecast` (a time and a rain rate in mm/h for every five minutes), such as
   `sensor.dwd_precipitation_forecast_home`. Its state is the rain now.
2. In Tessera, open **Plugins**, **Add with a link**, and paste the link of this repository. Add the plugin to a
   screen; the screen builds.
3. In **Layout**, place the **Rain** tile (2 x 1 or wider) and choose the sensor in its inspector. Only sensors with a
   `forecast` are offered.

### With DWD Precipitation

1. Have [DWD Precipitation](https://github.com/Hoffmann77/ha-dwd-precipitation) set up for your place, and turn on
   **extra state attributes** in its options. Only then does its binary sensor "Precipitation expected" carry the
   forecast as `forecast_5min`.
2. Add the plugin as above, place the **Rain (DWD Precipitation)** tile and choose that binary sensor. Only entities
   with `forecast_5min` are offered.
3. The tile reads when the rain starts and stops from the five-minute forecast: any rain above 0 mm/h counts, so it can
   differ from the integration's own start and end sensors, which use its threshold.

## Options

- **Show the chart**: the bars under the words, where the tile has room for them.
- **Forecast step** (tile **Rain** only): the minutes between two values of the forecast, 5 for the DWD nowcast.

## Good to know

- The tile counts down on the screen's own clock; the sensor brings a new forecast every five minutes.
- The chart starts at the first value of the forecast, which the sensor keeps at now.
- It uses no service of its own: everything comes from the sensor in Home Assistant.

## A hobby project

This plugin is a private, non-commercial hobby project. I build and maintain it in my spare time and share it
free of charge as open source under the [MIT License](LICENSE). It is free and will stay free: there is no paid
version, no paid feature and no paid support.

Bug reports and ideas are welcome, but please keep in mind:

- There is no support and no guaranteed response time. I answer when I find the time, which can take days or weeks.
- Not every request gets built. I add what fits the plugin and what I can keep working over time.
- Pull requests are welcome; for a larger change, open an issue first so we can agree on the way.

### No warranty, no liability

The plugin is provided "as is", without any warranty and without guaranteed support, updates or fixes. You use it at
your own risk. To the extent permitted by law, I accept no liability for any damage or data loss resulting from its
use. The full terms are in the [MIT License](LICENSE).

### Buy me a coffee

If the plugin is useful to you and you would like to say thanks, you are welcome to buy me a coffee. A donation is
entirely voluntary: it is a thank-you, not a payment. It does not buy support, features, a response time or any other
service, and the plugin stays exactly the same for everyone, whether they donate or not.

[![Buy me a coffee](https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=hflocki&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff)](https://www.buymeacoffee.com/hflocki)

☕ [buymeacoffee.com/hflocki](https://www.buymeacoffee.com/hflocki)
