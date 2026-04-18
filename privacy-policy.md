# LlamaPal Privacy Policy

**Effective date:** 2026-04-18

LlamaPal is an Android app for running open-source language models locally on your device. This policy explains what data is involved and what never leaves your phone.

## What stays on your device

- **Your chats.** Every message you send and every response the model generates is stored in a local database on your phone. We never receive or see your conversations.
- **Model inference.** All AI responses are generated on-device using llama.cpp. No prompt, completion, or chat content is ever sent to a server — yours, ours, or anyone else's.
- **Characters and roleplay.** Any custom characters you create, presets you pick, and roleplay sessions live only in your device's local storage.
- **Your models.** Downloaded model files are saved to your device and never uploaded anywhere.

## What we do collect

LlamaPal uses Firebase and Google AdMob for operational and monetization purposes. These services collect limited data:

- **Firebase Crashlytics** — crash reports with stack traces, device model, OS version, and app version. Used to fix bugs. Crashlytics automatically excludes personal content like your chat messages.
- **Firebase Analytics** — anonymous app usage events (screens viewed, features tapped, session length). Used to understand which features are used. No chat content is logged.
- **Firebase Remote Config** — one-way: we fetch configuration (e.g. feature flags, model catalog URL). No user data is sent.
- **Google AdMob** — if you are a free user, the Google Mobile Ads SDK may collect your advertising ID and basic device info (model, language, coarse location derived from IP) to serve relevant ads. You can reset or opt out of personalized ads in your Android settings under "Google → Ads".
- **Google Play Billing** — if you subscribe to LlamaPal Pro, the subscription is processed entirely by Google Play. We never see your payment card or billing details. We only receive a purchase token that tells us whether your subscription is active.

## What we do NOT collect

- No account or signup — LlamaPal has no login system.
- No chat content, no prompts, no model outputs.
- No contacts, no microphone uploads, no camera uploads, no precise location.
- No sale of personal data to third parties, ever.

## Permissions

- **Internet** — for downloading models, fetching the model catalog, Firebase, and ads.
- **Foreground Service** — to keep the model loaded while you chat, even if the screen is off.
- **Record Audio** — only if you use speech-to-text. Audio is transcribed on-device and never uploaded.
- **Post Notifications** — for download progress notifications.

## Data retention and deletion

Chat data and downloaded models stay on your device until you delete them (Settings → Clear All Chats, or Settings → Storage → delete model). Uninstalling LlamaPal removes all local data. Analytics and crash data in Firebase are retained per Google's default retention policy and are not associated with any personal identifier we control.

## Children

LlamaPal is not directed to users under 18, particularly given that uncensored roleplay models are available. Do not use the app if you are under 18.

## Contact

Questions or requests: **dev.llamapal@gmail.com**

We may update this policy; the effective date above will change when we do.
