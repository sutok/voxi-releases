# Voxi

**🌐 [日本語](#日本語) ・ [English](#english)**

---

<a id="日本語"></a>

## 日本語

ホットキー長押しで録音し、ローカルの Whisper（WhisperKit / CoreML）で文字起こしして
カーソル位置に挿入する macOS メニューバーアプリです。

> 🔒 **音声もテキストも外部に送信しません。** 文字起こしは 100% あなたの Mac 内（オフライン）で完結し、録音した音声は処理後すぐに削除されます。

### ダウンロード

**[➡ 最新版をダウンロード（Releases）](https://github.com/sutok/voxi-releases/releases/latest)**

- `Voxi.dmg` — Apple Silicon・Intel 両対応のユニバーサルバイナリ（Developer ID 署名・公証済み）

### 動作環境

- macOS 13.0 以降 / Apple Silicon・Intel 両対応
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

### プライバシー

- **音声データは外部に送信されません。** 文字起こしはローカルの Whisper（Apple Silicon は WhisperKit / CoreML、Intel は whisper.cpp）で端末内処理され、録音した音声も変換後のテキストもサーバーへアップロードされません。
- **録音は処理後すぐに自動削除。** 録音は一時ファイルとして保存され、文字起こしが終わると即座に削除されます。
- **文字起こし処理自体はネット通信を一切行いません。** 通信が発生するのはモデルの初回ダウンロードとログイン・課金のときだけで、いずれも音声・文字起こし内容を含みません（モデル取得後はオフラインでも文字起こしできます）。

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

> 🔒 **Your audio and text never leave your Mac.** Transcription runs 100% on-device (offline), and recordings are deleted immediately after processing.

### Download

**[➡ Download the latest version (Releases)](https://github.com/sutok/voxi-releases/releases/latest)**

- `Voxi.dmg` — Universal binary for both Apple Silicon and Intel (Developer ID signed & notarized)

### Requirements

- macOS 13.0 or later / Apple Silicon and Intel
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

### Privacy

- **Your audio is never uploaded.** Transcription runs locally with Whisper (WhisperKit / CoreML on Apple Silicon, whisper.cpp on Intel) entirely on your device — neither the recorded audio nor the resulting text is sent to any server.
- **Recordings are deleted automatically.** Audio is kept only as a temporary file and removed the moment transcription finishes.
- **Transcription itself makes no network requests.** The only network traffic is the one-time model download and login/billing, and none of it includes your audio or transcripts (once the model is downloaded, transcription works offline).

### Legal

- [Terms of Service](https://ai-transcribe-5ad04.web.app/legal/terms/)
- [Privacy Policy](https://ai-transcribe-5ad04.web.app/legal/privacy/)
- [Specified Commercial Transaction Act notation](https://voxi.shinyudo.com/tokushoho.html)
- Contact: info@shinyudo.com
