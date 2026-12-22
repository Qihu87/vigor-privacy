# Vigor (元力健康) Privacy Policy

**Last Updated**: December 22, 2026  
**Developer**: Qihu Wang

**Vigor** is a focused personal tool for logging meals, workouts, and everyday health data. We respect your privacy and follow the principle of data minimization:

- **No account required** — we never ask for your phone number or email address.
- **No ads and no cross-app tracking**.
- **Your health data stays yours** — on your device, in Apple Health, and in your own private iCloud. We do not hold or analyze your health data.
- **All summaries, budgets, and calculations happen locally on your device**.

Below is a clear summary of how the App handles your data.

## 1. Storage of Health & Log Data

- **Your Device & Apple Health (HealthKit)**: With your permission, the App reads or writes only the Apple Health categories you choose (such as weight, workouts, sleep, water, and nutrition) to display trends locally on your device. We **never** upload your Apple Health data to our servers, **never** store it in the App's iCloud food journal, and **never** use, sell, or share it for advertising or marketing.
- **Your Private iCloud**: If you turn on iCloud Sync, your food journal (with encrypted entry content) and display preferences sync to your own personal Private iCloud Database. Only you have access to it; we cannot view it.

## 2. Cloud AI Recognition & Data Processing

Only when you actively use cloud AI features (such as logging a meal by photo, voice, or text) does the App send that specific meal photo or description over HTTPS to our server, which calls a third-party large language model service to estimate food items and nutrition and returns the result to your device.

- **Photos**: Images are compressed locally before upload and may include basic dimensions and optical camera metadata (such as focal length or aperture, without GPS/location data) to help estimate portions.
- **Cleared Within 24 Hours**: To handle temporary network drops (in case the App fails to receive a response) and support retries or quick follow-up clarifications, our server caches the request and result temporarily and **automatically clears all such data within 24 hours** after the query completes. Your submissions are never used to train AI models and are never stored as a user profile.

## 3. Permissions the App May Request

All permissions are optional and can be revoked anytime in **iOS Settings → Privacy & Security**:

- **Apple Health**: Read or write only the health and activity items you explicitly approve, locally on your device.
- **Camera & Photo Library**: Used only when you take or pick a meal photo.
- **Microphone & Speech Recognition**: Used only when you tap voice input, using Apple's system speech recognition to turn speech into text.
- **Notifications**: Used only for local daily reminders if you enable them. No promotional pushes.

## 4. Subscriptions & Third-Party Services

- **In-App Purchases**: Payments are handled entirely by Apple App Store. We do not have access to your payment details. We use **RevenueCat** with an anonymous ID (not tied to your identity) solely to verify your Pro status, restore purchases, and manage daily AI usage limits.
- **Third-Party Services**:
  - **Apple** (HealthKit, iCloud, StoreKit, Speech Recognition): [Privacy Policy](https://www.apple.com/legal/privacy/)
  - **RevenueCat** (Subscription verification & restoration): [Privacy Policy](https://www.revenuecat.com/privacy)
  - **Tencent Cloud / Cloudflare & third-party AI model providers** (China mainland infrastructure hosted on Tencent Cloud; used for routing and inference of single AI meal requests, without any identity or Apple Health data): [Tencent Cloud](https://cloud.tencent.com/document/product/301/11470) · [Cloudflare](https://www.cloudflare.com/privacypolicy/) · [OpenRouter](https://openrouter.ai/privacy)

## 5. Your Control Over Your Data

You stay in full control:

- Edit or delete entries anytime inside the App, or uninstall the App to remove local data.
- Manage or remove synced data in **iOS Settings → Apple Account → iCloud**.
- Manage or cancel subscriptions in **iOS Settings → Apple Account → Subscriptions**.

## 6. Children's Privacy

If you are a minor, please use the App with a parent or guardian's knowledge and consent. We do not knowingly collect personal information from children. If a parent or guardian believes a child has submitted any information without consent, please contact us and we will promptly help remove it.

## 7. Updates & Contact

If future changes to the App require updates to this policy, we will post the updated version and date on this page. If you have any questions or need help, please reach out:

- **Developer**: Qihu Wang
- **Email**: [qihu.studio@gmail.com](mailto:qihu.studio@gmail.com)
- **ICP Filing (China)**: [陕ICP备2026022580号-4A](https://beian.miit.gov.cn/)
