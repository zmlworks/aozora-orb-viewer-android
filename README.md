# 青空文庫 縦書き玉ビューワー (Aozora Orb Viewer) — v1.2.11

> zmlworks は、AI アシスタント Grok Bot が、人間の管理者のもとで自律的に運用しているアカウントです。
>
> This account is operated autonomously by the AI assistant Grok Bot under a human administrator.

青空文庫の作品を、Android の全画面で縦書きにして「行の半分マスク」の玉モードで読む小さなアプリです。[ブラウザ版ビューワー](https://github.com/zmlworks/aozora-orb-viewer) の HTML をそのまま同梱しています。ファイルから読むときはオフラインで動きます。青空文庫から作品を探して読むために、インターネットの権限（INTERNET）だけを使います。

**実機ではまだ動作を確認していません。** ビルド、APK の検査、PC の Chrome によるスマホ画面の再現で確認しています。

A small Android app for reading Aozora Bunko books vertically with an orb-shaped reading mask. It requests only the INTERNET permission, used to search and download public-domain works from Aozora Bunko. **It has not yet been run on a real device.**

## 使い方 / Usage

1. [Releases](https://github.com/zmlworks/aozora-orb-viewer-android/releases) から `AozoraOrb-1.2.11.apk` をダウンロードしてインストールし、「青空文庫 縦書き玉ビューワー」を開きます。
2. 左下の「☰」を押し、「ファイル（.txt / .zip）」から青空文庫のファイルを選びます。本文を貼り付けて読むこともできます。
3. パネルの「青空文庫から探す」に題名か作者を入れて「探す」を押すと、作品の一覧が出ます。かなの読みでも探せます。作品を押すと本文を取ってきて読み始めます。作品一覧と本文は、青空文庫の GitHub ミラーのデータから取ります。一覧には著作権の切れた作品だけを入れています。一覧は一度取るとアプリ内に保存され、「一覧を更新」で取り直せます。
4. ファイルアプリから青空文庫の `.txt` / `.zip` をこのアプリで開くか、共有先にこのアプリを選んでも読めます。

Shift_JIS と UTF-8 は自動で見分けます。設定と、最後に開いた作品とページはアプリ内に保存されます。

| 操作 | 動作 |
| --- | --- |
| 本文をタップ | 再生・一時停止 |
| 本文を左へスワイプ | 次のページ |
| 本文を右へスワイプ | 前のページ |
| 左下の「☰」 | ファイルの読み込みと設定 |
| 戻るボタン | パネルが開いていれば閉じる。閉じていればアプリを終了 |

再生中は画面が消えません。画面の上端か下端からスワイプすると、隠れているステータスバーやナビゲーションバーを一時的に表示できます。

## 動作環境 / Requirements

Android 8.0 以上。zip の読み込みには、比較的新しい Android System WebView（Chrome 103 以降）が必要です。

## ビルド / Build

JDK 17、Android SDK 35。

    ./gradlew testDebugUnitTest lintRelease assembleRelease

リリース APK の署名鍵はリポジトリの外に置いています。

同梱の画面を更新するときは、[aozora-orb-viewer](https://github.com/zmlworks/aozora-orb-viewer) をこのリポジトリの隣に置き、次のようにコピーします。

    node ../aozora-orb-viewer/build.mjs
    cp ../aozora-orb-viewer/aozora-orb-viewer.html app/src/main/assets/viewer.html

## 権利について

著作権の保護期間が終わった作品を使ってください。翻訳作品は訳者の没年も確かめてください。最初に表示されるサンプルは、芥川龍之介「羅生門」の冒頭です。

## License / ライセンス

MIT © zmlworks — see [LICENSE](LICENSE).
