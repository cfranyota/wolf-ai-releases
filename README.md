# Wolf AI

Live call coaching for real estate agents, for Mac, Windows and Android tablets. Wolf AI listens to your calls, follows your script, and suggests what to say next.

**Free beta.** This repository holds the downloads only.

## Mac

**[Download the latest Mac version](https://github.com/cfranyota/wolf-ai-releases/releases/latest)**

Pick the DMG for your Mac (Apple menu › About This Mac):

- **Apple Silicon** (Chip: Apple M1, M2, M3 or M4): `Wolf-AI-vX.Y.Z-mac-arm64.dmg`
- **Intel** (Processor: Intel): `Wolf-AI-vX.Y.Z-mac-x64.dmg`

To install:

1. Open the DMG and drag **Wolf AI** into **Applications**. If you have an older version, replace it.
2. Open Wolf AI from Applications. macOS says it can't verify the app, because this build isn't notarized by Apple. Click **Done**.
3. Open **System Settings › Privacy & Security**, scroll down, click **Open Anyway** next to the Wolf AI message, and confirm.

## Windows (beta)

**[Download the latest Windows version](https://github.com/cfranyota/wolf-ai-releases/releases/latest)**: `Wolf-AI-Setup-X.Y.Z-x64.exe`, for Windows 10 and 11.

To install:

1. Run the installer. It installs for your user account only (no administrator rights needed) and adds Desktop and Start menu shortcuts.
2. If Windows says **"Windows protected your PC"**, click **More info**, then **Run anyway**.

## Android tablets (beta)

**[Download the latest Android version](https://github.com/cfranyota/wolf-ai-releases/releases/latest)**: `Wolf-AI-vX.Y.Z-android.apk`, for tablets with Android 10 or later.

Wolf AI floats in a window over whatever app you're using. Android only lets the app that's on a call hear it, so Wolf AI can't listen to a call made on the tablet itself. Make the call on your phone or computer, put it on **speaker**, and set the tablet beside it: Wolf AI's microphone hears both of you and tells your voices apart.

To install:

1. Open this page on the tablet, download the APK and open it.
2. If Android asks, allow installs from your browser (**Settings › Allow from this source**), then go back and tap **Install**. If Play Protect warns that it doesn't recognize the app, tap **More details › Install anyway**.
3. Open Wolf AI and allow **Microphone**, **Display over other apps** (find Wolf AI in the list and switch it on) and **Notifications**, then tap **Start Wolf AI**.

Drag the bar at the top to move the window and the corner to resize it. **–** shrinks it to a bubble; tap the bubble to bring it back.

## Set up

The first time Wolf AI opens, a welcome tour walks you through everything:

- **Your profile:** your name, company and area, used in the scripts.
- **Deepgram API key:** live transcription.
- **AI Engine:** Claude, ChatGPT, Grok, Groq, Gemini, DeepSeek, OpenRouter, Ollama or any OpenAI-compatible service, and its key.
- **Microphone:** on a Mac, allow it when macOS asks. On Windows it's on unless switched off in Settings › Privacy & security › Microphone. On Android, allow it on the setup screen.
- **System audio**, to hear the other side of the call:
  - **Mac:** needs macOS 14.2 or later. Switch Wolf AI on under **Screen & System Audio Recording** when asked, then reopen Wolf AI.
  - **Windows:** works without setup.
  - **Android:** not available. Use **Call on speaker** (on by default): the call plays out loud next to the tablet, and **Swap voices** fixes it if Wolf AI mixes up who's who.

You can change any of these later in the **…** menu › **Settings**.

## Updates

From version 1.0.8, Wolf AI keeps itself up to date. It downloads a new version in the background and tells you when it's ready, never during a call.

- **Mac and Windows:** click **Restart** to switch right away, or carry on: the new version goes in the next time you quit.
- **Android:** tap **Update**. The first time, Android asks you to let Wolf AI install updates (**Allow from this source**).

You can also check yourself in the **…** menu › **Settings** › **Updates**. If you have 1.0.7 or older, install 1.0.8 by hand once, as above.

Each release lists what's new and includes `SHA256SUMS.txt` with the checksums of its downloads.
