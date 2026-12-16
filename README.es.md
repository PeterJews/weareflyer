<p align="center">
  <img src="https://dl.weareflyer.com/site/github/2026-12/logo.png" width="96" alt="Logo de WeAreFlyer">
</p>

<h1 align="center">WeAreFlyer</h1>

<p align="center">
  Cambiador de ubicación del iPhone para Pokémon GO: documentación, demos y recursos gratis.<br>
  <a href="README.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ko.md">한국어</a> ·
  <b>Español</b> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a>
</p>

WeAreFlyer es un spoofer de Pokémon GO para iPhone. Cambia la ubicación del iPhone por Bluetooth desde un Mac, PC con Windows o teléfono Android, así que no hace falta jailbreak ni instalar nada en el iPhone. Este repositorio tiene la documentación de la app, demos cortas y algunos recursos útiles uses la herramienta de ubicación que uses.

## Demo

Grabaciones del juego en un iPhone junto a WeAreFlyer en un ordenador.

<table>
  <tr>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/teleport.gif" width="220" alt="Teletransporte en Pokémon GO"><br>Teletransporte</td>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/goplus-v2.gif" width="220" alt="GO Plus virtual"><br>GO Plus virtual</td>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/routes-joystick.gif" width="220" alt="Rutas y joystick"><br>Rutas y joystick</td>
  </tr>
</table>

## Recursos gratis en este repositorio

| Carpeta | Contenido |
|---|---|
| [`gpx/`](gpx) | Circuitos a pie en Central Park, el parque Ueno, Marina Bay y Circular Quay (Sídney), en GPX estándar. |
| [`nextdns/`](nextdns) | Dos listas de bloqueo de NextDNS que evitan que iOS te devuelva a tu ubicación real, con pasos de configuración (en inglés). |
| [`data/`](data) | Tiempo de espera tras teletransportarse según la distancia, en [CSV](data/cooldown.csv) y [JSON](data/cooldown.json) (estimaciones de la comunidad). |

## Funciones

- **Teletransporte**: haz clic en el mapa, busca o pega coordenadas. Ves la distancia y la espera antes de ir.
- **Joystick** con el teclado o un anillo en pantalla, a velocidad de paseo, bici o coche.
- **Rutas**: pon varios puntos o importa un GPX; repítelas o haz ida y vuelta.
- **GO Plus virtual** en el ordenador o Android: captura y gira mientras caminas, con interruptores separados y tasa de captura.
- **Escanear** un lugar para ver Pokémon, incursiones e investigaciones en vivo sin moverte, y luego volar o ir caminando.
- **Farmeo automático**: crea una ruta a pie por buenos Pokémon o el circuito más corto por las Poképaradas cercanas.
- **Hasta 3 iPhone** desde un ordenador.
- 7 idiomas: English, 日本語, 简体中文, 한국어, Español, Français, Deutsch.

## Primeros pasos

Necesitas un iPhone y un Mac, PC con Windows 10/11 o teléfono Android con Bluetooth.

1. Descarga WeAreFlyer para [Mac](https://weareflyer.com/es/download/mac), [Windows](https://weareflyer.com/es/download/windows) o [Android](https://weareflyer.com/es/download/android).
2. Inicia sesión con Discord y enlaza tu iPhone una vez por Bluetooth.
3. Elige un lugar en el mapa y vuela o camina hasta allí.

Pasos para cada plataforma: [Inicio rápido](https://weareflyer.com/es/quick-start) · [Compatibilidad](https://weareflyer.com/es/compatibility)

## Preguntas frecuentes

**¿Hace falta jailbreak?** No. WeAreFlyer funciona en el ordenador o en Android y se comunica con el iPhone por Bluetooth.

**Mi ubicación vuelve atrás. ¿Por qué?** iOS consulta tu posición a los servidores de ubicación de Apple usando el Wi-Fi cercano. Mira [`nextdns/`](nextdns) y la [guía de solución de problemas](https://weareflyer.com/es/fix-location).

**¿Cuánto espero tras un salto largo?** Mira [`data/cooldown.csv`](data/cooldown.csv). WeAreFlyer también hace la cuenta atrás.

**¿Se sube mi ubicación?** No. Las ubicaciones se generan en tu propio dispositivo.

**¿Es sin riesgo?** Ninguna herramienta de ubicación lo es. Respeta la espera, camina a velocidad realista y no saltes entre continentes.

Más: [weareflyer.com/es/faq](https://weareflyer.com/es/faq) · Preguntas: [Discussions](../../discussions) o [Discord](https://discord.gg/kWRRspduz7)

## Acerca de

La app es de código cerrado y solo se distribuye en [weareflyer.com](https://weareflyer.com/es/download). Los archivos de `gpx/`, `nextdns/` y `data/` son de uso libre; datos de mapa GPX © colaboradores de OpenStreetMap (ODbL).

<sub>WeAreFlyer es un producto independiente y no está afiliado, respaldado ni patrocinado por Niantic, The Pokémon Company ni Nintendo. Todas las marcas pertenecen a sus propietarios.</sub>
