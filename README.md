# Kannu (കണ്ണ്): walking assistant for blind people

Kannu is a free web app that turns a phone camera into a guide for blind and low-vision people. It watches the path ahead and speaks through a Bluetooth headset, in **English or Malayalam**.

No app install, no account, no server. It runs fully in the phone's browser.

## Features

| Mode | What it does |
|---|---|
| **Walk** | Warns about obstacles in your path with direction and distance in steps ("Chair slightly left, 3 steps"). Says "Stop!" and vibrates when something is very close. Also announces vehicles nearby. |
| **Find** | Say "find bottle". Kannu beeps in your left or right ear depending on where the object is, and the beep gets higher as you point straight at it. |
| **Read** | Reads printed text aloud (signboards, labels, papers). Malayalam text works when the language is set to Malayalam. |
| **Money** | Identifies Indian rupee notes (₹10 to ₹2000) by reading the printed value. |
| **Describe** | Tap anytime in Walk or Find mode to hear everything in front of you. |

## Controls (made to be used without seeing the screen)

| Action | Gesture | Headset button | Voice |
|---|---|---|---|
| Describe / read / check note | Single tap anywhere | Previous track | "What is in front" / "മുന്നിൽ എന്താണ്" |
| Next mode | Double tap | Next track | "Walking mode", "Read", "Check money" |
| Give a voice command | Press and hold, or shake the phone | Play / pause | — |
| Find an object | — | — | "Find my phone" / "കുപ്പി കണ്ടെത്തുക" |
| Language | — | — | "Malayalam" / "English" |
| Pause / resume | — | — | "Stop" / "Start" |
| Speech speed | — | — | "Slower" / "Faster" |
| Help | — | — | "Help" / "സഹായം" |

Laptop testing keys: `Space` = tap, `n` = next mode, `v` = voice, `l` = language, `h` = help.

## How to run it

The camera only works over **HTTPS**, so host it for free on GitHub Pages:

1. Create a public GitHub repository called `kannu` and upload `index.html` and `README.md`.
2. Go to **Settings → Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. After about a minute, open `https://<your-username>.github.io/kannu/` in **Chrome on Android**.
4. Connect the Bluetooth headset, tap **Start Kannu**, and allow camera and microphone.
5. Hold the phone at chest height with the back camera facing forward (a chest strap or lanyard pouch works well).

To test on a laptop, run `python -m http.server 8000` in the folder and open `http://localhost:8000` in Chrome. Localhost is allowed to use the webcam.

**Malayalam voice:** On Android, go to Settings → Text-to-speech → Google → Install voice data → Malayalam.

## How it works

- **Object detection:** TensorFlow.js with the COCO-SSD model (80 everyday objects: people, vehicles, chairs, tables, bottles, cups, phones, bags, animals and more), running on the phone.
- **Distance:** estimated from how big the object looks compared with its usual real-world size. One step is about 0.75 m. If distances seem off on your phone, add `?calib=1.2` (farther) or `?calib=0.8` (closer) to the URL once, and it stays saved.
- **Direction:** the frame is split into five zones: left, slightly left, straight ahead, slightly right, right.
- **Text and money:** Tesseract.js OCR (English plus Malayalam).
- **Speech:** browser speech synthesis and speech recognition (Web Speech API).
- **Headset buttons:** Media Session API.

## Limitations (please read)

Kannu is a **helper, not a replacement** for a white cane or guide dog.

- It only knows 80 object types. It does **not** detect steps, potholes, open drains, walls, doors, kerbs or wires.
- Distances are estimates.
- Money detection reads printed numbers, so it can be wrong in poor light. Double-check important payments.
- Voice commands need an internet connection (Chrome's speech recognition). Detection works offline once the page has loaded.
- Best on Chrome for Android. On iPhone Safari, the headset buttons and voice commands are limited.
- With TalkBack on, gestures go to TalkBack first. Pause TalkBack while using Kannu, or use the headset button and voice commands.

## Roadmap

- [ ] Step, kerb and pothole detection (depth estimation model)
- [ ] Door and staircase detection (custom-trained model)
- [ ] Dedicated currency-note model
- [ ] Works fully offline as an installable PWA
- [ ] Android app version (Flutter)

## License

MIT: free for anyone to use and improve.

Built by Alan Godley John.
