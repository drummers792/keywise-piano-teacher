# Keywise Piano Teacher

A self-contained browser piano teacher with public-domain songs, genre choices, touch input, MIDI input, scoring, and a four-stage difficulty transition.

## Run it

Open `index.html` in a browser, or serve the folder from any static host such as GitHub Pages. No build step or network dependency is required.

## MIDI support

### iPad + piano keyboard
Ordinary Safari on iPadOS does not expose Bluetooth MIDI or Web MIDI to web pages. Use **Bluefy — Web BLE Browser**, which implements Web Bluetooth on iPad.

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
