# Privacy Policy

**Remote for Hisense TV** (Stream Deck plugin), published by Artifex.
Effective date: December 3, 2026.

## Summary

The plugin does not collect, sell, or share personal data, and it sends nothing to us. Everything stays on your local network, between your computer and your TV.

## What the plugin stores, and where

The plugin saves the following in Stream Deck's settings on your computer:

- Each TV you paired: its name, model, IP address, network (MAC) addresses, and its device identifier (the Android identifier of a Fire TV, the serial number of a Roku TV, a fingerprint of a Google TV's certificate).
- A private key the plugin makes for itself the first time you pair a Fire TV. When you choose **Allow** on the TV, the TV remembers the matching public key, so your computer can control it without asking again. The private key never leaves your computer.
- A certificate and private key the plugin makes for itself the first time you pair a Google TV. Typing the code the TV shows proves this certificate to the TV, so your computer can control it without asking again. The private key never leaves your computer.
- What you chose for each key, for example "Volume up", or text to type.

To delete this information, click **Forget** next to a TV in any key's settings, or uninstall the plugin. To also remove the plugin's access on a Fire TV, go to **Settings → My Fire TV → Developer Options** and revoke the computers allowed for ADB debugging, or turn ADB debugging off. On a Google TV, clearing the storage of the **Android TV Remote Service** app (Settings → Apps → System apps) removes every paired remote. A Roku TV keeps nothing about the plugin; its **Control by mobile apps** setting decides which devices on your network may control it.

## Network use

The plugin communicates only with TVs on your local network:

- **Search** sends standard discovery messages (SSDP) on your local network to find TVs, and asks each one whether it's a Roku TV or a Google TV, or accepts ADB connections; or it checks the IP address you enter.
- **Pair**, every key press and the keys' displays use ADB, the developer connection that Amazon documents for Fire TV, on a Roku TV, Roku's documented External Control Protocol, and on a Google TV, the Android TV Remote protocol that Google's own Google TV app uses. While a key is on your Stream Deck, the plugin asks the TV for its state every few seconds (whether it's on, its volume, and which app is on screen) so the key can show it.
- **Power on** may send a Wake-on-LAN packet on your local network. For a Google TV, the TV's network (MAC) address for this is read from your computer's own list of devices it has talked to (its ARP table).

The plugin makes no connections to the internet. It contains no analytics, tracking, or advertising, and uses no server of ours.

## Logs

Stream Deck keeps a plugin log on your computer to help diagnose problems:

- macOS: `~/Library/Application Support/com.elgato.StreamDeck/Plugins/com.johnlee.hisensetvremote.sdPlugin/logs/`
- Windows: `%APPDATA%\Elgato\StreamDeck\Plugins\com.johnlee.hisensetvremote.sdPlugin\logs\`

The log can include your TV's name and IP address and messages about commands that failed. It never includes the plugin's private key or the text you type. The log stays on your computer unless you choose to share it.

## Support requests

If you open an issue in this repository, the issue and anything you attach to it (such as a log) are **public on GitHub** and subject to [GitHub's Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). Remove anything you don't want to share before posting.

## Purchases

Purchases on the Elgato Marketplace are handled by Elgato (Corsair) and its payment processor, Stripe. We do not receive your payment details. Elgato's privacy policy and [Stripe's Privacy Policy](https://stripe.com/privacy) describe how they handle your data.

## Changes

If this policy changes, the updated version will be posted here with a new effective date.

## Contact

Questions about this policy: [open an issue](https://github.com/hjlee918/remote-for-hisense-tv-support/issues).
