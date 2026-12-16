# NextDNS denylists: stop the iPhone from snapping back

When you change an iPhone's location, iOS can still ask Apple's location server where it is, using nearby Wi-Fi and cell towers, and then pull you back to your real position. Blocking those lookups with [NextDNS](https://nextdns.io) (the free plan is enough) stops it.

Two lists:

- **[denylist-full.txt](denylist-full.txt)**: the most reliable while playing. It cuts Apple off completely, so App Store, iCloud, Apple ID sign-in, push notifications and system updates won't work while it's on, and some other sites that use Akamai may not load. Turn it off when you're done.
- **[denylist-light.txt](denylist-light.txt)**: blocks only Apple's location servers. App Store and iCloud keep working. Good for everyday use.

Never block `*.nextdns.io`, or NextDNS itself stops working. With the light list, also leave `*.ls.apple.com` alone (Apple Maps tiles and search, not location).

## Setup on iPhone

1. Install NextDNS from the App Store, open it and create a free account (or sign in).
2. Settings › General › VPN & Device Management › DNS: select NextDNS. The app's "Finish DNS Setup" screen walks you through it.
3. In the NextDNS app, swipe left on the home screen, scroll down and tap **All profile settings**.
4. Open the **Denylist** tab and add each domain from one of the lists. A domain also blocks all its subdomains.
5. Open `test.nextdns.io` in Safari. It's working only if you see `"status": "ok"`. Check again on every new Wi-Fi network.

## Full list

| Domain | What it is |
|---|---|
| `gs-loc.apple.com` | Apple Wi-Fi / cell-tower positioning (the key one) |
| `apple.com` | All Apple services, location included |
| `akadns.net` | DNS aliases Apple services (including location) resolve through |
| `akamai.net` | Akamai CDN used by Apple (also used by many other sites) |
| `edgekey.net` | Akamai edge network used by some Apple services |
| `apple-dns.net` | Apple DNS load balancing |
| `aaplimg.com` | Apple image and asset CDN |
| `mzstatic.com` | App Store and iTunes assets |
| `icloud.com` | iCloud |
| `iphone-service.com` | iPhone activation and device services |
| `bluedot.is.autonavi.com` | The server Apple positioning uses in mainland China |

## Light list

| Domain | What it is |
|---|---|
| `gs-loc.apple.com` | Apple Wi-Fi / cell-tower positioning (the key one) |
| `gs-loc-cn.apple.com` | Apple positioning (mainland China) |
| `bluedot.is.autonavi.com` | The server Apple positioning uses in mainland China |
| `gs-loc.ls-apple.com.akadns.net` | Alias of the domains above |
| `gs-loc-new.ls-apple.com.akadns.net` | Alias of the domains above |
| `gs-loc-cn.ls-apple.com.akadns.net` | Alias of the domains above |

## What it can't fix

Map apps (Google Maps and the like) with "Always" location access run their own network positioning through their own servers. Set them to "While Using the App" or "Never" in Settings › Privacy & Security › Location Services.

More fixes by symptom: [weareflyer.com/fix-location](https://weareflyer.com/fix-location)
