# 🌓 Smart DayNight Switcher

Calculates daily sunrise and sunset times for your location and automatically switches your Obsidian theme: light mode when the sun rises ☀️ and dark mode when it sets 🌒.

No more manual theme switching!

Sunrise and sunset are calculated on your device. Two free services are used only to guess or name your location, and nothing else is sent anywhere (see the settings for details).

## ❔️ Can it switch a bit before or after sunrise/sunset?

Yes. Set a sunrise and/or sunset offset (up to 3 hours) in the settings, e.g. to turn on dark mode 10 minutes before sunset.

## ❔️ Can I turn it off for a while?

Yes. Turn on “Pause automatic switching” in the settings, and Obsidian’s own light/dark setting applies until you turn it off. The “Pause or resume automatic switching” command does the same, and the “Set hotkey” button next to the toggle lets you give it a hotkey.

![Plugin settings tab in dark mode: status line, pause toggle, location, offsets and a seven-day sunrise and sunset schedule](docs/settings-tab.png)

## 🐛💡 Found a bug or have a feature idea?

Feel free to open an issue in [this repository](https://github.com/Andrii256/ops_obsidian_smart-day-night-switcher/issues). I’ll check it out and do my best to help!

## Credits

Sunrise and sunset are calculated with [SunCalc](https://github.com/mourner/suncalc) by Vladimir Agafonkin (BSD-2-Clause, see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)), whose formulas are based on the [Astronomy Answers](https://aa.quae.nl/en/reken/zonpositie.html) articles on the position of the sun.
