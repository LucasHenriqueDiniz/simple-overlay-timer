# Overlay Timer

<img src=".github/assets/in-game.webp" alt="Minecraft with two small round timers in the corner of the screen" width="100%" />

**[Download for Windows](https://github.com/LucasHenriqueDiniz/simple-overlay-timer/releases/latest)** · Timers and stopwatches that stay on top of the game. Start one with a shortcut, keep playing, and it calls you when the time is over.

- As many timers as you want, each with its icon, color, duration and shortcut
- The shortcuts work inside full screen games
- A timer can repeat by itself and warn you at intervals along the way
- Warnings by sound, by a Windows notification, or both, with your own text
- Pomodoro presets, for when there is no game
- You choose the monitor, the corner and the size

<img src=".github/assets/settings.webp" alt="The settings window over the game, with a boss timer and a pizza timer" width="100%" />

## Using it

1. Open **Settings** from the icon beside the clock. The first time, a short tour helps you make the first timer.
2. Give the timer a shortcut with Ctrl, Alt or Shift.
3. Press it to start, and again to start over. On a stopwatch, hold it to go back to zero.

`Ctrl+Alt+P` stops everything, and can be changed.

## Running it

With Node 18 or newer and Rust, on Windows:

```bash
npm install
npm run tauri dev
npm run tauri build      # makes the installer
```

It is a [Tauri 2](https://tauri.app) app with React and TypeScript. [TODO.md](TODO.md) has what comes next.

## License

[MIT](LICENSE)
