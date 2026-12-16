<p align="center">
  <img src="https://dl.weareflyer.com/site/github/2026-12/logo.png" width="96" alt="WeAreFlyer logo">
</p>

<h1 align="center">WeAreFlyer</h1>

<p align="center">
  iPhone location changer for Pokémon GO — docs, demos and free resources.<br>
  <b>English</b> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a>
</p>

WeAreFlyer is a Pokémon GO spoofer for iPhone. It changes the iPhone's location over Bluetooth from a Mac, Windows PC or Android phone, so there's no jailbreak and nothing to install on the iPhone. This repository has the app's documentation, short demos and a few resources that are useful whichever location tool you use.

## Demo

Screen recordings of the game on an iPhone next to WeAreFlyer on a computer.

<table>
  <tr>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/teleport.gif" width="220" alt="Teleport in Pokémon GO"><br>Teleport</td>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/goplus-v2.gif" width="220" alt="Virtual GO Plus"><br>Virtual GO Plus</td>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/routes-joystick.gif" width="220" alt="Routes and joystick"><br>Routes and joystick</td>
  </tr>
</table>

## Free resources in this repo

| Folder | What's inside |
|---|---|
| [`gpx/`](gpx) | Walking loops in Central Park, Ueno Park, Marina Bay and Sydney's Circular Quay, as standard GPX files. |
| [`nextdns/`](nextdns) | Two NextDNS denylists that stop iOS from pulling your location back, with setup steps. |
| [`data/`](data) | Teleport cooldown by distance as [CSV](data/cooldown.csv) and [JSON](data/cooldown.json) (community estimates). |

## Features

- **Teleport** to any place by clicking the map, searching or pasting coordinates. The distance and cooldown are shown before you go.
- **Joystick** walking with the keyboard or an on-screen ring, at walk, bike or car speed.
- **Routes**: drop several points or import a GPX file; loop them or walk there and back.
- **Virtual GO Plus** on the computer or Android phone: catches and spins while you walk, with separate switches and a catch-rate count.
- **Scan** a spot for live Pokémon, raids and quests without moving, then fly or walk there.
- **Auto farming**: build a walking route through good Pokémon or the shortest loop through nearby PokéStops.
- **Up to 3 iPhones** from one computer.
- 7 languages: English, 日本語, 简体中文, 한국어, Español, Français, Deutsch.

## Getting started

You need an iPhone and a Mac, Windows 10/11 PC or Android phone with Bluetooth.

1. Download WeAreFlyer for [Mac](https://weareflyer.com/download/mac), [Windows](https://weareflyer.com/download/windows) or [Android](https://weareflyer.com/download/android).
2. Sign in with Discord and pair your iPhone once over Bluetooth.
3. Pick a place on the map and fly or walk there.

Full steps for each platform: [Quick start](https://weareflyer.com/quick-start) · [Compatibility](https://weareflyer.com/compatibility)

## FAQ

**Do I need to jailbreak the iPhone?** No. WeAreFlyer runs on the computer or Android phone and talks to the iPhone over Bluetooth.

**My location snaps back. Why?** iOS checks your position with Apple's location servers using nearby Wi-Fi. See [`nextdns/`](nextdns) and the [troubleshooting guide](https://weareflyer.com/fix-location).

**How long should I wait after a long jump?** See [`data/cooldown.csv`](data/cooldown.csv). WeAreFlyer also counts it down for you.

**Is my location uploaded?** No. Locations are generated on your own device.

**Is it risk-free?** No location tool is. Respect the cooldown, walk at realistic speeds and don't hop between continents.

More: [weareflyer.com/faq](https://weareflyer.com/faq) · Questions: [Discussions](../../discussions) or [Discord](https://discord.gg/kWRRspduz7)

## About

The app is closed source and is distributed only through [weareflyer.com](https://weareflyer.com/download). Files in `gpx/`, `nextdns/` and `data/` are free to use; GPX map data © OpenStreetMap contributors (ODbL).

<sub>WeAreFlyer is an independent product and is not affiliated with, endorsed or sponsored by Niantic, The Pokémon Company or Nintendo. All trademarks belong to their owners.</sub>
