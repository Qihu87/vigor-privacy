# Vigor Privacy Policy

Last updated: December 22, 2026  
Effective date: December 22, 2026

Vigor (Chinese name 元力健康; “the app,” “we,” or “us”) is a food, workout, and body-data logging app. This policy explains how data is stored, used, synchronized, and otherwise processed when you use the app, and the choices available to you.

The app is intended for users aged 14 and older. People under 14 cannot use the app. We do not provide a parental or guardian consent process.

The app does not have an independent account registration or sign-in system. Food, workout, and body records are stored on your device by default. Only after you turn on the relevant features will some data synchronize to your personal iCloud private database or be written to Apple Health.

When you use photo, photo-library, or text recognition for a meal, the selected photo or meal description is sent along this path: the app → our server → OpenRouter → the current model `deepseek/deepseek-v4.1-flash-1017`. We only forward the request. After the task is completed, we delete the uploaded photos and text. The app also uses RevenueCat to synchronize purchase status and determine membership access. Keeping core records on your device by default does not mean that no information leaves your device. These activities are explained separately below.

Health data, food records, body measurements, and photos may be sensitive personal information. We process this information only as needed to provide the app’s features.

## 1. Data you create in the app

Depending on the features you use, the app stores the following information on your device to provide logging, statistics, goals, and trends:

- **Food records**: meal name, time, meal type, ingredient names and amounts, calorie and nutrition estimates, and notes. When you save a meal after photo or photo-library recognition, the meal photo is stored on the device with the record.
- **Saved meal templates**: template name, meal type, ingredients, and preview image.
- **Workout records**: workout type, name, start and end times, duration, and estimated or edited calories burned.
- **Body and water records**: weight, height, body-fat percentage, other body data you choose to log, and water records.
- **Goals and plans**: date of birth, biological sex, height, weight, activity habits, daily calorie and nutrition goals, goal weight, and related settings.
- **Data imported from Apple Health**: after you grant permission, the app stores imported steps, distance, exercise minutes, active energy, sleep, water, heart rate, resting heart rate, heart-rate variability, VO2 max, blood oxygen, respiratory rate, weight, height, body-fat percentage, and workout records on the device for display and calculation. To complete synchronization and de-duplication, the app also stores the corresponding health sample identifiers, sources, start and end times, time zones, and related information on the device.

Meal names, notes, photos, and body data may contain personal information you choose to enter or capture, such as text, food photos, and health-related information. This content is used only for the logging, display, statistics, recognition, optional synchronization, and optional Apple Health writing features you choose to use. It is not used for advertising, and it is not sent to RevenueCat as food or health content.

## 2. Local profile and preferences

The app stores your nickname, avatar choice, custom avatar image, appearance, first day of the week, reminder times, join date, membership status, and related local information on your device. If you have not set a nickname, the app shows its default in-app name.

Custom avatars are stored in the app’s own storage. The app uses the system photo picker to read the image you choose and does not require access to your entire photo library.

Whether the dashboard shows a body summary is a display preference. That setting uses separate storage and automatically synchronizes to the same iCloud container used by the app. It is not the same as the “food journal sync” or “display preference sync” switches described below.

## 3. Onboarding and health profile

On first use, the app asks you to confirm your date of birth. People under 14 cannot continue using the app. We do not provide a parental or guardian consent process.

After you are allowed to use the app, it may ask you to enter, or read from Apple Health, your date of birth, biological sex, height, and weight to estimate daily expenditure and create personal goals. You can decline permission and enter the information manually. Features that do not depend on this information remain available.

Users under 18 can log food and workouts, but the current version does not provide calorie-goal estimates for them.

## 4. Apple Health

Apple Health features require separate permission. You can allow reading only, writing only, or neither.

### Reading

After you grant permission, the app can read the health data you allow, to show trends, estimate expenditure, and create goals on the device. When automatic sync is on, the app incrementally reads new health samples when it comes to the foreground or when you refresh related screens.

During onboarding, the app may read only date of birth, biological sex, height, and weight to prefill your profile. This does not automatically import your full history.

### Writing

After you turn on each option, the app can write the records you choose to Apple Health, including:

- Food nutrition: calories, protein, carbohydrates, and fat;
- Workouts and active energy;
- Weight, height, and body-fat percentage.

Writing is managed by Apple Health. The app updates or deletes only samples it wrote itself, and does not delete health data written by other apps or devices.

Nutrition, workout, and body metrics are not written to the app’s iCloud food journal. If you change devices and turn on food journal sync, nutrition data can be restored from Apple Health only after you grant permission again.

Apple’s handling of health data is also subject to its applicable terms and privacy policy:

[Apple Privacy Policy](https://www.apple.com/legal/privacy/)

## 5. iCloud Sync

The app uses Apple’s iCloud / CloudKit services. The container is `iCloud.com.moveloop-labs.healthapp`. The developer cannot view the contents of other users’ private databases through the CloudKit dashboard.

Food journal sync does not include calories, nutrition values, weight, body fat, or other health metrics. Please do not put that information in journal text or photos.

### Food journal

Food journal sync is off by default. After you turn it on, the app synchronizes the following to the private iCloud of the current Apple Account:

- Meal name, time, meal type, ingredient names, and notes;
- Meal photos already stored on the device with the record;
- Saved templates.

Ingredient amounts, calories, and nutrition values do not synchronize with the food journal. Edits and deletions synchronize to other devices signed in to the same Apple Account. After you turn sync off, existing copies on the device and in iCloud are kept and are not automatically deleted.

### Display preferences

Display preference sync is off by default. After you turn it on, the app synchronizes appearance and first day of the week across devices signed in to the same Apple Account. If iCloud already has these settings, turning sync on for the first time may replace the settings on the device with the cloud settings. After you turn it off, both sides keep their current settings.

### Dashboard layout

The “show body summary” setting uses separate storage and automatically synchronizes to the same iCloud container. It is not controlled by the two switches above.

Whether synchronization succeeds, and when it finishes, depends on your network, device state, iCloud storage, and Apple’s services.

## 6. Camera, photos, microphone, speech, notifications, and health permissions

You can manage these permissions in iOS Settings at any time. If you decline or turn off a permission, the related feature may be unavailable. Other features that do not depend on that permission remain available.

### Camera

When you photograph a meal, the app requests camera permission to recognize food and estimate portions. If you decline, you can still log meals from the photo library, text, or voice.

### Photos

When you choose a photo from the library, the app reads only the image you select, using the system photo picker, and does not require access to your entire photo library. The same applies when you set a custom avatar.

The app does not request permission to write meal photos or avatars back to the system photo library.

### Microphone and speech recognition

When you speak what you ate, the app requests microphone and speech recognition permission and converts speech into editable text. Speech-to-text is provided by the system and may require a network connection. If the recognized text is then used for meal estimation, it is sent for cloud analysis as described in Section 7.

### Notifications

When you turn on breakfast, lunch, dinner, water, or workout reminders, the app requests notification permission and schedules daily reminders on the device. Reminders are delivered by the device. We do not operate our own remote push server to send this reminder content. iCloud synchronization may use Apple’s background notification mechanisms for a different purpose.

### Apple Health

Read and write permissions are managed by the system. You can review and change them in the app or in the Health app.

## 7. Food recognition and third-party AI services

When you log a meal with a photo, the photo library, text, or voice and request recognition, the app sends the information needed to complete recognition. The recognition path is: the app → our server → OpenRouter → the current model `deepseek/deepseek-v4.1-flash-1017`. Our server is currently at `https://moveloop-health-api.kepler.workers.dev` and is hosted on Cloudflare. We only forward the request. After the task is completed, we delete the uploaded photos and text.

Before the app first sends a photo or text to the recognition service, it explains this and asks for your consent. The content is sent only after you agree. If you do not agree, you can still log meals manually.

The information sent may include:

- A compressed meal photo;
- The meal description you typed or that was transcribed from speech;
- Capture parameters used to estimate portions, such as focal length, aperture, focus distance, and image size;
- An identifier for the recognition task;
- Your answers to follow-up questions;
- An anonymous identifier generated on the device, used to distinguish requests and limit abnormal calls. This identifier is not your name, Apple Account, or nickname.

This information is used only to recognize food, estimate portions and nutrition, and return results for you to review. We do not use meal photos or descriptions for advertising.

Photos are re-encoded and resized before they are sent. Re-encoding does not guarantee that all original image information is removed. Capture parameters are sent as separate analysis data.

To complete recognition, our server forwards the photos, text, and necessary analysis parameters to OpenRouter. OpenRouter then forwards the request to the model provider that actually performs inference. The current model identifier is `deepseek/deepseek-v4.1-flash-1017`. If the model or provider changes, we will update this policy.

OpenRouter states that it does not itself use inputs and outputs to train models, but it forwards requests to model providers. Model providers may store or process this content under their own rules. According to the DeepSeek Open Platform privacy policy, unless otherwise agreed in writing, DeepSeek may use inputs and outputs submitted through its APIs, after de-identification, for model training and service improvement. The statement that we only forward requests and delete uploaded photos and text after the task is completed covers only our own server. How OpenRouter and the actual model provider store requests after receiving them is governed by their own privacy policies.

Recognition results are estimates. You can edit them before saving. When you save a meal after photo or photo-library recognition, the meal photo is stored on the device with the record. After you turn on food journal sync, those photos also synchronize to your personal iCloud private database.

Cloud analysis requires a network connection. If recognition fails, you can log the meal manually. If you do not use recognition, meal photos and descriptions are not sent to the AI services above for that reason.

[OpenRouter Privacy Policy](https://openrouter.ai/privacy)  
[DeepSeek Open Platform Privacy Policy](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-privacy-policy.html)  
[Cloudflare Privacy Policy](https://www.cloudflare.com/privacypolicy/)

## 8. In-app purchases and RevenueCat

The app offers monthly and annual auto-renewing memberships and a lifetime membership through Apple’s App Store. Transactions, payments, and purchase restoration are handled by Apple’s StoreKit / App Store systems.

We do not directly obtain or store your card numbers, Apple Account password, or complete payment credentials.

The app uses RevenueCat to synchronize purchase status and determine whether membership features are available. RevenueCat is also used for purchase statistics, such as purchases, renewals, cancellations, expirations, and refunds.

For these purposes, RevenueCat receives purchase-related information, which may include an app user identifier, product identifiers, transaction information, purchase and expiration times, subscription status, restoration and refund information, and necessary app and device technical information. RevenueCat may also infer country or region from the IP address in network requests. The app user identifier used by the SDK is generated by RevenueCat. It is not the nickname you enter in the app, and it is not your Apple Account password.

We have configured App Store Server Notifications in App Store Connect. Apple can send transaction status updates, such as renewals, cancellation of auto-renewal, expirations, and refunds, to RevenueCat even when the app is not open, so that related purchase records can be updated.

We do not send RevenueCat your food records, workout records, body data, meal photos, custom avatar, or nickname.

The current version does not include a third-party product analytics SDK and does not include a third-party advertising SDK.

[RevenueCat Privacy and Data Processing Information](https://www.revenuecat.com/privacy)

## 9. Feedback, websites, and external services

The current version does not have a separate in-app email feedback entry. If you contact us by email or another method, we receive the email address and content you choose to send, so that we can reply and handle privacy requests. Please send only what is needed to address your request.

The app’s Terms of Use are Apple’s Standard End User License Agreement. That agreement and this privacy policy are separate documents.

If you open an external link, the corresponding website or service may receive information necessary for network communication and process it under its own rules.

The privacy policy website is hosted on GitHub Pages. When you visit it, GitHub logs visitors’ IP addresses for security purposes. Website visits and the storage of food, workout, and body records in the app are separate processing contexts.

[GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

## 10. Data sharing and processing locations

We do not sell your food, workout, or body records, or your photos. We use the following services to provide the functions described in this policy:

| Service | Purpose | Main data involved |
| --- | --- | --- |
| Apple iCloud / CloudKit | Food journal sync, display preference sync, and dashboard layout sync that you enable | Journal text, saved meal photos, templates, appearance, first day of the week, dashboard display settings |
| Apple Health | Reading, writing, and nutrition restore that you authorize | Health and nutrition data you allow, plus sample identifiers, sources, and times needed for synchronization |
| Apple App Store / StoreKit | Payments, purchase restoration, and transaction processing | Products, transactions, and membership states |
| RevenueCat | Purchase status synchronization, membership access, and purchase statistics | Purchase records, app user identifiers, country or region that may be inferred from IP, and necessary technical information |
| Apple speech recognition | Converting spoken content into text | Speech you choose to submit |
| Our meal analysis service (Cloudflare) | Forwarding recognition requests and returning estimates | Meal photos, text descriptions, capture parameters, anonymous identifiers |
| OpenRouter | Forwarding recognition requests and returning model results | Meal photos, text descriptions, and analysis parameters needed for recognition |
| Model provider, currently DeepSeek | Recognizing and estimating meals from photos or text | Recognition inputs forwarded by OpenRouter and model outputs |
| System notifications | Daily reminders you turn on | Reminder type and time; content is generated on the device |
| GitHub Pages | Hosting the privacy policy website | Technical information needed for website visits and security logs |

Data may be processed outside your region. Processing locations for Apple services depend on their service arrangements. RevenueCat and OpenRouter processing may involve infrastructure in the United States or other regions outside your own. The DeepSeek Open Platform privacy policy states that personal information collected and generated in its operations in mainland China is stored in mainland China. Processing locations for Cloudflare and GitHub depend on their service arrangements. Meal recognition may therefore involve cross-border transfers.

## 11. Retention and deletion

### On-device records

Food, workout, and body records, and on-device settings, are generally kept until you delete them or the system removes the relevant app data.

You can delete an individual meal, workout, body record, or template. After deletion, the corresponding content on the device is removed. When you delete a meal record, the photo stored with that record is also deleted.

### iCloud data

If food journal sync is on when you delete data, the deletion synchronizes to iCloud and other devices, and completion times may differ. Turning off sync or deleting the app does not automatically clear copies already stored in iCloud. You can manage this data through Apple’s iCloud storage tools.

### Apple Health data

After you turn off a writing switch, the app stops writing that data. Data already written to Apple Health must be managed in the Health app. When the app deletes a record it previously exported, it only attempts to delete the corresponding sample that the app itself wrote.

### App removal, system backups, and other copies

After you delete the app, iOS handles data in the local app container under its system rules. Removing the app is not the same as clearing iCloud data, Apple Health data, system backups, or copies you saved elsewhere.

### Recognition service

Our server deletes the meal photos and text you uploaded after the recognition task is completed, and does not use that content to train models. Recognition counts and request fingerprints used to prevent abnormal calls may be kept for a short time, about 24 hours. This arrangement covers only our own server. How OpenRouter and the actual model provider store requests after receiving them is governed by their own privacy policies.

Deleting a meal on the device or removing the app does not automatically delete data already processed by the recognition service, OpenRouter, or the model provider. To ask about or request deletion of recognition request records that we can associate with you, contact us using the details below.

### Purchase data

Deleting on-device records or removing the app does not automatically delete purchase records in RevenueCat. Purchase data is retained for the period needed for membership processing, purchase statistics, support, security, and the other purposes described in this policy.

## 12. Your choices and rights

Using the app and iOS features, you can:

- View, edit, or delete food, workout, and body records;
- Change your nickname, avatar, and display preferences;
- Choose whether to use photo, photo-library, or text recognition, and decide whether to consent before the first recognition upload;
- Turn food journal sync and display preference sync on or off;
- Turn Apple Health reading, writing, and automatic sync on or off;
- Adjust camera, photo, microphone, speech recognition, notification, and health permissions;
- Manage auto-renewing memberships through Apple’s subscription management features;
- Contact us about this policy or related data under our control.

Depending on applicable law, you may also have rights to access, correction, deletion, copies, restriction of or objection to certain processing, and withdrawal of consent where applicable. You can make these requests using the contact details below. We will not ask you to send your Apple Account password, card information, or unnecessary health records or photos to verify a request.

We cannot remotely access or delete content stored only on your device, in your personal iCloud private database, or in Apple Health on your behalf.

## 13. Data security

We aim to minimize unnecessary data collection and transmission, and we handle on-device records, optional cloud sync, Apple Health, cloud recognition, and purchase status separately. Our server only forwards recognition requests and deletes the photos and text you uploaded after the task is completed.

Devices and network transmission cannot guarantee absolute security. Protect your device and Apple Account, and manage photo, notification preview, and health permissions as needed.

## 14. Minors

The app is intended for users aged 14 and older. People under 14 cannot use the app. We do not provide a parental or guardian consent process.

If you believe we have improperly processed a minor’s personal information, contact us using the details below so we can investigate and act as required by law.

## 15. Changes to this policy

We may update this policy and its update date when features, data practices, or service use change. Where changes require additional notice or consent under applicable law, we will act accordingly.

## 16. Contact us

Operator / developer: 王启虎  
App filing number: [陕ICP备2026022580号-4A](https://beian.miit.gov.cn/)  
Email: [qihu.studio@gmail.com](mailto:qihu.studio@gmail.com)

For privacy questions or data requests, please explain the feature involved and the type of request. We will respond within the period required by applicable law and verify requests only as necessary.
