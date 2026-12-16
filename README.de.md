<p align="center">
  <img src="https://dl.weareflyer.com/site/github/2026-12/logo.png" width="96" alt="WeAreFlyer-Logo">
</p>

<h1 align="center">WeAreFlyer</h1>

<p align="center">
  iPhone-Standortwechsler für Pokémon GO – Dokumentation, Demos und kostenlose Ressourcen.<br>
  <a href="README.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <b>Deutsch</b>
</p>

WeAreFlyer ist ein Pokémon GO Spoofer fürs iPhone. Er ändert den Standort des iPhones per Bluetooth vom Mac, Windows-PC oder Android-Handy aus – ohne Jailbreak und ohne etwas auf dem iPhone zu installieren. Dieses Repository enthält die Dokumentation der App, kurze Demos und ein paar Ressourcen, die mit jedem Standort-Tool nützlich sind.

## Demo

Aufnahmen des Spiels auf einem iPhone neben WeAreFlyer auf einem Computer.

<table>
  <tr>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/teleport.gif" width="220" alt="Teleport in Pokémon GO"><br>Teleport</td>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/goplus-v2.gif" width="220" alt="Virtuelles GO Plus"><br>Virtuelles GO Plus</td>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/routes-joystick.gif" width="220" alt="Routen und Joystick"><br>Routen und Joystick</td>
  </tr>
</table>

## Kostenlose Ressourcen in diesem Repository

| Ordner | Inhalt |
|---|---|
| [`gpx/`](gpx) | Rundwege im Central Park, Ueno-Park, an der Marina Bay und am Circular Quay (Sydney) als Standard-GPX. |
| [`nextdns/`](nextdns) | Zwei NextDNS-Sperrlisten, die verhindern, dass iOS dich zurück an deinen echten Standort holt, mit Einrichtung (Englisch). |
| [`data/`](data) | Teleport-Cooldown nach Entfernung als [CSV](data/cooldown.csv) und [JSON](data/cooldown.json) (Schätzungen der Community). |

## Funktionen

- **Teleport**: auf die Karte klicken, suchen oder Koordinaten einfügen. Entfernung und Cooldown siehst du vorher.
- **Joystick** mit Tastatur oder Ring auf dem Bildschirm, in Geh-, Rad- oder Autotempo.
- **Routen**: mehrere Punkte setzen oder GPX importieren; in Schleife oder hin und zurück.
- **Virtuelles GO Plus** auf Computer oder Android: fängt und dreht beim Gehen, mit getrennten Schaltern und Fangquote.
- **Scannen**: live Pokémon, Raids und Forschungen an einem Ort sehen, ohne dich zu bewegen, dann hinfliegen oder hinlaufen.
- **Auto-Farming**: Laufroute durch gute Pokémon oder die kürzeste Runde durch PokéStops in der Nähe.
- **Bis zu 3 iPhones** von einem Computer aus.
- 7 Sprachen: English, 日本語, 简体中文, 한국어, Español, Français, Deutsch.

## Loslegen

Du brauchst ein iPhone und einen Mac, Windows-10/11-PC oder ein Android-Handy mit Bluetooth.

1. Lade WeAreFlyer für [Mac](https://weareflyer.com/de/download/mac), [Windows](https://weareflyer.com/de/download/windows) oder [Android](https://weareflyer.com/de/download/android) herunter.
2. Melde dich mit Discord an und kopple dein iPhone einmal per Bluetooth.
3. Wähle einen Ort auf der Karte und flieg oder lauf hin.

Schritte für jede Plattform: [Schnellstart](https://weareflyer.com/de/quick-start) · [Kompatibilität](https://weareflyer.com/de/compatibility)

## FAQ

**Brauche ich einen Jailbreak?** Nein. WeAreFlyer läuft auf dem Computer oder Android-Handy und spricht per Bluetooth mit dem iPhone.

**Mein Standort springt zurück. Warum?** iOS prüft deine Position über WLAN in der Nähe bei Apples Ortungsservern. Siehe [`nextdns/`](nextdns) und die [Fehlerbehebung](https://weareflyer.com/de/fix-location).

**Wie lange nach einem weiten Sprung warten?** Siehe [`data/cooldown.csv`](data/cooldown.csv). WeAreFlyer zählt auch für dich herunter.

**Wird mein Standort hochgeladen?** Nein. Standorte entstehen auf deinem eigenen Gerät.

**Ist es risikofrei?** Kein Standort-Tool ist das. Halte den Cooldown ein, lauf in realistischem Tempo und spring nicht zwischen Kontinenten.

Mehr: [weareflyer.com/de/faq](https://weareflyer.com/de/faq) · Fragen: [Discussions](../../discussions) oder [Discord](https://discord.gg/kWRRspduz7)

## Über

Die App ist Closed Source und wird nur über [weareflyer.com](https://weareflyer.com/de/download) verteilt. Die Dateien in `gpx/`, `nextdns/` und `data/` sind frei nutzbar; GPX-Kartendaten © OpenStreetMap-Mitwirkende (ODbL).

<sub>WeAreFlyer ist ein unabhängiges Produkt und steht in keiner Verbindung zu Niantic, The Pokémon Company oder Nintendo und wird von ihnen weder unterstützt noch gesponsert. Alle Marken gehören ihren Inhabern.</sub>
