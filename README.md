# evHA: Wear OS app for your electric car, through Home Assistant

An **unofficial** Wear OS app that shows the state of your electric car and controls it from your wrist. It is not made for one brand: if your car already works in **Home Assistant (HA)**, you choose its entities once on the phone, and the watch shows exactly the functions your car has.

The app talks only to **your own Home Assistant**. It does not talk to the car directly and does not use any car maker's servers.

> **Not affiliated with, endorsed by or connected to any car manufacturer, Home Assistant or Nabu Casa.** All trademarks belong to their owners. See [Disclaimer and safety](#disclaimer-and-safety).

<img src="docs/images/main.png" width="260" alt="Main page"> <img src="docs/images/controls.png" width="260" alt="Controls page"> <img src="docs/images/charge.png" width="260" alt="Charge page">

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Requirements](#requirements)
- [Installation](#installation)
- [First-time setup](#first-time-setup)
- [Functions and entities](#functions-and-entities)
- [Voice control](#voice-control)
- [Tile and complication](#tile-and-complication)
- [Privacy](#privacy)
- [Security notes](#security-notes)
- [Disclaimer and safety](#disclaimer-and-safety)
- [Tested devices and cars](#tested-devices-and-cars)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Features

- **Works with the car you have in Home Assistant.** You pick the entities from a list on the phone. You don't type entity names.
- **Only what your car has.** A function set to **N/A** disappears from the pages, the tile and the voice commands. Empty pages disappear too.
- **Your car, your name.** Give the car a name and choose your own picture.

The app has up to five pages. Swipe left/right between them, or turn the bezel.

### 1. Main
- Battery %, range, lock status, and your car's picture and name.
- "Last data update" time. It turns amber when the car's data is more than 2 hours old.
- A red warning icon if the trunk or windows are open, or if the charge port is open while not charging.
- Lock button. Unlocking needs a second tap within about 3.5 seconds.
- Refresh button, which also wakes the car if you chose an entity for that.
- Pulsing bolt while charging.
- Microphone button for voice commands.

### 2. Controls
Big buttons for windows, trunk, charge port and door lock.

### 3. Climate
Swipe up/down inside this page:
- **Main:** interior temperature, **MAX heat**, **MAX cool**, and target temperature with − / +. Tap the temperature number to switch the A/C on or off.
- **Seat and wheel heating:** driver, passenger, rear left, rear right and steering wheel. Each tap goes to the next level.
- **Seat ventilation:** driver and passenger.

When the car is hot the ventilation page comes first, and when it is cold the heating page comes first.

### 4. Charge
Battery ring, power, current and time remaining. While charging there is a **Stop charging** button, which needs a second tap to confirm.

### 5. Settings / status
- Connection status and errors
- **Find car** (flashes the lights and sounds the horn)
- Customize the tile
- Reload data
- Vibration on/off
- **Wake function** on/off, and **Wake car on open** on/off
- Voice language
- Wake word: training and on/off (experimental)
- Connection settings
- App version

### Also included
- A **watch-face complication** (battery %).
- A **customizable tile** with 4 slots.
- **Voice commands** in 8 languages.
- Haptic feedback and per-button feedback (spinner, then a check or a cross).

## Screenshots

The screenshots show a demo car.

| Main | Controls | Charge |
|---|---|---|
| <img src="docs/images/main.png" width="220" alt="Main page"> | <img src="docs/images/controls.png" width="220" alt="Controls page"> | <img src="docs/images/charge.png" width="220" alt="Charge page"> |

| Climate | Seat and wheel heating | Seat ventilation |
|---|---|---|
| <img src="docs/images/climate-main.png" width="220" alt="Climate page"> | <img src="docs/images/climate-seats.png" width="220" alt="Seat and wheel heating"> | <img src="docs/images/climate-vent.png" width="220" alt="Seat ventilation"> |

| Settings / status | Tile |
|---|---|
| <img src="docs/images/settings.png" width="220" alt="Settings page"> | <img src="docs/images/tile.png" width="220" alt="Tile"> |

**Phone companion app**

| Setup | Choose an entity | Car picture |
|---|---|---|
| <img src="docs/images/phone-setup.png" width="240" alt="Setup on the phone"> | <img src="docs/images/phone-function.png" width="240" alt="Choosing an entity"> | <img src="docs/images/phone-picture.png" width="240" alt="Choosing the car picture"> |

## Requirements

| What | Details |
|---|---|
| Home Assistant | A running instance in which **your car already works**, through any integration. The app can only use what your integration offers. |
| HA address (URL) | An **`https://`** address that the **watch itself** can reach: Nabu Casa, DuckDNS, or your own domain. A VPN (Tailscale, WireGuard) also works, but only if the watch can actually use it. Many VPN setups only work on the phone, so test from the watch. |
| Long-lived access token | Created in HA: your profile → **Security** → **Long-lived access tokens** → Create token. |
| Watch | A **Wear OS** watch (Wear OS 3 or newer, Android 11 / API 30+). |
| Phone | Android 8 or newer, paired with the watch, for the **evHA Companion** app. It is needed to set up the car, not for daily use. |
| Way to install the watch app | A tool that can install over Wi-Fi ADB, for example the **Bugjaeger** app on the phone, or `adb` on a PC. See [Installation](#installation). |

**Not sure whether your car will work?** In Home Assistant open **Developer tools → States** and search for your car. If you see its battery, lock and so on there, the app can use them.

## Installation

Both apps share one application ID. **Install the watch APK only on the watch and the phone APK only on the phone.** If you install the wrong one on the wrong device, it replaces the other.

Download both files from the [**Releases**](../../releases) page:

- `evHA_V<version>.apk` for the **watch**
- `evHA_Companion_V<version>.apk` for the **phone**

Install both from the same release.

**Check the files (optional).** The SHA-256 checksum of each file is in the release notes. Compare it with `Get-FileHash <file>.apk` (Windows PowerShell) or `sha256sum <file>.apk` (Linux). All official releases are signed with the same key, whose certificate has this SHA-256 fingerprint:

```
ed4f74ae3c7c0c1dbf07266b4c695d138dd2cb93b4f53c123c5b92904e471628
```

### Watch (Wi-Fi ADB)
1. On the watch enable developer options. On a Galaxy Watch 4 this is **Settings → About watch → Software**, then tap **Software version** several times.
2. In **Settings → Developer options** switch on **ADB debugging** and **Debug over Wi-Fi**.
3. Choose **Pair new device**. The watch shows an IP address, a **pairing port** and a pairing code.
4. Connect the watch with your installer tool:
   - **Phone:** in Bugjaeger (or a similar ADB app), pair with the pairing code, then connect, then install the watch APK.
   - **PC:** `adb pair <ip>:<pairing-port>`, then `adb connect <ip>:<connect-port>`, then `adb install evHA_V<version>.apk`.

   Note that the **pairing port and the connect port are different.** The connect port is shown on the main "Debug over Wi-Fi" screen.
5. The app now appears in the watch's app list.
6. Switch **ADB debugging** off again when you are done.

### Phone (companion app)
Open the phone APK on the phone and install it. You may need to allow installing apps from your browser or file manager.

### Updating
Install the new version over the old one. Your settings are kept.

## First-time setup

You do this once, on the phone. Open **evHA Companion**:

1. **Connect.** Enter your Home Assistant address (`https://...`) and the long-lived token, then tap **Connect**.
2. **Choose your car.** Tap **Choose car** and pick your car from the list of HA devices. If it isn't there, search for a word that all its entities have in common, for example `leaf`. The app then suggests an entity for every function it recognizes.
3. **Name and picture (optional).** The name is shown on the watch and can also be your wake word. Choose any picture from your phone and move or zoom it into the frame.
4. **Check the functions.** Tap a function to choose another entity, to test it, or to set it to **N/A** if your car doesn't have it. **The Test buttons send a real command to your car**, and the app asks before each one.
5. Tap **Send to watch**. The watch shows "Settings updated from phone!".

That's it. The watch works on its own from now on. Keep the phone app if you want to change something later. After a change, tap **Send to watch** again.

> **Xpeng with the xpengtk integration:** the phone app recognizes it and offers a ready setup with one tap.

## Functions and entities

Every function is optional. If your car has separate entities for opening and closing something, you can choose them separately.

| Group | Functions | Entities you can use |
|---|---|---|
| Status | Battery level, range, last data update | `sensor` |
| | Wake the car | `button`, `switch`, `script`, ... |
| Doors, trunk, windows, charge port | One entity that does both, **or** separate entities for open, close and status | `lock`, `cover`, `switch`, `button`, `script`, ... Status: also `sensor`, `binary_sensor` |
| Find car | Horn, flash lights | `button`, `switch`, `script`, ... Lights: also `light` |
| Climate | Air conditioning (with target temperature if it is a `climate` entity) | `climate`, `switch`, `button`, `script`, ... |
| | Interior temperature | `sensor` |
| | Max heat, max cool | `switch`, `button`, `script`, ... |
| Seats and steering wheel | Heating of 4 seats and the steering wheel, ventilation of 2 seats | `select`, `number`, `fan`, `switch`, `button`, ... |
| Charging | Is charging, cable connected | `binary_sensor`, `sensor` |
| | Power, current, time remaining | `sensor` |
| | Stop charging | `button`, `switch`, `script`, ... |

**Good to know**
- **Unusual state words:** if your car reports something the app doesn't understand (for example its own word for "charging"), you can tell the app what that word means, in the same place where you choose the entity.
- **Several window sensors:** make one group of them in Home Assistant and choose the group.
- **No status entity:** if your car has no entity for, say, the trunk's status, the app remembers the last command you sent from the watch where this is possible. It cannot know if someone opened the trunk by hand.
- **Something missing in HA?** If you can do it with a Home Assistant script, you can choose that script.

## Voice control

Tap the microphone button on the main page. Long-press it to switch the language between English, your chosen language and Automatic.

- **Languages:** English, Slovenščina, Français, Italiano, Deutsch, Dansk, Norsk, Español, plus Automatic. Choose in **Settings → Voice language**.
- **Commands:** lock, unlock, horn, lights, wake the car, open/close trunk, open/close windows, open/close charge port, stop charging, max heat on/off, max cool on/off. Examples: "lock the car", "open the trunk", "close the windows", "stop charging".
- **Unlock by voice runs immediately, without a second confirmation.** Anyone near you can say the command too. Keep that in mind.

### Wake word (experimental)
Your car's name can be a hands-free wake word. Open **Settings → Wake word** on the watch and say the name three times, so the app learns how your watch hears it. With a car called "Blue Thunder":
- "Blue Thunder" alone opens the voice dialog.
- "Blue Thunder, lock" and similar commands run at once.
- Sensitive commands (unlock, open trunk, open windows) only open the dialog, so you must say them a second time.

The name needs at least 4 letters (a to z). Longer, unusual names work best. If you change the name, train it again.

The wake word needs the **microphone permission** and only works while the app is on screen. The watch may beep each time it starts listening, and it uses more battery. It is off until you train it.

## Tile and complication

- **Complication:** shows battery % as a ring, or battery % with range as text. Tapping it opens the app. Add it from the watch-face editor.
- **Tile:** a 2×2 tile with 4 slots. Choose the widgets in **Settings → Customize Tile**: battery, range, door lock, trunk, windows, charge port, max heat, max cool, charge power, voice mic, refresh, find car, open app. Unlocking from the tile needs a second tap. A tap on the charge-port widget does nothing while a cable is plugged in.

Updating the tile or the complication **never wakes the car**.

## Privacy

**Short version: everything runs on your watch, your phone and your own Home Assistant. There is no server, account, analytics or advertising from the author of this app.**

- **What is stored on the watch:** the HA address, the token, your choice of entities, the car's name and picture, the learned wake words, and the last known values (battery, lock state and so on). They are kept in the app's private storage. The token is **not** additionally encrypted on the watch. Backups are disabled.
- **What is stored on the phone:** the same setup, with the token **encrypted** with a key in the Android Keystore.
- **How settings reach the watch:** the companion app sends them through the Wear OS Data Layer (Google Play services). The watch deletes the data item as soon as it has applied it.
- **Network:** the apps only connect to the Home Assistant address you entered. To show you the list of entities, the phone app reads the entities and devices of your Home Assistant. Nothing is sent to the author.
- **Car picture:** the phone app only gets the one picture you choose. It has no access to your other photos.
- **Microphone:**
  - The voice button uses the watch's system speech recognition. The app only receives the **recognized text**. It does not record or store audio.
  - The microphone permission is requested **only** for the experimental wake word.
  - The speech recognition itself is done by the watch's speech service (on a Galaxy Watch 4 this is Google's). It may send audio to that provider, subject to their privacy policy.
- **Permissions:** internet, vibration, wake lock, and optionally the microphone (watch). On Android 17 and newer, "Nearby devices" is requested only if your Home Assistant address is a local one.

## Security notes

- **Use `https://` only.** The app blocks plain `http://` on purpose, because the token is sent with every request and would be readable on the network. This also applies to local addresses such as `http://192.168.x.x:8123`.
- **The long-lived token is powerful.** Anyone who has it can control your Home Assistant as that user. Consider creating a **separate, non-admin HA user** just for this app and a token from it. The device list may then be unavailable, but you can still find your car by searching for a word. If the watch is lost, delete the token (HA profile → Security → Long-lived access tokens).
- **Exposing Home Assistant to the internet carries risk.** If you open it up, use a valid HTTPS certificate, strong passwords, two-factor authentication, and keep HA updated. Nabu Casa Cloud or a VPN are safer than opening ports yourself. Never expose HA over plain `http://`.
- Do not share screenshots that show your address, token or VIN.

## Disclaimer and safety

This is an **unofficial, community project**. It is **not affiliated with, authorized or endorsed by any car manufacturer, Home Assistant or Nabu Casa**. Brand names are trademarks of their respective owners and are used only to describe compatibility.

**⚠️ Use at your own risk.** The app can **unlock your car, open the trunk, open the windows, open the charge port, sound the horn, stop charging and start the climate system.** Commands can be delayed, fail, or be triggered by mistake (including by someone else's voice). The state shown on screen can be out of date, because many cars report with a delay. Waking the car repeatedly can drain its 12 V battery.

**You decide which entity belongs to which function.** Check the suggestions and test every function while you stand next to the parked car, before you rely on it.

The software is provided **"as is", without any warranty**. The author is not responsible for damage, theft, injury, battery drain or any other loss that results from using it. Only use it with a car you own or are allowed to control. Make sure the car is parked and safe before you send commands.

## Tested devices and cars

- **Watch:** developed for a round **Samsung Galaxy Watch 4**. Other Wear OS watches should work but are untested. Square screens are untested.
- **Car:** developed with an **Xpeng** (xpengtk integration). **Other cars have not been tested with a real car yet.** The suggestions are made to recognize common entity names, so please check them carefully.

Does it work with your car? Please tell us, see [Contributing](#contributing).

## Troubleshooting

| Message / symptom | What to check |
|---|---|
| `Invalid token` | Create a new long-lived token and enter it again. |
| `Can't find server` / `Can't connect` / `Server timeout` | Check the address, that the watch has internet (Wi-Fi/LTE or via the phone), and that HA is reachable from outside your home network. |
| `SSL/HTTPS error` | The certificate is not valid for that address. |
| It doesn't connect with an `http://` address | Only `https://` is allowed. |
| My car isn't in the list | Search for a word that its entities have in common, for example the model name. |
| A function has no or a wrong suggestion | Choose the entity yourself. Switch off the filters "Only my car" and "Only suitable types" to see all entities. |
| `Not found: <entity id>` | The entity no longer exists in HA, or was renamed. Choose it again on the phone and send the setup. |
| A page or button is missing | Its functions are set to N/A. |
| Values show `--` | The entity is unavailable in HA. |
| Data looks old | HA itself can be out of date. Tap the refresh button on the Main page. |
| A/C does not react | Some cars must be awake first. Wake it, then try again. |
| The phone doesn't find the watch app | Check that the watch is connected to the phone and that the watch app is installed. Open it once on the watch. |
| Phone and watch app keep replacing each other | Both share one application ID. Install each only on its own device. |

## Contributing

Suggestions and issues are welcome, especially reports about **other cars**.

When you open an issue, please include:
- your car model and year, and the Home Assistant integration you use,
- the list of your car's entities from HA (Developer tools → States),
- what the app shows and what you expected.

**Remove your VIN, location, address and token first.** Entity names can contain part of the VIN.

## License

See the [LICENSE](LICENSE) file.
