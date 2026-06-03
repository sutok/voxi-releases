# Voxi

ホットキー長押しで録音し、ローカルの Whisper（WhisperKit / CoreML）で文字起こしして
カーソル位置に挿入する macOS メニューバーアプリです。

> このリポジトリは**配布専用**です（アプリ本体のソースコードは非公開）。

## ダウンロード

**[➡ 最新版をダウンロード（Releases）](https://github.com/sutok/voxi-releases/releases/latest)**

- `Voxi.dmg` — Intel / Apple Silicon 両対応のユニバーサルバイナリ（Developer ID 署名・公証済み）

## 動作環境

- macOS 13.0 以降
- 初回起動時に Whisper medium モデル（約1.4GB）を自動ダウンロードします（以降はキャッシュを再利用）。

## インストール

1. DMG を開き、`Voxi.app` を「アプリケーション」へドラッグ。
2. 起動するとメニューバーに常駐します。初回はマイクとアクセシビリティの許可を行ってください。
3. ホットキーを長押ししている間に録音 → 離すと文字起こしし、カーソル位置に挿入します。

## アンインストール

アプリ本体はゴミ箱に入れるだけで削除できます。完全に消す場合は以下も削除してください。

```sh
rm -rf /Applications/Voxi.app                          # 本体
rm -rf ~/Library/Application\ Support/Voxi             # ダウンロード済みモデル（約1.4GB）
rm -f  ~/Library/Preferences/com.shinyudo.voxi.plist  # 設定（任意）
```

> モデルだけなら、アプリの「設定 → ダウンロード済みデータ → ダウンロード済みモデルを削除」からも消せます。
