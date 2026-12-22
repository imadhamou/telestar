# NEXUS Remote

Android phone remote for Android TVs (phone: Android 8.0 or newer).

## Status
- Network code: 13 automated tests passed against MOCK TVs.
- Phone app (screens, Android APIs): NOT yet compiled. The first GitHub build is its first compile.
- Telstar TX50M6: NOTHING verified on the real TV.

## 1. Build the APK (free, nothing to install)
1. Unzip this project on a computer.
2. On github.com create an account, then New repository (Private is fine).
3. Click "uploading an existing file", drag in everything INSIDE the NexusRemote folder, then Commit.
4. Check that `.github/workflows/build.yml` is in the file list. If not (some computers hide it),
   use Add file > Create new file, type that exact path as the name, and paste the file's contents.
5. Open the Actions tab and wait for "Build APK". If there is no run, pick it and press "Run workflow".
6. Green tick: open the run, download `NexusRemote-debug-apk`, unzip it.
7. Red cross: open the failed step, copy the lines starting with `e:` or `What went wrong`,
   and send them to Claude.

Android Studio also works: File > Open > this folder, then Build > Build APK(s).

## 2. Install
Copy `app-debug.apk` to the phone, tap it, and allow "Install unknown apps" for that file manager.

## 3. Prepare the TV (menu names vary)
1. Settings > About: press "Build number" 7 times.
2. Settings > Developer options: turn on "Network debugging", "ADB debugging" or "USB debugging".
3. Put phone and TV on the same Wi-Fi.

## 4. Connect
Open the app and press "Search for TV".
- "Use Android TV Remote": a 6 character code appears on the TV; type it in the app.
- "Use Network debugging (ADB)": on the TV tick "Always allow", then Allow (60 seconds).

Security: with debugging on, other devices on your Wi-Fi can ask for access, and ADB traffic is not
encrypted. Use it only at home, never forward port 5555 on the router, and turn debugging off
if you stop using the app.

## Protocols
| Method | Needs | Pairing | Status for TX50M6 |
|---|---|---|---|
| Android TV Remote v2 (6466/6467) | Google's remote service on the TV | Code on TV | Unknown; often absent on uncertified TVs |
| ADB over network (5555) | Debugging enabled | Approve on TV | Unknown; depends on the TV's menus and firmware |
| EShare | Proprietary, no public documentation found or searched in depth | - | Not implemented |

## Testing report
Passed (mock TVs, run on a Linux computer): message encoding and bad input, private-network-only
scanning, device identification, text quoting, ADB connect/keys/text, ADB first-time approval,
refused approval, reconnect after a dropped link, unreachable TV, Android TV pairing, Android TV
key sending, changed TV certificate.

Not tested: the screens, Android Keystore keys, mDNS and SSDP discovery, Wi-Fi change handling,
sound and vibration, installation, and every feature on a real TV.

## Verified TV features
None yet.

## Limitations
- No mouse pointer or two-finger gestures: swipes send arrow keys.
- ADB can be slow on a 1 GB TV, and types English letters, digits and symbols only (no Arabic or accents).
- Power can turn the TV off but usually cannot wake it, since the network sleeps.
- A key being sent does not mean the TV acts on it (Channel and Menu often do nothing).
- Newer "Wireless debugging" with a pairing code (Android 11+) is not supported.
- No long-press, Bluetooth or infrared control. No signed release APK.
- Library versions are a known compatible set from late 2024, not the newest.
