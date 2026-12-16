<p align="center">
  <img src="https://dl.weareflyer.com/site/github/2026-12/logo.png" width="96" alt="WeAreFlyer ロゴ">
</p>

<h1 align="center">WeAreFlyer</h1>

<p align="center">
  ポケモンGO 向け iPhone 位置情報変更ツール：ドキュメント、デモ、無料リソース。<br>
  <a href="README.md">English</a> ·
  <b>日本語</b> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a>
</p>

WeAreFlyer は iPhone 向けのポケモンGO 位置偽装ツール（Pokémon GO spoofer）です。Mac・Windows PC・Android スマホから Bluetooth で iPhone の位置を変えるので、脱獄は不要で、iPhone には何もインストールしません。このリポジトリには、アプリのドキュメント、短いデモ、そしてどの位置変更ツールを使っていても役立つリソースを置いています。

## デモ

iPhone のゲームとパソコンの WeAreFlyer を並べて録画したものです。

<table>
  <tr>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/teleport.gif" width="220" alt="ポケモンGO テレポート"><br>テレポート</td>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/goplus-v2.gif" width="220" alt="仮想 GOプラス"><br>仮想 GOプラス</td>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/routes-joystick.gif" width="220" alt="ルートとジョイスティック"><br>ルートとジョイスティック</td>
  </tr>
</table>

## このリポジトリの無料リソース

| フォルダ | 内容 |
|---|---|
| [`gpx/`](gpx) | セントラルパーク、上野公園、マリーナベイ、シドニーのサーキュラーキーの徒歩ループ（標準 GPX）。 |
| [`nextdns/`](nextdns) | iOS が位置を元に戻すのを防ぐ NextDNS のブロックリスト 2 種と設定手順（英語）。 |
| [`data/`](data) | 距離別のテレポート・クールダウン（[CSV](data/cooldown.csv) / [JSON](data/cooldown.json)、コミュニティの推定値）。 |

## 機能

- **テレポート**：地図をクリック、検索、座標の貼り付け。移動前に距離とクールダウンを表示します。
- **ジョイスティック**：キーボードか画面上のリングで歩行。徒歩・自転車・車の速度。
- **ルート**：地点をいくつか置くか GPX を読み込み。ループや往復もできます。
- **仮想 GOプラス**：パソコンや Android スマホ上で動作し、歩きながら捕獲・回収。個別にオン・オフでき、捕獲率も表示。
- **スキャン**：位置を動かさずに、その場所のポケモン・レイド・リサーチを確認してから移動。
- **自動周回**：近くの良いポケモンを結ぶ徒歩ルートや、近くのポケストップを回る最短ループを作成。
- **iPhone 最大 3 台**を 1 台のパソコンから操作。
- 7 言語：English、日本語、简体中文、한국어、Español、Français、Deutsch。

## はじめかた

iPhone と、Bluetooth 付きの Mac・Windows 10/11 PC・Android スマホのいずれかが必要です。

1. [Mac 版](https://weareflyer.com/ja/download/mac)・[Windows 版](https://weareflyer.com/ja/download/windows)・[Android 版](https://weareflyer.com/ja/download/android)をダウンロード。
2. Discord でログインし、Bluetooth で iPhone と一度ペアリング。
3. 地図で場所を選び、飛ぶか歩いて移動。

デバイス別の手順：[クイックスタート](https://weareflyer.com/ja/quick-start) · [対応状況](https://weareflyer.com/ja/compatibility)

## よくある質問

**iPhone の脱獄は必要？** いいえ。WeAreFlyer はパソコンか Android スマホで動き、Bluetooth で iPhone と通信します。

**位置が元に戻るのはなぜ？** iOS が近くの Wi-Fi を使って Apple の位置情報サーバーに現在地を問い合わせるためです。[`nextdns/`](nextdns) と[トラブルシューティング](https://weareflyer.com/ja/fix-location)を参照してください。

**遠くへ移動したらどれくらい待つ？** [`data/cooldown.csv`](data/cooldown.csv) を参照。WeAreFlyer もカウントダウンします。

**位置情報はアップロードされる？** いいえ。位置はお使いのデバイス上で生成されます。

**リスクはゼロ？** どの位置変更ツールでもゼロにはできません。クールダウンを守り、自然な速度で歩き、大陸間を行き来しないでください。

ほかの質問：[weareflyer.com/ja/faq](https://weareflyer.com/ja/faq) · 質問：[Discussions](../../discussions) または [Discord](https://discord.gg/kWRRspduz7)

## このリポジトリについて

アプリはクローズドソースで、[weareflyer.com](https://weareflyer.com/ja/download) からのみ配布しています。`gpx/`・`nextdns/`・`data/` のファイルは自由に使えます。GPX の地図データ © OpenStreetMap contributors（ODbL）。

<sub>WeAreFlyer は独立した製品であり、Niantic、株式会社ポケモン、任天堂とは一切関係がなく、承認・後援も受けていません。各商標はそれぞれの権利者に帰属します。</sub>
