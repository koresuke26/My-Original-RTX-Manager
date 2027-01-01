# My Original RTX Manager

**Python Edition v6.0.53** ・ Windows ・ Minecraft 統合版

手持ちのブロック画像から「My RTX Pack」を生成し、水の透明度、光、凹凸、反射を調整できる非公式ツールです。レイトレーシングと Vibrant Visuals の利用可否はお使いの環境によって異なります。

## ダウンロードと起動

[Windows 用 Python 版をダウンロード](https://raw.githubusercontent.com/koresuke26/My-Original-RTX-Manager/main/MyOriginalRTXManager_Python_v6.0.53.zip)

1. Minecraft と旧版を終了し、ワールドとパックをバックアップします。
2. ZIP を新しいフォルダーに展開し、MyOriginalRTXManager.pyw を開きます。
3. 初回セットアップで保存済みの素材を選ぶか、blocks.brarchive を枠にドロップします。
4. 生成後、プロフィールを確認して「導入・有効化」を選びます。

Python 3.11 以降、Tkinter、WebP 対応の Pillow 10 以降が必要です。ゲーム本体と標準画像は付属しません。詳細は ZIP 内の README_JA.txt と README_EN.txt をご覧ください。

## 旧版からの移行

v6.0.53 から更新先をこのリポジトリに統一しました。旧版をお使いの方は、初回のみ上記 ZIP から手動で更新してください。旧フォルダーや設定を削除する必要はありません。

[旧版 PUBLIC v1.0.5](https://github.com/koresuke26/My-Original-RTX-Manager/releases/tag/v1.0.5) ・ [リリース履歴](https://github.com/koresuke26/My-Original-RTX-Manager/releases) ・ [itch.io](https://ti63.itch.io/my-original-rtx-manager)

## 更新

アプリ設定 → アプリ情報 → アップデート → GitHub から確認できます。新版を別ファイルに保存した場合は旧版を閉じ、新版を起動してください。旧版で更新できない場合は上の ZIP を使用してください。

## English

My Original RTX Manager generates My RTX Pack from your own block textures. Extract the ZIP and open MyOriginalRTXManager.pyw. See README_EN.txt for requirements and setup.

This is an unofficial tool. It is not affiliated with, approved by or sponsored by Mojang Studios or Microsoft.

## 旧版の機能紹介（PUBLIC v1.0.5）



### Multi Render Core
共通PBR情報を基準に、RTX と Vibrant Visuals へそれぞれ最適化した処理を行う独自マルチ描画技術です。

### External Pack Rebuild
専用パックだけでなく、ユーザーが所有する外部 RTX / PBR リソースパックを解析・調整・再構成できます。

### Lightweight Architecture
主要機能を維持しながら、Python版を約300KB級に抑えた軽量構造を採用しています。

### Safe Processing Architecture
元データを直接破壊的に編集せず、作業用コピー、バックアップ、履歴、診断を組み合わせて処理します。

### 主な機能

- PBR / RTX リソースパック管理
- RTX / VV / RTX+VV / LITE 向け生成・調整
- 外部PBRパック解析
- GPUに応じた推奨設定
- PBR診断
- プリセット管理
- バックアップ・復旧
- 生成履歴管理
- 多言語対応

