# NexaPyaw — သူငယ်ချင်းများအတွက် Install Guide (Friends Beta v0.1)

**NexaPyaw** ဆိုတာ Burmese + English တွဲပြောလို့ရတဲ့ voice dictation app ပါ။
Hotkey ဖိထားပြီး ပြော၊ လွှတ်လိုက်တာနဲ့ စာက cursor ရှိတဲ့နေရာ (Telegram, Messenger, Notes, ဘယ် app မဆို) မှာ ရိုက်ပြီးသား ဖြစ်သွားမယ်။

> ⚠️ ဒါက friends beta ပါ — official public release မဟုတ်သေးဘူး။ Bug တွေ့ရင် screenshot ပို့ပေးပါ။

---

## ၁။ Download + Install

1. ဒီ link ကနေ နောက်ဆုံး version download လုပ်ပါ:
   **https://github.com/zeus153790/NexaPyaw-releases/releases**
2. `NexaPyaw-macOS.zip` ကို unzip လုပ်ပြီး **NexaPyaw.app** ကို **Applications** folder ထဲ ရွှေ့ပါ။
3. **NexaPyaw.app** ကို ဖွင့်ပါ။
4. App က menu bar (screen အပေါ်ဘက်) မှာ mic icon လေးအဖြစ် ပေါ်လာပါမယ်။ Dock မှာ မပေါ်ပါဘူး။

### ⚠️ "Unknown developer" / app ဖွင့်မရဘူး ဆိုရင် (Gatekeeper)

NexaPyaw က friends beta ဖြစ်ပြီး Apple notarization မလုပ်ရသေးလို့ ပထမဆုံးအကြိမ်မှာ macOS က **unknown / unidentified developer** ဆိုပြီး app ကို တန်းဖွင့်ခွင့် မပေးနိုင်ပါဘူး။ ဒါက ပုံမှန်ပါ — အောက်ကအတိုင်း **Open Anyway** နှိပ်ပေးရပါမယ်:

1. Warning box ပေါ်လာရင် **Done** (သို့ **OK**) နှိပ်ပြီး ပိတ်လိုက်ပါ။ **Move to Trash မနှိပ်ပါနဲ့။**
2. **System Settings → Privacy & Security** ကို ဖွင့်ပါ။
3. အောက်ဘက် **Security** အပိုင်းအထိ scroll ဆင်းပါ။
4. NexaPyaw အကြောင်း စာကြောင်းဘေးက **Open Anyway** ကို နှိပ်ပါ။
5. Mac login **password** တောင်းရင် ထည့်ပါ (Touch ID လည်း ရနိုင်ပါတယ်)။
   - ဒီ password က ကိုယ့် Mac ထဲကိုပဲ ထည့်တာပါ — NexaPyaw/Zeus ဆီ မရောက်ပါဘူး။ ဘယ်သူ့ကိုမှ မမျှပါနဲ့။
6. နောက်ထပ် confirm box ပေါ်ရင် **Open** ကို နှိပ်ပါ။
7. App ပွင့်သွားပြီး menu bar မှာ mic icon ပေါ်လာပါမယ်။ နောက်အကြိမ်တွေမှာ ပုံမှန်အတိုင်း ဖွင့်လို့ရပါပြီ။

> တချို့ Mac တွေမှာ **Applications ထဲက NexaPyaw.app ကို right-click (သို့ Control-click) → Open → Open** လုပ်ရုံနဲ့လည်း ရပါတယ်။ အဲဒီနည်းနဲ့ မရရင် အပေါ်က **Open Anyway** နည်းကို သုံးပါ။
>
> **Open Anyway** မတွေ့ရင် app ကို တစ်ကြိမ် ဖွင့်ကြည့်ပြီး (warning တက်အောင်) Privacy & Security ကို ပြန်သွားပါ — အဲဒီအခါမှ button ပေါ်လာတတ်ပါတယ်။
>
> သတိ: **Open Anyway** ကို ဒီ official release page က download လုပ်ထားတဲ့ NexaPyaw အတွက်ပဲ နှိပ်ပါ။ မသိတဲ့နေရာက ရတဲ့ app တွေအတွက် မနှိပ်ပါနဲ့။

**လိုအပ်ချက်:** Apple Silicon Mac (M1 နှင့်အထက်), macOS 14 နှင့်အထက်, internet connection။

## ၂။ Permission ပေးပါ (၂ ခု)

ပထမဆုံး dictation လုပ်တဲ့အခါ macOS က permission တောင်းပါမယ်:

1. **Microphone** — Allow နှိပ်ပါ။
2. **System & App Protection Override** (တချို့ macOS version တွေမှာ **Accessibility**) — ဒါက NexaPyaw က စာကို တခြား app တွေထဲ paste လုပ်နိုင်ဖို့ **မဖြစ်မနေ** လိုပါတယ်။ ဒါမပေးရင် dictation အပြည့်အစုံ မရပါဘူး။
   1. **System Settings → Privacy & Security → System & App Protection Override** ကို ဖွင့်ပါ။
      - macOS 27 မှာ ဒီ permission ကို "Accessibility" လို့ မခေါ်တော့ဘဲ **System & App Protection Override** လို့ ခေါ်ပါတယ်။ Accessibility စာရင်းထဲမှာ NexaPyaw မတွေ့ရင် ဒီနေရာကို ကြည့်ပါ။
      - macOS version အဟောင်းတွေမှာတော့ **Privacy & Security → Accessibility** ထဲမှာ ရှိနိုင်ပါတယ်။
   2. စာရင်းထဲမှာ **NexaPyaw** မရှိရင် **+ (အပေါင်း)** ကို နှိပ်ပြီး **Applications → NexaPyaw.app** ကို ရွေးထည့်ပါ။
   3. NexaPyaw ကို ရွေးပြီး **Override System Protections** ကို choose လုပ်ပါ။
      - ("Choose Apps" ရွေးရင် ရွေးထားတဲ့ app တွေမှာပဲ paste ရပါမယ် — app တိုင်းမှာ သုံးချင်ရင် **Override System Protections** ကိုပဲ ရွေးပါ။)
   4. Confirm box တွေ ပေါ်လာရင် **OK / Allow** အကုန် နှိပ်ပေးပါ။ Password တောင်းရင် Mac login password ထည့်ပါ။
   5. ပြီးရင် NexaPyaw ကို **quit လုပ်ပြီး ပြန်ဖွင့်ပါ** (menu bar mic icon → Quit → Applications ကနေ ပြန်ဖွင့်)။ ဒါမှ permission အသစ် သေချာ အလုပ်လုပ်ပါတယ်။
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
- **App ဖွင့်မရ / unknown developer** → အပိုင်း ၁ က **Open Anyway** အဆင့်တွေ လုပ်ပါ။
- **စာ paste မဖြစ်** → Override permission ပေးထားလား စစ်ပါ (အပိုင်း ၂)၊ မရရင် ⌘V နှိပ်ပါ။
- **Region error** → VPN ဖွင့်ပါ (အပိုင်း ၄)။
- **Quota error** → တစ်နေ့ 300 request ကုန်သွားတာပါ၊ နောက်နေ့ ပြန်ရပါမယ်။
- **Settings မပွင့်** → App ကို quit လုပ်ပြီး (menu bar icon → Quit) ပြန်ဖွင့်ပါ။

---

*NexaPyaw by NexaMint — Burmese + English hybrid dictation for Mac. Friends beta v0.1*
