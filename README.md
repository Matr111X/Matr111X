<p align="center">
  <img src="https://raw.githubusercontent.com/Matr111X/Matr111X/main/banner.png?v=3" alt="Matr1X AI — Local AI / Voice / macOS" width="100%">
</p>

### Local speech recognition for Apple Silicon.

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=4000&pause=1800&color=EAC88D&background=111112&center=true&vCenter=true&width=600&height=44&lines=LiveCaption+%C2%B7+Voice+Engine+%C2%B7+Dashboard;Whisper+Turbo+8-bit+on+MLX;Audio+stays+local,+translation+is+opt-in." alt="LiveCaption · Voice Engine · Dashboard — Whisper Turbo 8-bit on MLX — Audio stays local, translation is opt-in.">
</p>

Matr1X LiveCaption turns system audio into bilingual subtitles. Matr1X Voice Engine puts Mandarin and English dictation into Hermes Agent. Both run Whisper on the Mac itself — audio never leaves the machine, and text goes to a network service only when you choose one.

> 我希望语音输入能听懂中英文混说，也能分清停顿和句号。

---

## What I'm building

**[Matr1X LiveCaption](https://github.com/Matr111X/Matr1X-LiveCaption)** — *menu-bar live captions*  
Real-time bilingual subtitles for whatever the Mac is playing: Whisper large-v3-turbo in 8-bit on Apple Silicon, with Apple offline translation or your own API key.  
`macOS 26+` `Swift` `MLX` `v2.2.5`

**Matr1X Voice Engine** — *dictation for Hermes Agent*  
Local Mandarin and English speech recognition for Apple Silicon: mixed-language sentences, quiet endings and natural pauses, with Whisper Turbo and Silero VAD bundled for offline use.  
`Apple Silicon` `Python` `Whisper` `v1.5.0`

**Matr1X Dashboard** — *one workspace for Hermes*  
A black-and-gold panel for model choice, balance, voice settings and vocabulary; the same interface on every Mac, while accounts and conversations stay on each machine.  
`macOS` `JavaScript`

*LiveCaption is public; Voice Engine and Dashboard are private while they're being finished.*

---

## How I build

- **On-device by default.** Audio is recognised locally; nothing audible leaves the Mac.
- **Consent before the network.** Cloud correction and translation are opt-in per provider, and each key lives in the macOS keychain.
- **Native macOS.** Menu-bar apps, floating caption panels, system capture permissions — finished the Mac way.

## Stack

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/swift/EAC88D"><img alt="Swift" src="https://cdn.simpleicons.org/swift/A8834A" height="26"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/python/EAC88D"><img alt="Python" src="https://cdn.simpleicons.org/python/A8834A" height="26"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/apple/EAC88D"><img alt="Apple / macOS" src="https://cdn.simpleicons.org/apple/A8834A" height="26"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/ffmpeg/EAC88D"><img alt="FFmpeg" src="https://cdn.simpleicons.org/ffmpeg/A8834A" height="26"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/huggingface/EAC88D"><img alt="Hugging Face" src="https://cdn.simpleicons.org/huggingface/A8834A" height="26"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/onnx/EAC88D"><img alt="ONNX Runtime" src="https://cdn.simpleicons.org/onnx/A8834A" height="26"></picture>
</p>

<img alt="Swift 5" src="https://img.shields.io/badge/Swift-5-111112?style=flat-square&labelColor=2B2A27&logo=swift&logoColor=EAC88D"> <img alt="Python 3.12" src="https://img.shields.io/badge/Python-3.12-111112?style=flat-square&labelColor=2B2A27&logo=python&logoColor=EAC88D"> <img alt="macOS 26+ · Arm64" src="https://img.shields.io/badge/macOS%2026%2B-Arm64-111112?style=flat-square&labelColor=2B2A27&logo=apple&logoColor=EAC88D">

---

*Latest — Matr1X LiveCaption 2.2.5: key connection test and masked, copyable keys; subtitle colour and font.*

![Profile views](https://komarev.com/ghpvc/?username=Matr111X&label=profile%20views&color=111112&style=flat-square&labelColor=2B2A27)
