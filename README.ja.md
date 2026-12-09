# YouTube Immersive Player

[![Download on Chrome Web Store](https://img.shields.io/badge/Download_on-Chrome_Web_Store-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/youtube-immersive/hngegjpdebhohjehhcbkpoaeehbijjbj) [![Join Discord](https://img.shields.io/badge/Join-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/6eBVR7hUPg) [![Star on GitHub](https://img.shields.io/badge/Star_on-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/aste2d/youtube-immersive) [![Support on Ko-fi](https://img.shields.io/badge/Support_on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/aste2d)

![YouTube Immersive Player – デモ](./example.png)

YouTube の画面をすっきりさせ、動画に集中しやすくする Chrome 拡張機能です。

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md)

## インストール

[![Chrome ウェブストアからインストール](https://developer.chrome.com/static/docs/webstore/branding/image/206x58-chrome-web-bcb82d15b2486.png)](https://chromewebstore.google.com/detail/youtube-immersive/hngegjpdebhohjehhcbkpoaeehbijjbj)

**Chrome に追加**を選んだら、開いている YouTube のタブを再読み込みしてください。YouTube Immersive のユーザースクリプトをお使いの場合は、二重に動作しないよう、そのスクリプトを無効にしてください。

## Chrome ウェブストアからインストールできない場合

[Tampermonkey](https://www.tampermonkey.net/) をお使いの方は、[ユーザースクリプトを直接インストール](https://raw.githubusercontent.com/aste2d/youtube-immersive/main/youtube-immersive-player.user.js)し、Tampermonkey で確認してください。

<details>
<summary>ブラウザ別の Tampermonkey 設定手順</summary>

### A) Chromium ベースのブラウザ

（Chrome / Edge / Brave / Opera / Vivaldi）

> まず **[Tampermonkey](https://www.tampermonkey.net/)** をインストールしてください。  
> 一般的には **[Chrome Web Store の Tampermonkey](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)** から入手できます。

1. **拡張機能ページを開く**  
   - 右上の **その他（三点） → 拡張機能 → 拡張機能を管理**。
2. **Tampermonkey → 詳細（Details）を開く**  
   - Chrome ユーザーは次のリンクを直接開けます：**[chrome://extensions/?id=dhdgffkkebhmkfjojejmpbldmpobfkfo](chrome://extensions/?id=dhdgffkkebhmkfjojejmpbldmpobfkfo)**  
   > GitHub から内部リンクが開かない場合は、**アドレスバーにコピー＆ペースト**してください。
3. **“Developer Mode” をオン**（拡張機能ページ右上あたり）
4. **すべてのサイトでユーザースクリプトを許可**（Tampermonkey の詳細ページ）：  
   - **Site access** → **On all sites**  
   - *(任意)* **Allow in Incognito** を有効化するとシークレットウィンドウでも動作
5. **[このリンクからスクリプトをインストール](https://raw.githubusercontent.com/aste2d/youtube-immersive/main/youtube-immersive-player.user.js)** し、Tampermonkey で確認します。

<br><br>

### B) 🦊 Firefox

> まず **[Tampermonkey](https://www.tampermonkey.net/)** をインストールしてください。  
> **[Firefox アドオンの Tampermonkey](https://addons.mozilla.org/firefox/addon/tampermonkey/)** から入手できます。

1. **アドオンマネージャー** → **拡張機能**：**[about:addons](about:addons)** → **Tampermonkey** → **Permissions**  
   - **すべての Web サイトのデータにアクセス**できることを確認（既定）  
   - *(任意)* **Run in Private Windows** を有効化するとプライベートウィンドウでも動作
2. **[このリンクからスクリプトをインストール](https://raw.githubusercontent.com/aste2d/youtube-immersive/main/youtube-immersive-player.user.js)** し、Tampermonkey で確認します。

<br><br>

### C)  macOS / iOS の Safari

> まず **[Tampermonkey](https://www.tampermonkey.net/)**（または他のユーザースクリプトマネージャ）をインストールしてください。  
> **[App Store の Tampermonkey](https://apps.apple.com/us/app/tampermonkey/id6738342400)** から入手できます。

1. **macOS Safari：** Safari → **設定** → **機能拡張** → **Tampermonkey** を有効化  
   - Tampermonkey → **Web サイトを編集（Edit Websites）** → **すべての Web サイト**を許可（あるいは **[YouTube](https://www.youtube.com/)** を追加）  
   - *(任意)* **プライベートブラウズ**での許可を有効化  
2. **iOS/iPadOS Safari：** 設定アプリ → **Safari** → **機能拡張** → **Tampermonkey** を有効化し、Web サイトアクセスを許可  
3. **[このリンクからスクリプトをインストール](https://raw.githubusercontent.com/aste2d/youtube-immersive/main/youtube-immersive-player.user.js)** し、Tampermonkey で確認します。

</details>

## 特長

- メイン動画を**中央配置**、フェードイン表示
- レイアウトのガタつきや視覚的ノイズを抑制
- **右側ドロワー**におすすめ動画を隠す
- **V キー**で右ドロワーを切り替え
- 動画を**中クリック**してドロワーを切り替え
- 拡張機能のポップアップでショートカットやプレーヤーの動作を設定

> インストール後、**[任意の YouTube 動画ページ](https://www.youtube.com/watch?v=az0J8O8wRU8)** を開き、**V** を押してください。<br>
> 既定の視聴ページでは、動画を**中クリック**してドロワーを切り替えることもできます。<br>
> <mark>縦長レイアウト</mark> を除き、基本的に動作します。

## プライバシー

Chrome 拡張機能は YouTube 上でローカルに動作し、設定を端末に保存します。詳しくは[プライバシーポリシー](PRIVACY.md)をご覧ください。

## 設定

Chrome のツールバーにある YouTube Immersive のアイコンをクリックすると、ショートカットやプレーヤーの動作を変更できます。ユーザースクリプトの設定はスクリプト内の設定欄にあります。

## 互換性

- ストア版は**パソコン版 Chrome**向けです。ユーザースクリプトには対応するスクリプトマネージャーが必要です。
- ユーザースクリプトは Chrome で動作を確認しています。他のモダンブラウザでも使用できる場合があります。
- **横向きのみ動作**  
- 縦長レイアウトは**対象外**  
- 全画面での「上方向スワイプ」は **YouTube のネイティブ機能**（本スクリプトの動作ではありません）

## リンク

- プロジェクト：**[GitHub Repository](https://github.com/aste2d/youtube-immersive)**
- 作者：**[aste](https://github.com/aste2d)**  
- **[YouTube](https://www.youtube.com/)**  
- **[Tampermonkey](https://www.tampermonkey.net/)**

<br>

## ライセンス

YouTube Immersive Player 

Copyright © 2025 aste2d

This project is licensed under the Apache License, Version 2.0. 

See the LICENSE file for details. 

このプロジェクトを気に入っていただけたら、[コーヒーを一杯おごって](https://ko-fi.com/aste2d)開発を応援していただけるとうれしいです。
