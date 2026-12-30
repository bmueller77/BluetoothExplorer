# Bluetooth Explorer

[Deutsch](README.md) | **English**

An Android app that shows what a Bluetooth device sends: readings, states and button presses. It recognises known devices
by itself. For unknown ones it helps you find out, step by step, which number means what.

## Download

| Version | File | SHA-256 |
|---|---|---|
| 0.36.28.8 | [Bluetooth-Explorer-0.36.28.8.apk](https://raw.githubusercontent.com/bmueller77/BluetoothExplorer/main/apk/Bluetooth-Explorer-0.36.28.8.apk) | `b7664fb8a599135e3a8332e7be1a02dea9cb04a9638b8bd952d3453cd1492593` |

As of 2026-12-30. Requires Android 8.0 or newer and a phone with Bluetooth LE. The app is in German if your phone is set to
German, otherwise in English.

## Guide

The same guide is also in the app, behind the question mark at the top right.

### 1. Install

1. Tap the file name above. Your phone downloads the file.
2. Open the file. If Android asks, allow installation from this source.
3. Open the app and allow access to nearby devices. Without this permission it cannot find anything. Up to Android 11 the
   phone asks for location instead. The app itself does not evaluate it.

### 2. Connect a device

1. Switch the device on and hold it close to the phone.
2. Close the manufacturer's app completely. Many devices only talk to one app at a time.
3. Tap the device in the list or on the radar.
4. Some devices have to be paired once, for example blood glucose meters. The app then tells you what to do. If the device
   shows a code, enter or confirm it on the phone.

Is your device missing from the list? Tap “My device is not in the list”.

Under “Devices nearby” you switch between “List” and “Radar”. The radar shows this phone in the middle and three rings: near, medium and far. The distance is estimated from the signal strength; Bluetooth does not know a direction, so the angle means nothing. The search ends after 30 seconds. With “Keep scanning” it continues, and the radar moves along as you walk around. That uses more battery. It only runs while the start page is visible. Tap the heading “Your devices” to collapse or expand your own devices.

### 3. Read values

If the app knows the device, it shows its values right away. It fetches stored readings by
itself from blood glucose meters with the standard Bluetooth service. With body scales, depending on the model, you first
choose who is standing on the scale, a memory slot, or tap “Sign in and measure”.

If nothing arrives, let the device measure something or press one of its buttons.

### 4. Set up an unknown device

1. Tap “Set up now” and choose the kind of device.
2. Follow the steps. For example, you put something on the scale and enter the number you see there.
3. After two or more numbers the app usually finds the right place. Check that its value matches the display.
4. From then on the value appears every time you connect. You can change its name under “Rename or delete functions”.

Use “Set up something new” to add switches, sliders and buttons, as far as the device allows it.

### 5. Take a closer look

- **Show all values of the device:** every number the device is sending. Whatever changes is highlighted in colour.
- **Search for values and date:** you enter a number or a date from the display, and the app looks for it in the data.
- **Check the device's clock:** compares the clock with the phone. On some devices you can also set it. This only appears
  for devices whose clock the app knows.
- **For experts:** channels, raw data, your own functions and commands, and the report.

> **⚠️ Caution: expert area.** These channels and commands are normally locked. What a device does with them is often undocumented. A wrong command can change settings, erase data or permanently damage the device. Use this at your own risk and only with devices you own. The developer accepts no responsibility for damage of any kind.

When you open a locked channel, the app shows this warning once per connection. Before every command to such a channel it asks again.

### 6. Share settings

Once you have set up a device, you can pass on its settings as text using “Export”. On the other phone, copy
the text and tap “Paste settings (JSON)”. Only accept settings from sources you trust: they can also contain commands for
the device.

### 7. Update

Under “Updates” in the menu at the top right of the start page, the app looks for a new version, downloads it and checks it. Android asks once more before installing.
The devices you have set up are kept. If you like, the app searches by itself when you open it, at most once a day. This is
switched off at first.

### 8. If something does not work

- **Device not found:** Is it switched on? Many devices switch off after a minute. Is the battery full? Is it still
  connected to another app or phone?
- **No connection:** Switch the device off and on again. If that does not help, remove the pairing in the phone's Bluetooth settings and pair again.
- **No values arrive:** Some devices only talk encrypted or only to the manufacturer's app.
- **Report a problem:** Under “For experts” there is “View and send report”. Addresses are shortened; the serial number is hidden as long as you keep the “Anonymise serial number” box ticked. Your readings are included, though. So do not post it publicly, not even here under “Issues”.

## Devices the app knows

**Scales**
- Arboleaf kitchen scale (QN-KS): weight, tare, change unit, switch off
- CK829BLE kitchen scale (LFSc): weight (listening only)
- Beurer BF 990 and BF 500 \*: weight and body values, read and set the clock
- Soehnle Shape Sense Connect Lite \*: weight and body values, read and set the clock
- Arboleaf CS10P (QN-Scale) \*: weight and body values
- Omron HBF-222T, HBF-227T, HBF-228T, HBF-230T, HBF-702T, KRD-703T, BCM-500 and VIVA \*: stored measurements

**Blood glucose meters**
- Beurer GL 49: stored measurements, read and set the clock
- GlucoCheck Gold \*: stored measurements, read and set the clock
- Sinocare “SN-2L…” \*: set the clock only
- Other meters with the standard Bluetooth service \*: stored measurements

**Other**
- Arboleaf tape measure (QN-Tape): length and button
- Anker Prime power bank (A1340): battery, temperature, power of each port
- Philips Hue lamp \*: switch, brightness, colours
- Devices with the standard clock service \*: read the clock, set it if the device allows it
- Devices with the standard heart rate service, such as Galaxy Fit3: live pulse

\* Built according to the protocol description, not yet confirmed in this app with a real device.

**Smart home (listening only, no connection)**
- Shelly BLU H&T (SBHT-…) \*: temperature, humidity, light, battery
- Shelly BLU Button (SBBT-…) \*: button press, battery
- Other sensors in the BTHome format \*: the same values, if they are sent unencrypted
- SwitchBot Bot \*: mode, state, battery

**Recognised only (controlled over Wi-Fi, not over Bluetooth)**
- SwitchBot Hub Mini, Govee lamps, LaMetric Time, Shelly Gen4, and Samsung TVs and monitors \*: no reading and no control over Bluetooth

You can set up many other devices yourself.

## Privacy

Readings and settings stay on your phone unless you share them yourself. There is no account and no advertising. The app only uses the internet to look
for updates: it then loads the file `latest.json` and, if you want it, the new version from GitHub. It does not send any
readings or device data. As with any website, GitHub sees your internet address.

The app is not a medical device. Body values from scales are estimates. For decisions about your health, rely on the
display of the measuring device and on your doctor's advice.

## Check authenticity

All versions are signed with the same key. SHA-256 of the certificate:
`ddc9ef241298d091c9fba0fed36a7c1c8a9c5629ea0c6971f2cfc0875e785376`

## Support

Bluetooth Explorer is my hobby project. You can use it free of charge and without ads. If you like it, I would appreciate a
small contribution towards the development work.

<p align="center">
  <a href="https://share.wero-wallet.eu/p/1/c/0LzxYZn5NY"><img src="docs/img/support-wero.png" height="200" alt="Wero"></a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://buymeacoffee.com/bmueller77"><img src="docs/img/support-buymeacoffee.png" height="200" alt="Buy Me a Coffee"></a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://paypal.me/BjoernMuellerFFM"><img src="docs/img/support-paypal.png" height="200" alt="PayPal"></a>
</p>

This is voluntary and gives you no advantages in the app. There is no donation receipt.
