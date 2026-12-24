<p align="center"><img src="logo.svg" width="96" alt=""></p>

# Kurabako

リンクを貼り付けるだけで、動画や音声を好きな形式で保存できる Windows アプリです。画像の保存もできます。

**このソフトウェアの二次配布は禁止しています。** ほかの人に紹介する場合は、ファイルを渡さず、このページのリンクを案内してください。詳しくは [利用規約](TERMS.md) をご覧ください。

## 動作環境

- Windows 10 / 11（64 ビット版）
- Microsoft Edge WebView2 ランタイム（Windows 11 には標準で含まれます）
- インターネット接続（初回起動時に、変換に使う ffmpeg 約 120MB をダウンロードします）

## インストール

1. [Releases](../../releases) から `Kurabako_<バージョン>_x64-setup.exe` をダウンロードします。
2. ダウンロードしたファイルを実行します。
3. このインストーラーには署名がないため、「Windows によって PC が保護されました」と表示される場合があります。内容を確認したうえで「詳細情報」を選択し、「実行」を選択してください。

### ファイルが改ざんされていないことの確認

PowerShell で次のコマンドを実行し、表示された値が、Releases の `SHA256SUMS.txt` の値と一致することを確認してください。大文字と小文字の違いは問題ありません。

```powershell
Get-FileHash .\Kurabako_0.1.6_x64-setup.exe -Algorithm SHA256
```

### 前の版からの更新

インストーラーをそのまま実行してください。設定と履歴は残ります。更新後の最初の起動で、変わった点が「What is New !」として表示されます。

0.1.4 からは、新しい版があると起動時に画面の中央で知らせます。「更新する」を押すと、インストーラーを取得して SHA-256 を照合し、起動して Kurabako を終了します。設定の「アップデートを確認」でも確認できます。

### ffmpeger（旧名）からの更新

ffmpeger 0.1.0-beta1〜beta6 を使っている場合は、Kurabako のインストーラーを実行してください。旧版を取り除いてから Kurabako をインストールし、設定・履歴・ffmpeg は初回起動時に引き継ぎます。引き継ぎ後も旧データは `%LOCALAPPDATA%\ffmpeger` に残るため、不要であれば削除してください。

## 使い方

1. 動画・音声・画像のリンク（`.mp4`、`.m3u8`、`.jpg` など）、または動画や画像のあるページのアドレスを貼り付けます。内容は自動で解析されます。
2. 「かんたん設定」を選択するか、形式・解像度・ビットレート・音声の品質を指定します。
3. 「保存する」を押すと、取得リストに追加されます。進み具合は「取得リスト」のページで確認できます。保存が終わると、タブの丸い印が光ります（保存できなかったものがあれば赤）。

最近保存したリンクを貼ると、入力欄の枠が薄い黄色になり、確認の文が出ます。「保存する」を押したときに取得リストへ自動で移りたい場合は、設定の「保存を始めたあと」をオンにしてください。

よく使う形式と画質は、「保存方法の設定」の右の「プロファイルに保存」で、名前を付けて残せます。「プロファイル」のページの「使う」で呼び出し、名前の変更と削除もそこで行います。

アプリ専用の ffmpeg・yt-dlp・gallery-dl に新しい版があると、画面で知らせます。更新は、設定の更新のボタンを押したときに行います。

| 項目 | 内容 |
|---|---|
| 保存形式（動画） | MP4 / MOV / MKV / WebM |
| 保存形式（音声） | MP3 / M4A / FLAC / WAV / Opus |
| 画像 | 画像そのもののリンク、画像のあるページ（元の形式のまま保存。SVG は扱いません） |
| 入力 | HLS、DASH、RTMP、RTSP、各種の動画・音声・画像ファイル、動画や画像のあるページ |
| その他 | 一部分の切り出し、GPU による H.264 の再エンコード（NVIDIA / Intel / AMD）、日本語と英語の表示 |

ページのアドレスのときは、yt-dlp で動画を探し（初回の使用時に約 18MB をダウンロードします）、動画がなければ gallery-dl で画像を探します（同じく約 23MB）。サイトによっては、見つからないことがあります。

ページの画像は一覧で表示するので、要らないものを外して保存します。一度に扱うのは先頭の 200 枚までです。gallery-dl が起動できないときは、[Microsoft Visual C++ 再頒布可能パッケージ（x86）](https://aka.ms/vs/17/release/vc_redist.x86.exe) を入れてください。

### スマートフォンから使う

設定の「スマホから使う」をオンにすると、同じ Wi-Fi に接続したスマートフォンから、QR コードを読み取ってリンクを追加できます。通信は暗号化されない HTTP のため、信頼できるネットワークでのみ使用してください。

## 保存できないもの

- 暗号化（DRM）で保護されたコンテンツは保存できません。検出した場合は、保存を開始する前に表示します。
- 保存する権利のないものは保存しないでください。著作権で保護された動画・音声・画像を、権利者の許可なく保存・利用することはできません。

## データと通信

- 設定・履歴・ダウンロードした部品は、`%LOCALAPPDATA%\Kurabako` に保存されます。アンインストール後も残るため、不要な場合は削除してください。
- 作者へ情報を送信する機能はありません。通信先は、指定したリンク先、部品の取得元（ffmpeg は gyan.dev または GitHub、yt-dlp は GitHub、gallery-dl は Codeberg）、Kurabako の新しい版の確認と取得に使う GitHub です。アプリ専用の部品に新しい版があるかの確認にも、これらの取得元に接続します（起動時。設定で起動時の確認をオフにした部品は、その部品を使うとき）。
- Kurabako の新しい版の確認は、起動時と「アップデートを確認」を押したときに行います。起動時の確認をオフにする設定はありません。

## 不具合の報告

[Issues](../../issues) に報告してください。Cookie、認証情報、非公開のリンクは書き込まないでください。

## ライセンス

- 本ソフトウェアの利用条件: [TERMS.md](TERMS.md)
- 含まれる第三者のソフトウェアのライセンス: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
- ffmpeg・yt-dlp・gallery-dl は本ソフトウェアに含まれず、それぞれの公開元から取得されます。
- 本ソフトウェアは FFmpeg プロジェクトとは関係がありません。FFmpeg は Fabrice Bellard 氏の商標です。

---

## English

Kurabako is a Windows app that saves video, audio and images from a link you paste.

- **Redistribution of this software is prohibited.** Please share the link to this page instead of the file. See [Terms of Use](TERMS.md).
- Download the installer from [Releases](../../releases). It is not code-signed, so Windows SmartScreen may warn you: choose "More info", then "Run anyway".
- Verify the download against `SHA256SUMS.txt`.
- From 0.1.4, Kurabako checks GitHub for a new version at startup (and from Settings), and can download and start the installer for you.
- Content protected by encryption (DRM) cannot be saved. Save only what you have the right to save.
- This project is not affiliated with FFmpeg. FFmpeg is a trademark of Fabrice Bellard.
