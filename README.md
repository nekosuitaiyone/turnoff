# Talk timer

A full-screen countdown timer for conference talks. The color of the whole screen tells you how you are doing, so a glance from the podium is enough.

**Open it here: https://nekosuitaiyone.github.io/talk-timer/**

It runs in the browser on phones, tablets and computers. There is nothing to install and no account to make.

| Time left | Warning | Time is up |
| --- | --- | --- |
| ![Green screen showing 12:34](images/green.png) | ![Yellow screen showing 03:20](images/yellow.png) | ![Red screen showing +01:13](images/red.png) |

## How it works

1. The screen is **green** while you have time.
2. It turns **yellow** at your first warning. The screen flashes at each warning.
3. It turns **red** when time is up. The timer then becomes a stopwatch and counts the overtime, such as `+01:13`.

## Quick start

1. Open the page and press **Settings**.
2. Choose the talk length and the warnings, then press **Done**.
3. Press **Start** when the talk begins, or tap the time.

Tap the time again to stop, and once more to resume. **Reset** works only while the timer is stopped, so you cannot lose the time by accident.

## Settings

<img src="images/settings.png" alt="Settings panel with talk length, warnings and bell switches" width="300">

| Setting | Choices | At first |
| --- | --- | --- |
| Talk length | 3, 5, 10, 12, 15, 20, 30, 45 or 60 min, or any minutes and seconds | 15 min |
| Warnings | 1, 3 or 5 min before the end, or custom times. Up to 6 | 5 min and 1 min |
| Bell | On or off for each warning, and for time up | Off |

The first bell rings once, the next one twice, and so on. Warnings with the bell off are not counted.

## Keyboard

| Key | Action |
| --- | --- |
| `Space` | Start or stop |
| `R` | Reset (while stopped) |
| `F` | Full screen |

## Before your talk

- **Screen:** The timer asks the device to keep the screen on. If the device refuses, a message appears. Turn off auto-lock in that case.
- **Bell:** Press **Test bell** in Settings to check the volume. An iPhone in silent mode may stay quiet.
- **Reload:** The settings and the running time are saved in your browser. If the page reloads during a talk, the timer carries on. Tap the screen once outside the time to allow the bell again.
- **Full screen:** The **Full screen** button is hidden on devices that do not support it, such as iPhones. Add the page to the Home Screen there instead.

## Privacy

Your settings and times stay in your own browser and are not sent anywhere. The page is hosted on GitHub Pages and loads one font from Google Fonts.

## Files

| File | Contents |
| --- | --- |
| `talk-timer.html` | The whole timer, in one file. You can download it and open it offline |
| `index.html` | Sends visitors of the short address to `talk-timer.html` |
| `images/` | Screenshots for this page |
| `licenses/` | License of the embedded font |

There is no build step. Edit `talk-timer.html` and open it in a browser to see the change.

## 日本語

学会発表用のタイマーです。上のURLを開くだけで、スマホ、iPad、PCで使えます。

- 残り時間があるうちは緑、最初の警告で黄色、時間切れで赤になります。時間切れの後は、超過時間を数えます。
- 数字をタップするか、スペースキーを押すと開始・停止します。
- 「Settings」で発表時間、警告のタイミング、警告ごとのベルのオン・オフを決められます。

## Credits

The digits use [Barlow Condensed](https://github.com/jpt/barlow), under the [SIL Open Font License 1.1](licenses/BarlowCondensed-OFL.txt).
