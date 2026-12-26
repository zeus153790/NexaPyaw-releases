# NexaPyaw — Releases

**Burmese + English hybrid voice dictation for Mac.**
Hold a hotkey, speak Burmese, English, or both mixed together — NexaPyaw types it into whatever app you're using.

> This repository only hosts release downloads. The source code lives in a private repository.
> **Friends beta** — not an official public release yet.

## Download

👉 **[Latest release](https://github.com/zeus153790/NexaPyaw-releases/releases/latest)**

Download `NexaPyaw-macOS.zip`, unzip, move **NexaPyaw.app** to Applications, then open it.

📖 **မြန်မာလို အဆင့်ဆင့် install guide: [INSTALL-GUIDE.md](INSTALL-GUIDE.md)** — ပထမဆုံးဖွင့်ရင် Gatekeeper / Override permission အဆင့်တွေ ပါပါတယ်၊ မဖြစ်မနေ ဖတ်ပါ။

### ⚠️ ပထမဆုံးဖွင့်ရင် "unknown developer" လို့ ပိတ်ထားရင်

NexaPyaw က friends beta ဖြစ်ပြီး Apple notarization မလုပ်ရသေးလို့ macOS က ပထမအကြိမ်မှာ တန်းဖွင့်ခွင့် မပေးနိုင်ပါဘူး။ ဒါ ပုံမှန်ပါ:

1. Warning box မှာ **Done / OK** နှိပ်ပါ (**Move to Trash မနှိပ်ပါနဲ့**)။
2. **System Settings → Privacy & Security** → အောက်ဘက် **Security** အပိုင်းမှာ **Open Anyway** နှိပ်ပါ။
3. Mac login **password** တောင်းရင် ထည့်ပါ (ကိုယ့် Mac ထဲကိုပဲ ထည့်တာပါ — ဘယ်သူ့ကိုမှ မမျှပါနဲ့)။
4. Confirm box မှာ **Open** နှိပ်ပါ။ App က menu bar မှာ mic icon အဖြစ် ပွင့်လာပါမယ်။

> တချို့ Mac မှာ **right-click → Open → Open** နဲ့လည်း ရပါတယ်။ မရရင် အပေါ်က **Open Anyway** နည်းကို သုံးပါ။ **Open Anyway** ကို ဒီ official release က download လုပ်ထားတဲ့ NexaPyaw အတွက်ပဲ နှိပ်ပါ။

## Requirements

- Apple Silicon Mac (M1 or later)
- macOS 14 or later
- Internet connection (transcription runs on Google Gemini)
- Your own free Gemini API key — get one at https://aistudio.google.com/apikey
  (never share your key with anyone)

## Quick start

1. Launch NexaPyaw — it lives in the menu bar (mic icon), not the Dock.
2. Grant **Microphone** permission, and **System & App Protection Override**
   so it can paste into other apps — this one is required for full dictation:
   **System Settings → Privacy & Security → System & App Protection Override**
   → **+** → add **Applications → NexaPyaw.app** (if not listed) →
   choose **Override System Protections** → **OK / Allow** on every confirm box
   (enter your Mac password if asked) → quit and reopen NexaPyaw.
   On macOS 27 this permission replaces the old "Accessibility" listing for apps
   like this; on older macOS it may be under **Privacy & Security → Accessibility**.
3. Menu bar icon → **Settings…** → paste your Gemini API key → Save → **Test connection**.
4. **Hold ⌘ + Ctrl**, speak, release — text appears at your cursor.
   Double-tap the hotkey for hands-free long dictation. Esc cancels.
   Text is pasted, never auto-sent.

**Region note:** the Gemini API does not officially support Myanmar yet.
If you see a region error, turn on a VPN and try again.

## Features (v0.1)

- Burmese + English code-switching dictation, no duration cap
- Hold-to-talk + double-tap hands-free, customizable hotkey
- Compact liquid-glass pill with live waveform and transcribing animation
- Modes: Chat / Email / Code / Agent (auto by app)
- Personal dictionary + snippets (say "my email", get your full email)
- File transcription: MP3/MP4/M4A/WAV and more → text, .txt, .srt
- Local history (last 100), copy-only or paste output
- Noise handling for loud environments, Burmese error messages
- Backup API keys with automatic rotation on quota

## Privacy

- Audio is sent to **Google Gemini** for transcription. This is not offline yet.
- On Gemini's **free tier**, Google may use submitted content to improve its
  products, possibly including human review. Don't dictate passwords or
  sensitive information.
- Your API key is stored only in your Mac's Keychain.
- Dictation history stays on your Mac.

## Feedback

Found a bug? Screenshot the error pill, note the version in Settings,
and send both to Zeus. Thank you for testing! 🎙️

---

*NexaPyaw by [NexaMint](https://nexamint.tech)*
