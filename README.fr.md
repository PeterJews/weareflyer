<p align="center">
  <img src="https://dl.weareflyer.com/site/github/2026-12/logo.png" width="96" alt="Logo WeAreFlyer">
</p>

<h1 align="center">WeAreFlyer</h1>

<p align="center">
  Changement de position iPhone pour Pokémon GO : documentation, démos et ressources gratuites.<br>
  <a href="README.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <b>Français</b> ·
  <a href="README.de.md">Deutsch</a>
</p>

WeAreFlyer est un spoofer Pokémon GO pour iPhone. Il change la position de l'iPhone en Bluetooth depuis un Mac, un PC Windows ou un téléphone Android : pas de jailbreak, rien à installer sur l'iPhone. Ce dépôt contient la documentation de l'app, de courtes démos et quelques ressources utiles quel que soit votre outil de position.

## Démo

Enregistrements du jeu sur un iPhone à côté de WeAreFlyer sur un ordinateur.

<table>
  <tr>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/teleport.gif" width="220" alt="Téléportation Pokémon GO"><br>Téléportation</td>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/goplus-v2.gif" width="220" alt="GO Plus virtuel"><br>GO Plus virtuel</td>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/routes-joystick.gif" width="220" alt="Itinéraires et joystick"><br>Itinéraires et joystick</td>
  </tr>
</table>

## Ressources gratuites dans ce dépôt

| Dossier | Contenu |
|---|---|
| [`gpx/`](gpx) | Boucles à pied à Central Park, au parc Ueno, à Marina Bay et à Circular Quay (Sydney), en GPX standard. |
| [`nextdns/`](nextdns) | Deux listes de blocage NextDNS qui empêchent iOS de vous ramener à votre vraie position, avec la configuration (en anglais). |
| [`data/`](data) | Temps de recharge après téléportation selon la distance, en [CSV](data/cooldown.csv) et [JSON](data/cooldown.json) (estimations de la communauté). |

## Fonctionnalités

- **Téléportation** : cliquez sur la carte, cherchez ou collez des coordonnées. La distance et le temps de recharge s'affichent avant de partir.
- **Joystick** au clavier ou avec un anneau à l'écran, à vitesse marche, vélo ou voiture.
- **Itinéraires** : placez plusieurs points ou importez un GPX ; en boucle ou en aller-retour.
- **GO Plus virtuel** sur l'ordinateur ou Android : capture et rotation en marchant, interrupteurs séparés et taux de capture.
- **Scanner** un lieu pour voir Pokémon, raids et quêtes en direct sans bouger, puis y aller en vol ou à pied.
- **Farm automatique** : parcours à pied par les bons Pokémon ou boucle la plus courte par les PokéStops proches.
- **Jusqu'à 3 iPhone** depuis un ordinateur.
- 7 langues : English, 日本語, 简体中文, 한국어, Español, Français, Deutsch.

## Pour commencer

Il vous faut un iPhone et un Mac, un PC Windows 10/11 ou un téléphone Android avec Bluetooth.

1. Téléchargez WeAreFlyer pour [Mac](https://weareflyer.com/fr/download/mac), [Windows](https://weareflyer.com/fr/download/windows) ou [Android](https://weareflyer.com/fr/download/android).
2. Connectez-vous avec Discord et associez votre iPhone une fois en Bluetooth.
3. Choisissez un lieu sur la carte et allez-y en vol ou à pied.

Étapes pour chaque plateforme : [Démarrage rapide](https://weareflyer.com/fr/quick-start) · [Compatibilité](https://weareflyer.com/fr/compatibility)

## FAQ

**Faut-il jailbreaker l'iPhone ?** Non. WeAreFlyer fonctionne sur l'ordinateur ou sur Android et communique avec l'iPhone en Bluetooth.

**Ma position revient en arrière. Pourquoi ?** iOS vérifie votre position auprès des serveurs de localisation d'Apple grâce au Wi-Fi alentour. Voir [`nextdns/`](nextdns) et le [guide de dépannage](https://weareflyer.com/fr/fix-location).

**Combien attendre après un long saut ?** Voir [`data/cooldown.csv`](data/cooldown.csv). WeAreFlyer fait aussi le compte à rebours.

**Ma position est-elle envoyée ?** Non. Les positions sont générées sur votre propre appareil.

**Est-ce sans risque ?** Aucun outil de position ne l'est. Respectez le temps de recharge, marchez à une vitesse réaliste et ne sautez pas d'un continent à l'autre.

Plus : [weareflyer.com/fr/faq](https://weareflyer.com/fr/faq) · Questions : [Discussions](../../discussions) ou [Discord](https://discord.gg/kWRRspduz7)

## À propos

L'app est à code source fermé et distribuée uniquement sur [weareflyer.com](https://weareflyer.com/fr/download). Les fichiers de `gpx/`, `nextdns/` et `data/` sont libres d'utilisation ; données cartographiques GPX © contributeurs OpenStreetMap (ODbL).

<sub>WeAreFlyer est un produit indépendant, non affilié à Niantic, The Pokémon Company ou Nintendo, ni approuvé ou sponsorisé par eux. Toutes les marques appartiennent à leurs propriétaires.</sub>
