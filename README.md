# Voxi

**🌐 [日本語](#日本語) ・ [English](#english)**

---

<a id="日本語"></a>

## 日本語

ホットキー長押しで録音し、ローカルの Whisper（WhisperKit / CoreML）で文字起こしして
カーソル位置に挿入する macOS メニューバーアプリです。

### ダウンロード

**[➡ 最新版をダウンロード（Releases）](https://github.com/sutok/voxi-releases/releases/latest)**

- `Voxi.dmg` — Apple Silicon（M1 以降）専用（Developer ID 署名・公証済み）。Intel Mac は現在非対応です。

### 動作環境

- macOS 13.0 以降 / Apple Silicon（M1 以降）専用
- 初回起動時に Whisper medium モデル（約1.4GB）を自動ダウンロードします（以降はキャッシュを再利用）。

### インストール

1. DMG を開き、`Voxi.app` を「アプリケーション」へドラッグ。
2. 起動するとメニューバーに常駐します。初回はマイクとアクセシビリティの許可を行ってください。
3. ホットキーを長押ししている間に録音 → 離すと文字起こしし、カーソル位置に挿入します。

### アンインストール

アプリ本体はゴミ箱に入れるだけで削除できます。完全に消す場合は以下も削除してください。

```sh
rm -rf /Applications/Voxi.app                          # 本体
rm -rf ~/Library/Application\ Support/Voxi             # ダウンロード済みモデル（約1.4GB）
rm -f  ~/Library/Preferences/com.shinyudo.voxi.plist  # 設定（任意）
```

> モデルだけなら、アプリの「設定 → ダウンロード済みデータ → ダウンロード済みモデルを削除」からも消せます。

### 法的情報

- [利用規約](https://ai-transcribe-5ad04.web.app/legal/terms/)
- [プライバシーポリシー](https://ai-transcribe-5ad04.web.app/legal/privacy/)
- [特定商取引法に基づく表記](https://voxi.shinyudo.com/tokushoho.html)
- お問い合わせ：info@shinyudo.com

---

<a id="english"></a>

## English

A macOS menu bar app that records while you hold down a hotkey, transcribes locally
with Whisper (WhisperKit / CoreML), and inserts the text at your cursor.

### Download

**[➡ Download the latest version (Releases)](https://github.com/sutok/voxi-releases/releases/latest)**

- `Voxi.dmg` — Apple Silicon (M1 or later) only (Developer ID signed & notarized). Intel Macs are not currently supported.

### Requirements

- macOS 13.0 or later / Apple Silicon (M1 or later) only
- On first launch, the Whisper medium model (about 1.4 GB) is downloaded automatically (cached for subsequent runs).

### Install

1. Open the DMG and drag `Voxi.app` into your Applications folder.
2. Launch it; the app lives in the menu bar. On first launch, grant Microphone and Accessibility permissions.
3. Hold the hotkey to record → release to transcribe and insert the text at your cursor.

### Uninstall

You can remove the app simply by moving it to the Trash. To delete everything, also remove:

```sh
rm -rf /Applications/Voxi.app                          # the app
rm -rf ~/Library/Application\ Support/Voxi             # downloaded model (about 1.4 GB)
rm -f  ~/Library/Preferences/com.shinyudo.voxi.plist  # settings (optional)
```

> To delete only the model, you can also use the app's "Settings → Downloaded data → Delete downloaded model."

### Legal

- [Terms of Service](https://ai-transcribe-5ad04.web.app/legal/terms/)
- [Privacy Policy](https://ai-transcribe-5ad04.web.app/legal/privacy/)
- [Specified Commercial Transaction Act notation](https://voxi.shinyudo.com/tokushoho.html)
- Contact: info@shinyudo.com
