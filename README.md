# Moblin QR Code Generator

A simple web page that makes a QR code for importing stream settings into [Moblin](https://github.com/eerimoq/moblin), the free iOS app for IRL streaming.

Fill in your stream details and scan the code with your iPhone camera. Moblin opens and adds the stream with all your settings.

**Live page:** `https://<your-username>.github.io/<repo>/`

## Features

- **Stream:** name, protocol (SRTLA, SRT, RTMP, RTMPS, RIST, WHIP), URL, set as active stream
- **Video:** codec (HEVC / H.264), resolution (360p–4K), frame rate, max bitrate, keyframe interval, B-frames
- **Audio:** bitrate (64–256 kbps)
- **SRT:** latency, adaptive bitrate
- **Optional:** OBS WebSocket, Twitch and Kick channels
- Download the QR code as a PNG, copy the `moblin://` link, or open it directly in Moblin on iPhone

## Privacy

Everything runs in your browser. Nothing is sent to a server, and there are no external scripts or trackers. The page also works offline.

> ⚠️ The QR code contains your stream key and any passwords you enter. Don't share it publicly.

## How to import

1. **Scan:** point the iPhone Camera app at the QR code and tap the Moblin link.
2. **Or tap the link:** on the iPhone, open this page and tap **Open in Moblin**.
3. **Or use the clipboard:** copy the link, then in Moblin go to **Settings → Import and export settings → Import from clipboard**.

## Hosting your own copy

The whole tool is one file, `index.html`.

1. Fork or create a repo containing `index.html`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. The page will be live at `https://<your-username>.github.io/<repo>/` within a minute or two.

You can also just open `index.html` locally in any browser.

## How it works

The page builds a JSON blob in Moblin's settings-import format and adds it to a `moblin://?` URL:

```
moblin://?{"streams":[{"name":"My%20Stream","url":"srtla://example.com:5000%3Fstreamid=abc","video":{"codec":"H.265/HEVC","resolution":"1920x1080","fps":30,"bitrate":6000000},"audio":{"bitrate":128000},"srt":{"latency":2000,"adaptiveBitrateEnabled":true}}]}
```

The QR code is drawn using [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT), which is included in the file.

## Credits

- [Moblin](https://github.com/eerimoq/moblin) by Erik Moqvist
- Inspired by the [IRLHosting Moblin QR tool](https://irlhosting.com/tools/moblin-qr-code)
- ✳ Made with [Claude](https://claude.ai) by Anthropic

Not affiliated with the Moblin project.
