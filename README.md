# Keywise Piano Teacher

A self-contained browser piano teacher with structured beginner-to-intermediate lessons, dedicated technical-skill units, matching song recommendations, original modern-style pieces, staff-notation and piano-roll reading views, adaptive repair drills, guided exercises, public-domain songs, touch input, microphone listening, MIDI input, scoring, progress tracking, and a four-stage song difficulty transition.

## Tutor structure

Keywise opens at a menu with **Home**, **Lessons**, **Songs**, and **Progress**. Lessons contain short reading steps, guided playing exercises, adaptive weak-note repair drills, and pass thresholds. Later units teach technical skills such as finger independence, thumb turning, broken-chord shapes, rhythmic precision, hand balance, position shifts, phrasing, and performance fluency. Each technical lesson links to matching songs that reinforce the same skill. Song practice uses public-domain melodies plus Keywise-original modern pieces in pop, rock, blues, ballad, and film-score styles. Players can switch between the piano-roll view and a grand-staff notation view with visual feedback. Progress is stored locally in the browser.

## Run it

Open `https://drummers792.github.io/keywise-piano-teacher/` once GitHub Pages is enabled, or open `index.html` in a browser. No build step or network dependency is required.

## Input and connection

### iPad HTML-only microphone mode
No extra app is required. Open the GitHub Pages URL in ordinary Safari, tap **Listen with mic**, and allow microphone access. Put the iPad near the piano keyboard, turn the keyboard volume up, and play one clear note at a time.

Keywise uses browser pitch recognition and is octave-tolerant in early lessons. The microphone button shows a live input percentage while listening and briefly shows the heard note name when recognition works; if it stays near 1–3% during playing, move the iPad closer or increase the keyboard volume. Microphone mode is best for the slower note-by-note levels in a quiet room; exact Bluetooth/USB MIDI remains better for fast scrolling pieces.

### Optional iPad Bluetooth MIDI path
Ordinary Safari on iPadOS does not expose Bluetooth MIDI or Web MIDI to web pages. If exact MIDI is preferred later, **Bluefy — Web BLE Browser** can provide Web Bluetooth on iPad:

1. Install [Bluefy](https://apps.apple.com/app/bluefy-web-ble-browser/id1492822055).
2. Open the GitHub Pages URL in Bluefy.
3. Put the piano keyboard into Bluetooth-MIDI pairing mode.
4. Tap **Bluetooth MIDI** in Keywise and choose the keyboard.
5. Play a key; the MIDI status should say which note Keywise heard.

The keyboard must support standard Bluetooth MIDI (BLE MIDI). If it only has USB MIDI, use the Windows laptop fallback below or a compatible USB/MIDI interface.

### Windows laptop fallback
Use Microsoft Edge or Chrome.

1. Pair the keyboard in Windows Bluetooth settings if it uses Bluetooth MIDI, or connect it by USB MIDI.
2. Open the Keywise page.
3. Choose **Windows/USB MIDI**.
4. Allow MIDI access if the browser asks.
5. Play a note on the keyboard; the status should show the MIDI device name.

If Windows does not expose the keyboard as MIDI, pairing it in the keyboard manufacturer's app first may help. USB MIDI is usually more reliable than Bluetooth MIDI on Windows.

### Direct browser Bluetooth MIDI
Use **Bluetooth MIDI** in Chrome or Edge on devices that support Web Bluetooth. Your keyboard must implement standard BLE MIDI.

## Music

The melodies are traditional or public-domain. The simple educational arrangements in this project are original.
