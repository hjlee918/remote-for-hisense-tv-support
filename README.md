# Remote for Hisense TV

Support page for **Remote for Hisense TV**, a Stream Deck plugin that controls Hisense smart TVs: remote buttons, power, volume, typing text, and Stream Deck + dials. It works with Hisense **Fire TV**, **Roku TV** and **Google TV** models. Hisense VIDAA models aren't supported.

## Get help

- **Found a bug?** [Open a bug report](../../issues/new?template=bug_report.yml).
- **Have an idea?** [Suggest a feature](../../issues/new?template=feature_request.yml).

Please search [existing issues](../../issues) first.

## Requirements

- Windows 10 or later, or macOS 12 or later.
- Stream Deck 7.1 or later.
- A Hisense Fire TV (for example the US E6, QD6 and U6 series) Roku TV (for example the US R6 and R7 series) or Google TV (for example the US U7, U8 and U9 series) on the same network as the computer.

## Setup

**Fire TV**

1. **Turn on ADB debugging on the TV** (once): go to **Settings → My Fire TV → About**, select the TV's name 7 times until it says you're a developer, then go back to **My Fire TV → Developer Options** and turn **ADB debugging** on. This is Amazon's own setting for controlling a Fire TV from a computer on your network.
2. Drag any **Remote for Hisense TV** action onto a key, for example **Remote Button**.
3. In its settings, click **Search**, choose your TV, and click **Pair**. If nothing is found, type the TV's IP address and click **Search** again. The IP address is in **Settings → My Fire TV → About → Network**.
4. On the TV, tick **Always allow from this computer** and choose **Allow**.
5. Choose what the key does. Add more keys for other actions; they all share the pairing.

**Roku TV**

1. Drag any **Remote for Hisense TV** action onto a key, for example **Remote Button**.
2. In its settings, click **Search**, choose your TV, and click **Pair**. Nothing appears on the TV: Roku TVs accept commands from your home network without pairing. If nothing is found, type the TV's IP address (**Settings → Network → About**) and click **Search** again.
3. Choose what the key does. The button list shows only the buttons a Roku TV has.

**Google TV**

1. Drag any **Remote for Hisense TV** action onto a key, for example **Remote Button**.
2. In its settings, click **Search**, choose your TV, and click **Pair**. If nothing is found, type the TV's IP address (**Settings → Network & Internet →** your network) and click **Search** again.
3. A 6-character code appears on the TV. Type it into the key's settings and click **OK**.
4. Choose what the key does.

On a Google TV, typing text works with letters, digits and common symbols (not accented letters).

Roku TVs don't tell other devices their volume, so on a Roku TV the volume keys and dial change the volume without showing the level, and **Set level** isn't available.

**More than one TV?** Click **Add TV** in any key's settings and pair it the same way. Each key or dial then has a **Control** menu for choosing its TV; the first TV paired is the default.

## The actions

| Action | What it does |
|---|---|
| **Remote Button** | Any button of the TV's remote: arrows, OK, Back, Home, Menu, Settings, Search, playback, volume, mute, inputs (the input list, or HDMI 1–4), Live TV, guide, channels, color buttons, numbers and more. Can also type text into a search field. Optional **Hold** and **Double press** commands. |
| **Power** | Power on / off, power on, or power off. A green dot shows when the TV is on. |
| **Volume** | Volume up or down (hold to repeat), mute, or a set level. The key shows the TV's volume. |
| **TV Dial** (Stream Deck +) | Volume, channels, navigation, playback or inputs. Turn for volume and press to mute; turn to move and press for OK; or turn through HDMI 1–4 and press to switch. The touch strip shows the volume or the input. |

## Troubleshooting

- **Search says "ADB off":** turn on ADB debugging on the Fire TV (see Setup).
- **Google TV: keys say "Pair again":** the TV forgot this computer (for example after a reset). Click **Forget** and pair again.
- **Roku TV: pairing fails, or keys say "Not allowed":** on the TV, go to **Settings → System → Advanced system settings → Control by mobile apps → Network access** and choose **Default**.
- **Search finds nothing:** make sure the TV is on and on the same network as the computer, then enter its IP address and search again. Some routers and mesh Wi-Fi systems block automatic discovery.
- **No question appears on the TV, or pairing fails:** wake the TV fully and try **Pair** again. If you chose **Deny** by mistake, pair again and choose **Allow**.
- **Keys say "Pair again":** the TV no longer knows this computer, for example after a reset or after you revoked access in Developer Options. Click **Forget** and pair again.
- **Keys say "TV is off" while the TV is on:** the TV's IP address may have changed. Reserve a fixed IP address for the TV in your router, then click **Forget** and pair again.
- **The Channels dial does nothing:** channel up and down only work while a live TV app (antenna or a channel app) is on screen.
- **Power on doesn't work:** on a Roku TV, turn on **Settings → System → Power → Fast TV start**. Some TVs can't be woken over the network once they've been off for a while. Waking also needs the computer and the TV on the same network.
- **Windows asks whether to allow network access:** choose **Allow** so the plugin can find and control your TV on your local network.

When reporting a bug, attach the latest log from:

- **macOS:** `~/Library/Application Support/com.elgato.StreamDeck/Plugins/com.johnlee.hisensetvremote.sdPlugin/logs/`
- **Windows:** `%APPDATA%\Elgato\StreamDeck\Plugins\com.johnlee.hisensetvremote.sdPlugin\logs\`

## Privacy

The plugin collects no personal data. It connects only to your TV, on your local network. See the [Privacy Policy](PRIVACY.md).

## Open-source software

The plugin includes open-source software; see `THIRD_PARTY_NOTICES.txt` inside the plugin.

---

Hisense is a registered trademark of Hisense Co., Ltd. Amazon, Fire, Fire TV and all related logos are trademarks of Amazon.com, Inc. or its affiliates. Roku and Roku TV are trademarks of Roku, Inc. Google TV and Android TV are trademarks of Google LLC. This plugin is not affiliated with, sponsored by, or endorsed by Hisense, Amazon, Roku or Google.
