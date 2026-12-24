# Turnoff

A full-screen timer for conference talks, where the progress bar is the life of a star.

A star like the Sun spends most of its life on the main sequence. It then leaves at the *turnoff*, swells into a red giant, sheds its outer layers as a planetary nebula and ends as a white dwarf. Your talk does the same.

**Open it here: https://nekosuitaiyone.github.io/turnoff/**

It runs in the browser on phones, tablets and computers. There is nothing to install and no account to make.

| | Screen | Your star |
| --- | --- | --- |
| ![Green screen showing 08:40](images/green.png) | **Green.** You have time | Main sequence |
| ![Yellow screen showing 02:00](images/yellow.png) | **Yellow.** From the first warning | Subgiant, then red giant. It swells as time runs out |
| ![Red screen showing +00:32](images/red.png) | **Red.** Time is up. The timer counts the overtime | Red giant |
| ![Blue screen showing 01:20](images/blue.png) | **Blue.** Q&A | Planetary nebula. The shell expands |
| | **Red.** Q&A is over | White dwarf |

## Quick start

1. Open the page and press **Settings**.
2. Choose the talk length, the Q&A length and the warnings, then press **Done**.
3. Press **Start** when the talk begins, or tap the time.
4. Press **Start Q&A** when the speaker finishes.

Tap the time again to stop, and once more to resume. **Reset** works only while the timer is stopped, so you cannot lose the time by accident. If you pressed **Start Q&A** too early, press **Back to talk**.

## Overtime uses up the Q&A

With **Keep to the schedule** on, the session is planned to end on time. A 12 min talk with 3 min of Q&A ends 15 min after the start.

- If the talk runs over, the red giant moves into the Q&A part of the bar. The button shows how much Q&A time is left, such as `Start Q&A (2:28)`.
- If the talk ends early, the time saved goes to the Q&A.

Turn the setting off to give the Q&A its full length every time.

## Settings

<img src="images/settings.png" alt="Settings panel with talk length, Q&A length and warnings" width="300">

| Setting | Choices | At first |
| --- | --- | --- |
| Talk length | 3, 5, 10, 12, 15, 20, 30, 45 or 60 min, or any minutes and seconds | 12 min |
| Q&A length | Off, 2, 3, 5 or 10 min, or any minutes and seconds | 3 min |
| Keep to the schedule | On or off | On |
| Start Q&A automatically | On or off. When off, the timer counts overtime until you press **Start Q&A** | Off |
| Warnings | 1, 3 or 5 min before the talk ends, or custom times. Up to 6 | 5 min and 1 min |
| Bell | On or off for each warning, for the end of the talk and for the end of the Q&A | Off |

The first bell rings once, the next one twice, and so on. Bells that are off are not counted. For the usual one, two and three rings, turn on the bell for one warning, the end of the talk and the end of the Q&A.

## Keyboard

| Key | Action |
| --- | --- |
| `Space` | Start or stop |
| `Q` | Start Q&A, or go back to the talk |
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
| `turnoff.html` | The whole timer, in one file. You can download it and open it offline |
| `index.html` | Sends visitors of the short address to `turnoff.html` |
| `images/` | Screenshots for this page |
| `licenses/` | License of the embedded font |

There is no build step. Edit `turnoff.html` and open it in a browser to see the change.

## 日本語

学会発表用のタイマーです。進み具合のバーが、太陽のような星の一生になっています。名前は、星が主系列を離れる「転向点(turnoff)」から取りました。上のURLを開くだけで、スマホ、iPad、PCで使えます。

- 発表中は緑(主系列星)、最初の警告で黄色(膨らんで赤色巨星へ)、時間切れで赤になり、超過時間を数えます。
- 「Start Q&A」を押すと青(惑星状星雲)になり、質疑の残り時間に変わります。質疑が終わると白色矮星になります。
- 「Keep to the schedule」がオンなら、発表が延びた分だけ質疑が短くなり、全体は予定どおりに終わります。
- 「Settings」で発表と質疑の時間、警告のタイミング、ベルのオン・オフを決められます。

## Credits

The digits use [Barlow Condensed](https://github.com/jpt/barlow), under the [SIL Open Font License 1.1](licenses/BarlowCondensed-OFL.txt).
