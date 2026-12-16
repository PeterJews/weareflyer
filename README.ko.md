<p align="center">
  <img src="https://dl.weareflyer.com/site/github/2026-12/logo.png" width="96" alt="WeAreFlyer 로고">
</p>

<h1 align="center">WeAreFlyer</h1>

<p align="center">
  포켓몬 GO용 iPhone 위치 변경 도구 — 문서, 데모, 무료 자료.<br>
  <a href="README.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <b>한국어</b> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a>
</p>

WeAreFlyer는 iPhone용 포켓몬 GO 위치 조작 도구(Pokémon GO spoofer)예요. Mac, Windows PC, Android 휴대폰에서 블루투스로 iPhone 위치를 바꾸기 때문에 탈옥이 필요 없고 iPhone에는 아무것도 설치하지 않아요. 이 저장소에는 앱 문서, 짧은 데모, 그리고 어떤 위치 변경 도구를 쓰든 유용한 자료가 있어요.

## 데모

iPhone의 게임과 컴퓨터의 WeAreFlyer를 나란히 녹화했어요.

<table>
  <tr>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/teleport.gif" width="220" alt="포켓몬 GO 순간이동"><br>순간이동</td>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/goplus-v2.gif" width="220" alt="가상 GO Plus"><br>가상 GO Plus</td>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/routes-joystick.gif" width="220" alt="경로와 조이스틱"><br>경로와 조이스틱</td>
  </tr>
</table>

## 이 저장소의 무료 자료

| 폴더 | 내용 |
|---|---|
| [`gpx/`](gpx) | 센트럴 파크, 우에노 공원, 마리나 베이, 시드니 서큘러 키의 도보 루프(표준 GPX). |
| [`nextdns/`](nextdns) | iOS가 위치를 되돌리는 것을 막는 NextDNS 차단 목록 2종과 설정 방법(영어). |
| [`data/`](data) | 거리별 순간이동 쿨타임 [CSV](data/cooldown.csv) / [JSON](data/cooldown.json)(커뮤니티 추정치). |

## 기능

- **순간이동**: 지도 클릭, 검색, 좌표 붙여넣기. 이동 전에 거리와 쿨타임을 보여줘요.
- **조이스틱**: 키보드나 화면의 링으로 걷기. 걷기·자전거·차 속도.
- **경로**: 지점을 찍거나 GPX를 가져와서 반복하거나 왕복해요.
- **가상 GO Plus**: 컴퓨터나 Android 휴대폰에서 동작하며 걷는 동안 포획·포켓스톱을 처리해요. 따로 켜고 끌 수 있고 포획률도 보여줘요.
- **스캔**: 위치를 옮기지 않고 그곳의 포켓몬·레이드·리서치를 먼저 확인한 뒤 이동해요.
- **자동 파밍**: 근처 좋은 포켓몬을 잇는 도보 경로나 근처 포켓스톱을 도는 가장 짧은 루프를 만들어요.
- 컴퓨터 한 대로 **iPhone 최대 3대**.
- 7개 언어: English, 日本語, 简体中文, 한국어, Español, Français, Deutsch.

## 시작하기

iPhone과 블루투스가 있는 Mac, Windows 10/11 PC, Android 휴대폰 중 하나가 필요해요.

1. [Mac](https://weareflyer.com/ko/download/mac), [Windows](https://weareflyer.com/ko/download/windows), [Android](https://weareflyer.com/ko/download/android)용 WeAreFlyer를 다운로드하세요.
2. Discord로 로그인하고 블루투스로 iPhone과 한 번 페어링하세요.
3. 지도에서 장소를 골라 날아가거나 걸어가세요.

기기별 설정 방법: [빠른 시작](https://weareflyer.com/ko/quick-start) · [호환성](https://weareflyer.com/ko/compatibility)

## 자주 묻는 질문

**iPhone을 탈옥해야 하나요?** 아니요. WeAreFlyer는 컴퓨터나 Android 휴대폰에서 실행되고 블루투스로 iPhone과 통신해요.

**위치가 되돌아가요. 왜 그런가요?** iOS가 근처 Wi-Fi로 Apple 위치 서버에 위치를 확인하기 때문이에요. [`nextdns/`](nextdns)와 [문제 해결 가이드](https://weareflyer.com/ko/fix-location)를 보세요.

**먼 거리를 이동한 뒤 얼마나 기다려야 하나요?** [`data/cooldown.csv`](data/cooldown.csv)를 보세요. WeAreFlyer도 카운트다운해 줘요.

**내 위치가 업로드되나요?** 아니요. 위치는 내 기기에서 만들어져요.

**위험이 전혀 없나요?** 어떤 위치 변경 도구도 그렇지 않아요. 쿨타임을 지키고, 현실적인 속도로 걷고, 대륙 사이를 오가지 마세요.

더 보기: [weareflyer.com/ko/faq](https://weareflyer.com/ko/faq) · 질문: [Discussions](../../discussions) 또는 [Discord](https://discord.gg/kWRRspduz7)

## 안내

앱은 비공개 소스이며 [weareflyer.com](https://weareflyer.com/ko/download)에서만 배포해요. `gpx/`, `nextdns/`, `data/`의 파일은 자유롭게 쓸 수 있어요. GPX 지도 데이터 © OpenStreetMap contributors(ODbL).

<sub>WeAreFlyer는 독립 제품이며 Niantic, The Pokémon Company, Nintendo와 제휴하거나 그들의 보증·후원을 받지 않아요. 모든 상표는 해당 소유자의 것이에요.</sub>
