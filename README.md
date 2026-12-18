# AYRO HEX — iPhone অনলাইন অডিও ও HLS ভিডিও স্ট্রিমিং অ্যাপ

**AYRO HEX** একটি অরিজিনাল অনলাইন মিউজিক এবং এইচএলএস (HLS) ভিডিও স্ট্রিমিং প্রজেক্ট, যা **Flutter (Dart)**, **iOS Native Swift (`AVPlayer`, `AVPictureInPictureController`, `AVAudioSession`, `StoreKit 2`)**, এবং একটি সুরক্ষিত **TypeScript KeyAuth v1.3 এনটাইটেলমেন্ট ব্যাকএন্ড সার্ভার** দিয়ে নির্মিত।

---

## ১. আর্কিটেকচার ও নিরাপত্তা মূলনীতি

- **অনলাইন-অনলি স্ট্রিমিং (Online-Only):** অ্যাপে কোনো মিডিয়া ডাউনলোড বাটন, ফাইল এক্সপোর্ট, অফলাইন মোড বা স্থায়ী মিডিয়া ক্যাশ নেই। শুধুমাত্র সাময়িক প্লেব্যাক বাফারিং ব্যবহৃত হয়। ইন্টারনেট বিচ্ছিন্ন হলে `“ইন্টারনেট সংযোগ নেই”` দেখায়, বর্তমান টাইমস্ট্যাম্প সংরক্ষণ করে এবং সংযোগ ফিরলে নিরাপদে প্লেব্যাক পুনরায় শুরু করে।
- **সার্ভার-সাইড KeyAuth v1.3 ভেরিফিকেশন:** মোবাইল অ্যাপ কখনোই সরাসরি KeyAuth-এ কল করে না বা আপস্ট্রিম URL ওভাররাইড গ্রহণ করে না। অ্যাপ শুধুমাত্র `BACKEND_BASE_URL`-এ কল করে (`/v1/activate`, `/v1/entitlement`, `/v1/refresh`, `/v1/logout`, `/v1/catalog`)।
- **কীচেইন ও জিরো প্লেইনটেক্সট কী:** ফোনের iOS Keychain-এ শুধুমাত্র একটি র‍্যান্ডম `installationId` (হার্ডওয়্যার ফিঙ্গারপ্রিন্টিং ছাড়া) এবং সার্ভার থেকে ইস্যু করা ওপেক (opaque) মেয়াদযুক্ত `sessionToken` সংরক্ষিত থাকে। প্লেইনটেক্সট লাইসেন্স কী কখনোই ডিস্ক, ডেটাবেস বা লগে সংরক্ষণ করা হয় না।
- **Ed25519 রেসপন্স সিগনেচার যাচাই:** ব্যাকএন্ড সার্ভার KeyAuth v1.3-এর প্রতিটি রেসপন্সে `x-signature-ed25519` এবং `x-signature-timestamp` হেডার অফিশিয়াল Ed25519 পাবলিক কী দ্বারা যাচাই করে।
- **ওনার সেটআপ টুল বিচ্ছিন্নতা:** `tools/owner-setup/` শুধুমাত্র লোকাল ব্র্যান্ডিং ও এনভায়রনমেন্ট টেমপ্লেট তৈরির জন্য। এটি `pubspec.yaml` এবং ডিস্ট্রিবিউটেড IPA থেকে সম্পূর্ণ বাইরে রাখা হয়েছে।

---

## ২. টুল ভার্সন ও iOS Deployment Target (`15.0`) নির্বাচনের কারণ

- **যাচাইকৃত লোকাল রানটাইম ভার্সন:**
  - Node.js: `v26.13.1`
  - npm: `11.20.0` (লকফাইল: `backend/package-lock.json`)
  - TypeScript: `^5.7.3`
  - Flutter / Dart টার্গেট: Flutter Stable (`>=3.22.0`), Dart SDK (`>=3.4.0 <4.0.0`) — macOS/Linux CI ওয়ার্কফ্লোতে স্বয়ংক্রিয়ভাবে যাচাইকৃত।
- **কেন iOS Deployment Target `15.0` নির্বাচন করা হয়েছে (`ios/Podfile`):**
  1. `StoreKit 2`-এর নেটিভ ক্রিপ্টোগ্রাফিক ট্রানজ্যাকশন যাচাই (`Transaction.currentEntitlements`) চালানোর জন্য ন্যূনতম **iOS 15.0** প্রয়োজন।
  2. `AVPictureInPictureController`-এর ইনলাইন অটোমেটিক PiP ট্রানজিশন (`canStartPictureInPictureAutomaticallyFromInline`, iOS 14.2+) এবং ব্যাকগ্রাউন্ড অডিও সেশন নিরবচ্ছিন্নভাবে কাজ করে।
  3. নির্বাচিত সব প্যাকেজ (`just_audio`, `audio_service`, `audio_session`, `flutter_secure_storage`, `sqflite`, `video_player`, `in_app_purchase`, `youtube_player_iframe`) iOS 15.0+ এর সাথে সম্পূর্ণ সামঞ্জস্যপূর্ণ।

---

## ৩. লোকাল প্রিভিউ ও ওনার সেটআপ টুল চালানোর নিয়ম

### দ্রুত প্রিভিউ চালু করুন (Windows PowerShell):
```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\start-preview.ps1
```

### অথবা আলাদা টার্মিনালে চালু করুন:
1. **KeyAuth TypeScript ব্যাকএন্ড চালু করুন (`http://127.0.0.1:8787`):**
   ```powershell
   cd "d:\AYRO HEX\backend"
   npm install
   npm run build
   npm start
   ```
2. **ওনার সেটআপ ও লাইভ ব্রাউজার সিমুলেশন প্রিভিউ চালু করুন (`http://127.0.0.1:4173`):**
   ```powershell
   cd "d:\AYRO HEX\tools\owner-setup"
   npm start
   ```
   - অ্যাপ প্রিভিউ: `http://127.0.0.1:4173/preview`
   - ওনার ব্র্যান্ডিং সেটআপ পেজ: `http://127.0.0.1:4173/setup`
3. **Flutter SDK ইনস্টল থাকলে সরাসরি Flutter Web চালু করুন:**
   ```powershell
   cd "d:\AYRO HEX"
   flutter pub get
   flutter run -d chrome --web-port 8080
   ```

> **ডেমো কী (`BUILD_MODE = "private_demo"` শুধুমাত্র ডেভেলপমেন্টে কাজ করে):**
> - সফল অ্যাক্টিভেশন ও গ্লাস ট্রানজিশন: `DEMO-OK`
> - মেয়াদোত্তীর্ণ কী ত্রুটি: `DEMO-EXPIRED`
> - ভুল কী ত্রুটি: `DEMO-INVALID`
> - বাতিল/নিষিদ্ধ কী ত্রুটি: `DEMO-REVOKED`
> - ডিভাইস সীমা পূর্ণ ত্রুটি: `DEMO-DEVICE-LIMIT`
> *(রিলিজ বা `private_test` / `app_store` মোডে এই ডেমো কীগুলো স্বয়ংক্রিয়ভাবে ব্লক থাকে — অটোমেটেড টেস্ট দ্বারা প্রমাণিত।)*

---

## ৪. ব্র্যান্ডিং ও লোগো পরিবর্তন করার নিয়ম

1. ব্রাউজারে `http://127.0.0.1:4173/setup` ওপেন করুন অথবা সরাসরি `config/brand.json` সম্পাদনা করুন।
2. **App Logo** এবং **Telegram Channel Logo**-এর জন্য দুটি আলাদা আপলোড ও স্কয়ার ক্রপ প্রিভিউ কন্ট্রোল ব্যবহার করুন।
3. **Save & Sync Brand Assets** চাপলে:
   - `assets/brand/app_logo.png` এবং `assets/brand/channel_logo.png` সংরক্ষিত হবে।
   - ১০২৪×১০২৪ ওপেক স্কয়ার মাস্টার (`assets/brand/app_icon_1024.png`) থেকে iOS-এর সব হোম স্ক্রিন আইকন (`ios/Runner/Assets.xcassets/AppIcon.appiconset/`) তৈরি হবে।
   - `ios/Runner/Info.plist`-এ অ্যাপের নাম (`APP_NAME`) এবং Xcode প্রজেক্টে `BUNDLE_ID` সিঙ্ক হবে।
   - লোকাল ডেভেলপমেন্ট (`backend/.env.local`) এবং প্রোডাকশন সার্ভার (`backend/.env.production.template`) এনভায়রনমেন্ট ফাইল আলাদাভাবে তৈরি হবে।

---

## ৫. KeyAuth ড্যাশবোর্ডে অ্যাপ নির্বাচন ও নতুন টেস্ট কী তৈরি করার নিয়ম

1. আপনার KeyAuth ড্যাশবোর্ডে (`https://keyauth.cc/app/`) লগইন করুন।
2. বাম পাশের অ্যাপ তালিকা থেকে ঠিক **`SHADOW HUB PANEL`** অ্যাপ্লিকেশনটি নির্বাচন করুন।
3. **Application Settings** পেজে গিয়ে মিলিয়ে নিন:
   - Application Name: `SHADOW HUB PANEL`
   - Owner ID: আপনার ১০-অক্ষরের Account Owner ID (`backend/.env.local`-এ সেট করুন)
   - Version: `1.0`
   - HWID Lock: সক্রিয় রাখুন (আমাদের অ্যাপ হার্ডওয়্যার ট্র্যাক না করে iOS Keychain-এর র‍্যান্ডম `installationId` পাঠায়, যা ডিভাইস পলিসি মেনে চলে)।
4. **Licenses** ট্যাবে যান -> **Create A License** ক্লিক করুন:
   - Amount: `1`
   - License Mask: ডিফল্ট (`******-******-******-******`)
   - License Level / Subscription: আপনার সাবস্ক্রিপশন লেভেল (যেমন `default` বা `1`)
   - Expiry Duration: যেমন `1 Day` (টেস্টের জন্য)
5. তৈরি হওয়া নতুন টেস্ট কী কপি করে সরাসরি অ্যাপের **“লাইসেন্স কী লিখুন”** বক্সে পেস্ট করে পরীক্ষা করুন। *(নিরাপত্তার স্বার্থে কখনোই লাইভ লাইসেন্স কী, Application Secret, বা Seller Key কোনো চ্যাট প্রম্পট বা গিট রিপোজিটরিতে পেস্ট করবেন না।)*

---

## ৬. বাস্তব iPhone হার্ডওয়্যার যাচাইকরণ চেকলিস্ট (Physical iPhone QA Checklist)

প্রকৃত iPhone ডিভাইসে রিলিজ/টেস্ট বিল্ড ইনস্টল করার পর নিচের তালিকাটি পরীক্ষা করুন:

- [ ] **স্ক্রিন লক ও ব্যাকগ্রাউন্ড অডিও (Screen Lock):** একটি অডিও স্ট্রিম চালু করে iPhone-এর পাওয়ার বাটন চেপে স্ক্রিন লক করুন। অডিও নিরবচ্ছিন্নভাবে চলতে হবে এবং Lock Screen / Dynamic Island-এ আর্টওয়ার্ক, ট্র্যাকের নাম, Play/Pause এবং Seek কন্ট্রোল কাজ করতে হবে।
- [ ] **পিকচার-ইন-পিকচার (Picture-in-Picture / PiP):** Video ট্যাব থেকে একটি HLS ভিডিও চালু করে হোম সোয়াইপ করুন বা PiP আইকনে ট্যাপ করুন। ভাসমান PiP উইন্ডোতে ভিডিও চলতে হবে এবং PiP-এর Return আইকনে ট্যাপ করলে অ্যাপের ভিডিও স্ক্রিনে সঠিকভাবে ফিরে আসতে হবে।
- [ ] **ফোন কল ও সিরি ইন্টারাপশন (Phone Calls & Siri):** অডিও চলাকালীন ইনকামিং ফোন কল এলে প্লেব্যাক স্বয়ংক্রিয়ভাবে পজ হবে এবং কল শেষ হলে নিরাপদে পুনরায় চালু হবে।
- [ ] **ব্লুটুথ ও এয়ারপডস কন্ট্রোল (Bluetooth / Headset):** AirPods বা ব্লুটুথ হেডসেট থেকে Play/Pause/Next ট্যাপ কাজ করছে কি না দেখুন। হেডফোন হঠাৎ খুলে ফেললে (`becomingNoisy`) প্লেব্যাক সাথে সাথে পজ হতে হবে।
- [ ] **টেলিগ্রাম লিংক হ্যান্ডলিং (Telegram Links):** `TELEGRAM_CHANNEL_URL` খালি থাকলে বাটন লুকানো থাকবে। বৈধ `https://t.me/...` লিংক দিলে ট্যাপ করার পর টেলিগ্রাম অ্যাপে (অথবা টেলিগ্রাম না থাকলে Safari ব্রাউজারে) চ্যানেলটি ওপেন হবে।
- [ ] **অফলাইন আচরণ (Airplane Mode):** স্ট্রিম চলাকালীন Airplane Mode অন করলে `“ইন্টারনেট সংযোগ নেই”` ব্যানার দেখাবে ও পজিশন সংরক্ষিত থাকবে; Airplane Mode অফ করলে একই টাইমস্ট্যাম্প থেকে স্ট্রিম পুনরায় শুরু হবে।

---

## ৭. প্রোডাকশন ভ্যালিডেশন ও Signed IPA বিল্ড

- **Unsigned iOS Compile Check (macOS):**
  ```bash
  bash scripts/sync-brand.sh
  flutter pub get
  flutter build ios --release --no-codesign
  ```
- **Signed Production IPA Build (macOS / GitHub Actions):**
  প্রোডাকশন বিল্ডের আগে `config/brand.json`-এ `buildMode` অবশ্যই `private_test` অথবা `app_store` হতে হবে এবং আসল `https://` `backendBaseUrl` ও `authorizedCatalogUrl` সেট থাকতে হবে (`private_demo` বা মক অথেনটিকেশন থাকলে বিল্ড সাথে সাথে ব্যর্থ হবে):
  ```bash
  bash scripts/sync-brand.sh --validate-production
  (cd backend && npm ci && npm run validate:prod)
  flutter build ipa --release \
    --dart-define=BUILD_MODE=private_test \
    --dart-define=BACKEND_BASE_URL=https://api.yourdomain.com \
    --export-options-plist=ExportOptions.plist
  ```
