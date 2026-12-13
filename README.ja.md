# DC04U コンソール

[中文](README.md) · [English](README.en.md) · **日本語**

iBasso DC04U ポータブル DAC/アンプの Web コンソールです。**単一ファイル・フロントエンドのみ**で、WebHID を
通じてデバイスと直接通信します。バックエンドなし、ネットワーク接続なし、データの送信もありません。

WebHID に対応したブラウザで、本リポジトリの `index.html` を開いてください。

> 非公式ツールです。iBasso とは資本・提携関係になく、承認も受けていません。デバイスのファームウェアと
> 商標はメーカーに帰属します。

## クイックスタート

1. `index.html` をダウンロード（または本リポジトリを clone）し、**Chrome / Edge 89 以降**で開く；
2. データケーブルで DC04U をパソコンに接続する（充電専用ケーブルでは動作しません。USB データ通信が必要です）；
3. 画面右上で WebHID の許可を求められます。許可するとデバイス状態が自動的に読み込まれます。

ローカルでダブルクリックして開くだけで使えます。サーバーは不要です。ブラウザがローカルファイルからの
デバイスアクセスを拒否する場合は、`index.html` を任意の https ページに置いても同じように動作します。

### 表示言語の指定

URL にクエリパラメータを付けます（例：`index.html?lang=ja`）。

| 値 | 表示言語 |
|---|---|
| `?lang=zh` | 中文（指定なしの既定値） |
| `?lang=en` | English |
| `?lang=ja` | 日本語 |

これは**このパソコンに言語の記憶がない場合のみ**有効です（初回アクセス、別のパソコン、キャッシュ消去後）。
特定の言語のリンクをそのまま人に渡したいときに便利です。以後はデバイスページの「表示言語」で選んだ内容が
優先され、その選択はこの端末に保存されます。「コンソールのキャッシュを消去」で消せます。

優先順位は **URL パラメータ > 端末に記憶された言語 > 中文** です。パラメータ付きで開けばそれが優先され、
このパソコンの新しい記憶として保存されます。パラメータなしの場合のみ記憶を読みます。表示言語が変わると
アドレスバーの `lang` も書き換わるため（履歴は増えません）、いつでもアドレスをコピーして渡せば、相手も
同じ言語で開けます。

## 機能

**デバイス設定** —— 音量、デジタルフィルター、EQ スロット、ゲイン、DRE、同軸、マイク、DAC 電源、
アンプ電圧、画面の回転 / 消灯時間 / 言語 / テーマカラー / テーマモード、チャンネルバランス、明るさ。

書き込みは「読み出し → 変更 → 書き込み → 読み戻して照合」で行います。まずそのグループの実値を読み、
対象フィールドだけを差し替え、書き込み後に読み戻して照合します。一致しなければ元の値に戻し、送受信した
フレームはログに残します。ファームウェアが許可リストにない場合、パケットを送る前に書き込みを止めます。

**イコライザー** —— 10 バンドのパラメトリック EQ（タイプ / 周波数 / ゲイン / Q）、内蔵 7 種 +
カスタム 3 スロット、周波数特性カーブと操作点の対応表示、公式形式 JSON の入出力、
Parametric EQ テキストの読み込み（Equalizer APO / REW 形式）。

**音量の静的補正** —— デバイスの音量ステップに合わせた等ラウドネス補正。カスタムプリセットのみに適用され、
保存はされません。

**既知の制限：UAC プロトコルは読み取り専用です。** Web ページから `uacVersion` を書き込むとデバイス内の値は
変わりますが、ファームウェアの「設定を更新しました。USB を再接続してください」という通知は出ません。
その結果、画面表示と USB の識別が食い違ったまま、再接続を促されない半適用状態になります。そのため
Web 側での UAC 切り替えは提供していません。デバイスのボタンで切り替えてください。

## ソースコードについて

本リポジトリで公開している `index.html` は**圧縮も難読化もしていません**。コードは読める状態でそのまま
編集でき、保存すればすぐ反映されます。本プロジェクトの完全な対応ソース（AGPL における Corresponding
Source）であり、ビルド手順はありません。

とにかく動くコンソールが欲しいだけなら、この 1 ファイルで十分です。

## ライセンス

本プロジェクトは **GNU Affero General Public License v3.0 or later** でライセンスされています。

```
Copyright (C) 2026 SNTube

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published
by the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```

ライセンス全文は [`LICENSE`](LICENSE) を参照してください。

要点は 3 つです。

- **改変版を配布する場合はソースの公開が必要**。改変して公開する場合、または他者に使ってもらうために
  公開する場合は、同じライセンスで完全なソースを提供する必要があります；
- **ネットワーク経由のサービス提供でもソースの提供が必要**（AGPL 第 13 条）。改変版をオンラインサービス
  として運用する場合は、利用者が対応ソースを入手できる手段を用意する必要があります；
- **商用利用は別途ライセンスが必要**。クローズドソースでの商用利用、OEM 組み込み、AGPL に従えない商用
  利用については、GitHub Issues でご連絡ください：https://github.com/SNTube/DC04U-WEB-CONSOLE/issues
  タイトルに「商用ライセンス」と記載し、用途（製品名 / クローズドソースかどうか / 配布規模）を簡単に
  お知らせください。

上記は本プロジェクトが保有するコードのみを対象とします。名称とアイコンはコードのライセンスに含まれません。
本プロジェクトに基づく派生作品は、別の名称とアイコンを使用してください。

## サードパーティ製コンポーネント

| コンポーネント | ライセンス | 著作権 |
| --- | --- | --- |
| Apache ECharts 5.6.0 | Apache-2.0 | Copyright 2017-2024 The Apache Software Foundation |
| ZRender | Apache-2.0 | Copyright (c) 2013, Baidu Inc. |
| tslib | 0BSD | Copyright (c) Microsoft Corporation |

いずれも改変していません。ライセンス全文と項目ごとの説明は
[`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) と
[`LICENSES/Apache-2.0.txt`](LICENSES/Apache-2.0.txt) を参照してください。Apache-2.0 の全文は
`index.html` の末尾にも添付しているため、この 1 ファイルだけをダウンロードした人も完全なライセンス全文を
入手できます。

## 免責事項

本プロジェクトは現状のまま提供され、デバイスの破損、データの損失、聴覚への影響について一切の責任を
負いません。デバイスの設定を書き込む前に、ファームウェアのバージョンが対応していることを確認してください。
未対応のファームウェアでは、送信前のゲートで書き込みが止まります。
