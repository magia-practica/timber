# Timber

Timber is a countdown timer that lives in your Mac's menu bar. Type the minutes, press Return, and a band of color stretches across the menu bar and shrinks as the time runs out. More at [magia-practica.github.io/timber](https://magia-practica.github.io/timber/).

## Requirements

macOS 14 Sonoma or later.

## Install

**Download:** grab the latest `Timber-<version>.dmg` from the [Releases page](https://github.com/magia-practica/timber/releases/latest), open it, and drag Timber to your Applications folder.

**Homebrew:**

```sh
brew install --cask magia-practica/tap/timber
```

Update with `brew upgrade --cask timber`.

## Trial and price

Your first 10 timers are free, at any length. After that, timers without a license stop at 2 minutes. A license is a one-time purchase through [Polar](https://buy.polar.sh/polar_cl_iKAe0uY5GD9KwBtzU5ueWkV8EUSjUV5ztKQjt1Wmn1Y); enter the key in Timber's Settings, under License.

## Permissions

- **Notifications (optional).** Timber asks the first time you start a timer, so it can tell you when time is up. Without it the menu bar band still runs.

## Privacy

The only network use is the Polar license check. There is no analytics or crash reporting. Timers, presets and settings stay on your Mac.

## Uninstall

Choose **Quit Timber** in its menu bar popover, then delete Timber from your Applications folder. If you installed with Homebrew, run:

```sh
brew uninstall --cask timber
```

## Support

Questions, bugs or ideas? Please open an issue on this repository's [Issues](https://github.com/magia-practica/timber/issues) page.
