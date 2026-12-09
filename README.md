# Kannu (കണ്ണ്) v3: walking assistant for blind people

Kannu is a free web app that turns a phone camera into a guide for blind and low-vision people. It watches the path ahead and speaks through a Bluetooth headset. It is made for **completely blind users**: **Malayalam by default** (English on request), short spoken phrases, clock directions, and the whole screen works as one big button.

No app install, no account, no server. It runs fully in the phone's browser.

## Features

| Mode | What it does |
|---|---|
| **Walk (നടത്തം)** | Warns about obstacles in your path using clock direction and distance: "കസേര. നേരെ മുന്നിൽ. 1.5 മീറ്റർ." If something is very close it says "നിൽക്കൂ" (stop) and vibrates. It also announces nearby vehicles. |
| **Find (തിരയൽ)** | Say "കുപ്പി കണ്ടെത്തുക" (find bottle). When the object is far, Kannu gives its clock direction and distance. When it is within reach, it **guides your hand**: "ഇടത്തേക്ക്… മുകളിലേക്ക്…" (left… up…), then "നിൽക്കൂ. കുപ്പി നേരെ മുന്നിൽ. 60 സെന്റിമീറ്റർ. കൈ നീട്ടുക" (stop, bottle straight ahead, 60 cm, reach out). A beep plays in the left or right ear and speeds up as you aim at the object. |
| **Read (വായന)** | Reads printed Malayalam and English text aloud. |
| **Money (പണം)** | Identifies Indian rupee notes (₹10 to ₹2000). |
| **Describe** | Tap in Walk or Find mode to hear the four nearest things, each with clock direction and distance. |

### Exact distance and direction
- **Clock directions:** 12 o'clock = straight ahead (നേരെ മുന്നിൽ), then 10, 11, 1 and 2 o'clock (മണി ദിശയിൽ).
- **Distance in metres and centimetres:** combines two methods:
  1. how big the object looks compared with its real size
  2. for things standing on the floor, the angle down to where the object touches the floor, using the phone's tilt sensor and the height the phone is held at

  Readings are smoothed over several frames so the numbers don't jump.
- **More reliable finding:** a more accurate detection model loads in the background for Find and Describe, and an object must be seen in two frames in a row before Kannu speaks about it.
- **One-time calibration (done by a sighted helper):** say "അളവ് ശരിയാക്കുക" (or press `c` on a laptop). Have a person stand exactly 2 metres in front of the phone, hold the phone the way the blind user will, and tap. This corrects distances for that phone.

## Controls (made to be used without seeing the screen)

| Action | Gesture | Headset button | Voice |
|---|---|---|---|
| Describe / read / check note | Single tap anywhere | Previous track | "What is in front" / "മുന്നിൽ എന്താണ്" |
| Next mode | Double tap | Next track | "Walking mode", "Read", "Check money" |
| Give a voice command | Press and hold, or shake the phone | Play / pause | — |
| Find an object | — | — | "Find my phone" / "കുപ്പി കണ്ടെത്തുക" |
| Language | — | — | "Malayalam" / "English" |
| Pause / resume | — | — | "Stop" / "Start" |
| Speech speed | — | — | "പതുക്കെ" / "വേഗം" (slower / faster) |
| Calibrate distance | — | — | "അളവ് ശരിയാക്കുക" |
| Help | — | — | "Help" / "സഹായം" |

Starting: tap **anywhere** on the screen.

Laptop testing keys: `Space` = tap / start, `n` = next mode, `v` = voice, `l` = language, `h` = help, `c` = calibrate.
To open in English, add `?lang=en` to the link.

## Audio controls, keyboard and screen readers (v3)

**Big buttons on screen** (at least 64 px tall, high contrast, with Malayalam and English labels):

| Row 1 | Row 2 |
|---|---|
| 👁 Describe / 📖 Read / 💵 Check note (changes with the mode) · 🔄 Change mode · 🎤 Speak | ⏸ Pause / ▶ Play · 🔁 Repeat · 🐢 Slower · 🐇 Faster · ⏹ Stop speaking |

- **Pause** stops talking and stops the automatic warnings. **Play** resumes them and repeats what was interrupted.
- **Repeat** says the last message again.
- The speed you choose is saved on the phone.

**Keyboard shortcuts** (for laptops and Bluetooth keyboards):

| Key | Action | Key | Action |
|---|---|---|---|
| Space | Describe / read / check note | P | Pause / play |
| N | Next mode | R | Repeat |
| V | Voice command | − / + | Slower / faster |
| 1–4 | Walk / Find / Read / Money | Esc or S | Stop speaking |
| J | Search jobs | L | Switch language |
| H | Help (includes the shortcuts) | C | Calibrate |

**Screen readers (TalkBack / VoiceOver / NVDA):**
- Every button has a spoken label and a keyboard shortcut (`aria-keyshortcuts`).
- The Play/Pause button reports its state (`aria-pressed`).
- The status text is **not** a live region, because Kannu already speaks every message itself and otherwise the user would hear it twice.
- With TalkBack on, swipe to the buttons and double tap them. The tap, hold and shake gestures on the camera area are meant for use without TalkBack.

**New voice commands:**
- "ഈ പേജ് വായിക്കുക" / "read this page": reads the printed page in front of the camera
- "വീണ്ടും പറയുക" / "repeat"
- "നിർത്തുക" / "pause" · "തുടരുക" / "play"
- "ഡ്രൈവർ ജോലി തിരയുക" / "search driver jobs in Kochi": opens a Google job search for that job. Results are read with TalkBack. Press back to return to Kannu. Say just "ജോലി" / "jobs" and Kannu will ask which job.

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
- Distances are estimates (usually within about 20–30% after calibration). Clock directions cover only what the camera can see, roughly 10 to 2 o'clock.
- It cannot find keys, wallets or other objects outside its 80 types yet.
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
