# NexaPyaw — သူငယ်ချင်းများအတွက် Install Guide (Friends Beta v0.1)

**NexaPyaw** ဆိုတာ Burmese + English တွဲပြောလို့ရတဲ့ voice dictation app ပါ။
Hotkey ဖိထားပြီး ပြော၊ လွှတ်လိုက်တာနဲ့ စာက cursor ရှိတဲ့နေရာ (Telegram, Messenger, Notes, ဘယ် app မဆို) မှာ ရိုက်ပြီးသား ဖြစ်သွားမယ်။

> ⚠️ ဒါက friends beta ပါ — official public release မဟုတ်သေးဘူး။ Bug တွေ့ရင် screenshot ပို့ပေးပါ။

---

## ၁။ Download + Install

1. ဒီ link ကနေ နောက်ဆုံး version download လုပ်ပါ:
   **https://github.com/zeus153790/NexaPyaw-releases/releases**
2. `NexaPyaw-macOS.zip` ကို unzip လုပ်ပြီး **NexaPyaw.app** ကို **Applications** folder ထဲ ရွှေ့ပါ။
3. ပထမဆုံးအကြိမ် ဖွင့်တဲ့အခါ double-click မလုပ်ပါနဲ့ — **right-click → Open** လုပ်ပြီး **Open** ကို နှိပ်ပါ။
   (Apple notarization မလုပ်ရသေးလို့ "unidentified developer" warning တက်နိုင်ပါတယ် — ဒါ ပုံမှန်ပါ။)
4. App က menu bar (screen အပေါ်ဘက်) မှာ mic icon လေးအဖြစ် ပေါ်လာပါမယ်။ Dock မှာ မပေါ်ပါဘူး။

**လိုအပ်ချက်:** Apple Silicon Mac (M1 နှင့်အထက်), macOS 14 နှင့်အထက်, internet connection။

## ၂။ Permission ပေးပါ (၂ ခု)

ပထမဆုံး dictation လုပ်တဲ့အခါ macOS က permission တောင်းပါမယ်:

1. **Microphone** — Allow နှိပ်ပါ။
2. **System & App Protection Override** — ဒါက NexaPyaw က စာကို တခြား app တွေထဲ paste လုပ်နိုင်ဖို့ပါ။
   - macOS 27 မှာ ဒီ permission ကို "Accessibility" လို့ မခေါ်တော့ဘဲ **System & App Protection Override** လို့ ခေါ်ပါတယ်။
   - System Settings → Privacy & Security → **System & App Protection Override** → NexaPyaw အတွက် **Override System Protections** ကို ရွေးပါ။
   - ("Choose Apps" ရွေးရင် ရွေးထားတဲ့ app တွေမှာပဲ paste ရပါမယ် — အကုန်ရချင်ရင် Override System Protections ရွေးပါ။)
   - Permission မပေးရင် စာက clipboard ထဲ copy ဖြစ်သွားပြီး **⌘V** ကိုယ်တိုင် နှိပ်ရပါမယ်။

> Version အသစ် update လုပ်တိုင်း Override permission ပြန်ပေးရနိုင်ပါတယ် (beta ကာလအတွင်း)။

## ၃။ ကိုယ်ပိုင် Gemini API Key ယူပါ (Free)

NexaPyaw က transcription အတွက် Google Gemini ကို သုံးပါတယ်။ **လူတိုင်း ကိုယ်ပိုင် free key ယူရပါမယ်** — သူများ key မသုံးပါနဲ့၊ ကိုယ့် key ကိုလည်း ဘယ်သူ့ကိုမှ မမျှပါနဲ့။

1. **https://aistudio.google.com/apikey** ကို သွားပြီး Google account နဲ့ sign in လုပ်ပါ။
2. **Create API key** နှိပ်ပါ (project အသစ် create လုပ်ခိုင်းရင် လုပ်လိုက်ပါ)။
3. Key ကို copy လုပ်ပါ။
4. NexaPyaw menu bar icon → **Settings…** → API key နေရာမှာ paste လုပ်ပြီး Save လုပ်ပါ။
   - Paste မရရင် Settings ထဲက "Paste from clipboard" button သုံးပါ။
   - Key က ကိုယ့် Mac ရဲ့ Keychain ထဲမှာပဲ သိမ်းပါတယ် — ဘယ်ကိုမှ မပို့ပါဘူး (Gemini API ခေါ်တဲ့အခါကလွဲလို့)။
5. Settings ထဲက **Test connection** နှိပ်ပြီး အလုပ်လုပ်လား စစ်ပါ။

**Free quota:** တစ်နေ့ကို request 300 အထိ free ရပါတယ် (ပုံမှန် dictation အတွက် လုံလောက်ပါတယ်)။ Quota ကုန်ရင် နောက်နေ့ ပြန်ရပါမယ်။

## ၄။ VPN / Region သတိထားရန် 🇲🇲

Gemini API က Myanmar region ကို officially support မလုပ်သေးပါဘူး။

- Dictation လုပ်လို့ **"Region မရဘူး — VPN ဖွင့်ပြီး ပြန်စမ်းပါ"** error တက်ရင် **VPN ဖွင့်ပြီး** ပြန်စမ်းပါ။
- VPN မပါဘဲ ရတဲ့သူလည်း ရှိနိုင်ပါတယ် (ISP အပေါ် မူတည်ပါတယ်)။
- Error တက်တိုင်း app က Burmese လို ရှင်းပြပေးပါမယ် — raw error code မပြပါဘူး။

## ၅။ သုံးနည်း

| လုပ်ချင်တာ | နည်းလမ်း |
|---|---|
| Dictation | **⌘ + Ctrl ဖိထား** → ပြော → လွှတ် → စာ paste ဖြစ်သွားမယ် |
| လက်လွတ် အကြာကြီး ပြောချင် | Hotkey ကို **နှစ်ချက် ဆက်တိုက် နှိပ်** (double-tap) → ပြော → တစ်ချက် ပြန်နှိပ်ပြီး ရပ် |
| Cancel | **Esc** |
| Settings | Menu bar mic icon → Settings… (သို့ ⌘,) |
| File transcribe | Menu → **Transcribe file… (⌘T)** — MP3/MP4/M4A/WAV စတဲ့ file ရွေး ဒါမှမဟုတ် drag-drop |
| အရင်စာတွေ ပြန်ကြည့် | Menu → Recent dictations (click လုပ်ရင် copy ဖြစ်မယ်) |

- စာက **auto-send မဖြစ်ပါဘူး** — paste ပဲ ဖြစ်ပြီး Enter ကို ကိုယ်တိုင် နှိပ်ရပါမယ်။
- အချိန်အကန့်အသတ် မရှိပါဘူး — မိနစ်ချီ အကြာကြီး ပြောလို့ရပါတယ်။
- ဆူညံတဲ့နေရာမှာလည်း သုံးလို့ရအောင် noise handling ပါပါတယ်။ အရမ်းဆူရင် pill မှာ သတိပေးပါမယ်။
- Mode တွေ: Chat / Email / Code / Agent — app အလိုက် auto ပြောင်းပါတယ် (Telegram = Chat, VS Code = Code စသဖြင့်)။

## ၆။ Dictionary + Snippets (အရမ်း useful)

Settings ထဲမှာ:

- **Dictionary** — ကိုယ့်နာမည်၊ company နာမည်၊ technical term တွေ ထည့်ထားရင် မှန်မှန်ကန်ကန် ရေးပေးပါမယ်။
  ဥပမာ: `NexaMint, KBZPay, WavePay, dashboard, deploy`
- **Snippets** — အတိုပြောရင် အရှည်ထွက်တဲ့ shortcut:
  - Trigger: `my email` → Expansion: ကိုယ့် email အပြည့်အစုံ
  - Trigger: `my telegram` → Expansion: ကိုယ့် Telegram username
  - Email, phone, link, address တွေအတွက် အရမ်းအဆင်ပြေပါတယ်။

Voice command တွေလည်း ရပါတယ်: "new line" / "စာကြောင်းသစ်" ဆိုရင် စာကြောင်းအသစ်၊ "scratch that" / "အစက ပြန်ပြော" ဆိုရင် နောက်ဆုံးစာကြောင်း ဖျက်ပေးပါမယ်။

## ၇။ Privacy — သိထားသင့်တာ

- အသံက transcription အတွက် **Google Gemini** ဆီ ပို့ပါတယ်။ Offline မဟုတ်သေးပါဘူး။
- **Free tier** မှာ Google က ပို့လိုက်တဲ့ content ကို product improvement အတွက် သုံးနိုင်ပါတယ် (human review ပါနိုင်ပါတယ်)။
  ဒါကြောင့် password, bank အချက်အလက်, အရမ်း sensitive ဖြစ်တာတွေ dictation နဲ့ မပြောပါနဲ့။
- History က ကိုယ့် Mac ထဲမှာပဲ သိမ်းပါတယ် (local only) — Settings ထဲမှာ ဖျက်လို့ရပါတယ်။
- **API key ကို ဘယ်သူ့ကိုမှ မမျှပါနဲ့** — chat ထဲ မပို့ပါနဲ့၊ screenshot ထဲ မပါစေပါနဲ့။

## ၈။ ပြဿနာရှိရင် / Feedback

1. Error pill ကို **screenshot** ရိုက်ပါ။
2. Settings ထဲက **version number** ကို မှတ်ပါ။
3. Zeus ကို screenshot + ဘာလုပ်နေတုန်း ဖြစ်တာလဲ ဆိုတာ ပို့ပေးပါ။

အဖြစ်များတဲ့ ပြဿနာတွေ:
- **စာ paste မဖြစ်** → Override permission ပေးထားလား စစ်ပါ (အပိုင်း ၂)၊ မရရင် ⌘V နှိပ်ပါ။
- **Region error** → VPN ဖွင့်ပါ (အပိုင်း ၄)။
- **Quota error** → တစ်နေ့ 300 request ကုန်သွားတာပါ၊ နောက်နေ့ ပြန်ရပါမယ်။
- **Settings မပွင့်** → App ကို quit လုပ်ပြီး (menu bar icon → Quit) ပြန်ဖွင့်ပါ။

---

*NexaPyaw by NexaMint — Burmese + English hybrid dictation for Mac. Friends beta v0.1*
