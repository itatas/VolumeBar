# Volume Bar for macOS

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-v.1.0.36-blue">
  <img alt="macOS 13+" src="https://img.shields.io/badge/macOS-12%2B-000000?logo=apple&logoColor=white">
</p>

macOSにある、Audio MIDI設定の各種デバイスの音量および周波数調節をメニューバーからできるようにしたものです。アプリが個別にオーディをの出力先を指定できるケースや、Loopbackなどのオーディオ出力のルーティングを利用しているケースでの利用を想定しています。

<div style="text-align: center;">

![Menu Bar](images/menu1.png)

</div>

## 動作環境

- macOS 13 (Ventura) 以降
- Apple Silicon / Intel 対応（ユニバーサル）

## 使い方

### 起動と終了
- 起動：アプリケーションを開きます。
- 終了：メニューバーのスピーカーアイコン（OS標準のスピーカーアイコンではないもの）をクリックしOptionキーを押します。「VolumeBarを終了」を選択します。

### 基本操作
- メニューバーのスピーカーアイコンをクリックすると、出力デバイスの一覧と音量スライダーが開きます。
- デバイス名をクリックすると、デフォルト出力が切り替わります。
- スライダー左のアイコン：ミュートの切り替え（ミュート機能のないデバイスでは音量 0）
- スライダー右のアイコン：最大音量
- AirPlay対応機器の表示はありません。出力先でAirPlay対応機器が選択されているときは、AirPlayという出力が増えます。

### Optionキーを押しながら開く
<div style="text-align: center;">

![Menu Bar](images/menu2.png)

</div>

- **Option を押しながらクリック**すると、各デバイスのサンプリング周波数とビット深度を変更できます。開いた後に Option を押しても切り替わります。変更できない項目は文字だけ表示されます。
- 「ログイン時に起動」「スペクトラム：」「VolumeBar を終了」は、**Option を押している間だけ**表示されます（⌘Q でも終了できます）。
- 「Audio MIDI 設定…」で Audio MIDI 設定アプリを、「サウンド設定…」でシステム設定の「サウンド」を開きます（どちらも常に表示）。
- 「ログイン時に起動」はクリックするたびに切り替わり、有効なときは ✓ が付きます。
- 5 本のスペクトラムアナライザーを表示できます（macOS 14.2 以降。Option メニューの「スペクトラム：」で「オフ／選択中のデバイスのみ／すべてのデバイス」を選択。初期値はオフ。初回に「システムオーディオの録音」の許可を求められます。ポップオーバーを開いている間だけ動作します）。「すべてのデバイス」では、アプリがそのデバイスへ直接出している音だけが表示されます。

## 注意

- ハードウェア音量を持たないデバイス（多くの USB DAC、HDMI など）は「固定」と表示され、スライダーは使えません。
- ログイン時の自動起動は、アプリを「アプリケーション」フォルダに置いた状態で有効にしてください。

## 利用条件

- 無料でお使いいただけます。再配布はご遠慮ください。
- 使用によって生じたいかなる損害についても、責任を負いかねます。

## Third-Party Licenses

VolumeBar は [Sparkle](https://sparkle-project.org)（MIT License）を使用しています。
ライセンス全文は [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) を参照してください。
