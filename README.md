# Universal Meeting Keys for Stream Deck

![Universal Meeting Keys](images/cover.png)

One set of Stream Deck keys for every meeting app. Mute, camera, raise hand, share screen and leave work the same way in Microsoft Teams, Zoom, Webex, Slack huddles and Google Meet. The plugin finds the meeting you are in by itself, so there is nothing to switch when your next call is in a different app.

Available on the Elgato Marketplace. Windows 10 / 11, Stream Deck 7.6 or later. No administrator rights needed.

## The keys
| Key | What it does |
|---|---|
| **Microphone** | Mutes or unmutes you in the meeting. Red means muted. On a Stream Deck + dial: press or tap to mute, turn for the microphone level |
| **Camera** | Turns your camera on or off |
| **Raise Hand** | Raises or lowers your hand |
| **Share Screen** | Opens the meeting app's share picker so you can choose a screen or window. In Teams and Webex a second press closes the picker. In Teams, Webex and Slack the key shows *Sharing* while you share, and a press stops the share |
| **Leave Meeting** | Hold for 2 seconds to leave. A ring fills up while you hold, so a quick tap never ends your call |
| **Push to Talk** | Your microphone is on only while you hold the key (or a Stream Deck Pedal). Can be switched to push to mute |
| **Meeting Status** | A breathing live dot, the meeting app and how long the meeting has been running, with small icons for your microphone, camera, raised hand and screen share. Works on keys, Stream Deck + dials and the Stream Deck Neo info bar |

![The same keys in every meeting](images/every-app.png)

## Live state
The keys press the meeting app's own buttons, so everyone in the call sees you muted, and they read the state back from the app: mute with your mouse in the meeting window and the keys follow within half a second. The meeting window can be behind other windows or minimized.

Each state has its own look: a soft glow in the state's color, a short pop when it changes, a raised hand that waves and counts how long it has been up, a Share key that beats like a live signal (with a timer) while you share and shows a running dashed border while you pick a screen, a ring around the microphone that grows with your voice, and a blinking dot while your camera is on. Keys that have nothing to show stay still.

![Every key shows what the meeting shows](images/live-state.png)

## No accidents
- **Leave Meeting** needs a 2-second hold.
- **Push to Talk** switches back the moment you let go. Holding two Push to Talk keys (or a key and the Pedal) works too: the microphone switches back when you let go of the last one. If you unplug the Stream Deck, switch pages or quit the Stream Deck app while holding it, the microphone is muted again.
- **Release delay** (Push to Talk settings): keeps the microphone open 0.25, 0.5 or 1 second longer, so your last word isn't cut off.
- **Talking while muted**: when your microphone hears you speak while you are muted in the meeting, the microphone, Push to Talk and status keys get an amber frame and say *You are muted*. Turn it off in the Microphone key's settings.

![Leave on purpose, talk when you mean to](images/safe.png)

## Stream Deck + and Neo
The Microphone dial shows your microphone level as a bar, with a live meter inside it showing how loud the microphone hears you. Turn the dial to change the Windows microphone level (1, 2, 5 or 10% per click). The Meeting Status dial and the Neo info bar show the meeting timer with small icons for your microphone, camera, raised hand and screen share.

![Stream Deck + microphone dial](images/dial.png)

![Meeting timer on keys, dials and the Neo info bar](images/timer.png)

## Works with
| Meeting app | Notes |
|---|---|
| Microsoft Teams (new Teams desktop app) | All keys. Works while the meeting window is minimized |
| Zoom Workplace (desktop app) | All keys. If the meeting window is minimized, it shows for a moment while the key presses its button |
| Webex (desktop app) | All keys, also in Webex's small call window |
| Slack huddles (desktop app) | All keys. In a huddle where you are alone, Slack doesn't open its huddle window, so the camera can only be turned off |
| Google Meet in Chrome, or the installed Meet app | All keys while the Meet tab is in front. With the tab in the background, Chrome's floating Meet window is used for microphone, camera and leave |
| Teams, Zoom or Webex in a browser | Found as a meeting; the microphone keys mute the Windows microphone |

**Mute with**: in the Microphone and Push to Talk settings you can choose between the meeting app's own mute (default) and the Windows microphone, which mutes the microphone for every app.

## Privacy
No account, no API key, no sign-in, no browser extension. The plugin finds the meeting from which app is using your microphone, and reads and presses the meeting app's controls through Windows accessibility features. No screen capture, and nothing leaves your computer.

## Requirements
- Windows 10 or 11 (64-bit)
- Stream Deck software 7.6 or later
- The meeting app's desktop version, or Google Meet in Chrome

## Release notes

### 1.0.0
- First release: Microphone, Camera, Raise Hand, Share Screen, Leave Meeting (hold 2 s), Push to Talk and Meeting Status keys for Microsoft Teams, Zoom, Webex, Slack huddles and Google Meet; live state on every key; talking-while-muted warning; Push to Talk with the Pedal, push-to-mute mode and release delay; Stream Deck + microphone dial with level and live meter; meeting timer on keys, dials and the Neo info bar.

## Support
Open an issue on this page.

## License
Copyright © 2026 NiQzen. All rights reserved. Use of the plugin is governed by the end user license agreement in [LICENSE](LICENSE).

Microsoft Teams and Windows are trademarks of Microsoft Corporation. Zoom is a trademark of Zoom Communications, Inc. Webex is a trademark of Cisco Systems, Inc. Slack is a trademark of Slack Technologies, LLC. Google Meet is a trademark of Google LLC. Stream Deck and Elgato are trademarks of Corsair Memory, Inc. This plugin is not affiliated with, sponsored or endorsed by any of them.
