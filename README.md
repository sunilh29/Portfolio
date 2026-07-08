# Jai Sai Ki - Mobile App Ecosystem (Portfolio Showcase)

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React Native" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/AWS_Cognito-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS Cognito" />
  <img src="https://img.shields.io/badge/AWS_S3-569A31?style=for-the-badge&logo=amazon-s3&logoColor=white" alt="AWS S3" />
  <img src="https://img.shields.io/badge/Amazon_DynamoDB-4053D6?style=for-the-badge&logo=amazon-dynamodb&logoColor=white" alt="DynamoDB" />
  <img src="https://img.shields.io/badge/AWS_Lambda-FF9900?style=for-the-badge&logo=aws-lambda&logoColor=white" alt="AWS Lambda" />
</p>

> [!NOTE]  
> **Repository Access & Security Notice**  
> Due to the sensitive nature of the community data, user consent, and proprietary AWS backend configurations, the source code for this ecosystem is kept in **private repositories**. This README serves as a high-level portfolio showcase. **If you are a recruiter or technical reviewer and would like to review the source code, please connect with me directly or send a request, and I would be happy to grant you temporary collaborator access or schedule a code walkthrough.**

## 🚀 The Project
The **Jai Sai Ki Mobile Ecosystem** is an end-to-end, serverless mobile platform built to serve a spiritual community. As the **Sole Architect and Full-Stack Developer**, I designed and engineered two interconnected React Native applications:
1. **A User-Facing Client App:** A high-performance media consumption app for streaming audio, viewing photo galleries, and interacting with ephemeral stories.
2. **A Secure Admin Portal:** A powerful CMS (Content Management System) that allows administrators to dynamically manage the user app's content, user roles, and push notifications without needing to trigger App Store updates.

## 🧠 Architectural Philosophy
My primary goal was to achieve **infinite scalability with near-zero maintenance costs**. To accomplish this, I completely bypassed traditional backend frameworks (like Node.js/Express) and engineered a **Zero-Backend Architecture**. 

Both mobile applications communicate directly and securely with AWS Managed Services (S3, DynamoDB, Cognito) using strictly scoped IAM roles and JWT-based authentication.

---

## 💻 Technical Achievements & Engineering Challenges

### 1. Granular Role-Based Access Control (RBAC) System
I implemented a highly granular permissions system utilizing **AWS Cognito User Pools**.
* **The Challenge:** The community needed different tiers of administrators (e.g., users who can upload Bhajans but cannot delete them, vs. SuperAdmins who can do both).
* **The Solution:** I engineered a dynamic UI that communicates directly with Cognito APIs to manage fine-grained roles (`UploadBhajanAdmins`, `ManageGalleryAdmins`, etc.). I built an auto-migrating algorithm that intelligently diffs a user's current AWS roles against their new UI-selected roles, executing precise `AdminAddUserToGroup` and `AdminRemoveUserFromGroup` commands on the fly without ever requiring the user profile to be recreated.

### 2. NoSQL Array Sorting & Relationship Cascading
Managing ordered lists and relational data in a NoSQL database (DynamoDB) presents unique challenges compared to SQL.
* **Smart Reordering:** To allow admins to reorder albums in the UI, I developed a custom positional swapping algorithm that performs atomic dual `UpdateCommand` calls using a `serialNumber` attribute.
* **Data Cascading:** When an admin changes a parent Album's cover image, I wrote optimized asynchronous batch routines that instantly scan and cascade the `albumImage` update down to every single child item belonging to that album, ensuring UI consistency across the entire user base.

### 3. Solving the React Native + AWS SDK Environment Gap
* **The Challenge:** The modern AWS SDK (`@aws-sdk/client-*`) relies heavily on Node.js core modules (`fs`, `net`, `tls`, `dns`) which do not exist inside React Native's JavaScriptCore engine.
* **The Solution:** I modified the Metro Bundler configuration (`metro.config.js`), utilized `node-libs-react-native`, and injected a custom `mock.js` resolver to seamlessly polyfill and fake out Node.js built-ins. This allowed the app to securely utilize enterprise-grade AWS SDKs natively on iOS and Android.

### 4. Dynamic Remote Configuration
* **The Challenge:** Hardcoding links (like YouTube channel URLs) requires submitting a new app build to Apple/Google every time the link changes.
* **The Solution:** I built a remote configuration pipeline where the Admin App writes a lightweight `config.json` directly to an S3 bucket. The User App hydrates its global state from this S3 JSON on launch, enabling instantaneous, over-the-air UI and behavioral updates.

### 5. Automated Ephemeral "Stories" Lifecycle
* I implemented an Instagram-style "Stories" feature. To prevent the S3 bucket from filling up with expired media, I architected an **AWS EventBridge Cron Job** that triggers a serverless **AWS Lambda** function every midnight to parse the stories JSON, automatically delete expired S3 image blobs, and sync the database.

### 6. Robust Internationalization & Base64 UTF-8 Decoding
* **The Challenge:** Storing complex Hindi (Devanagari) characters and metadata natively in AWS DynamoDB and transferring them over HTTP often led to character corruption or unpredictable AWS SDK encoding behavior (like aggressive MIME-word transformations).
* **The Solution:** To ensure absolute Unicode safety, I standardized a payload pipeline where all internationalized strings are securely Base64-encoded prior to transmission. On the client side (React Native), because the JavaScriptCore engine lacks native `TextDecoder` support, I implemented a highly-performant `decodeURIComponent(escape(atob(payload)))` algorithm within the data-fetching layer. This securely forces accurate UTF-8 byte translation and guarantees that crisp, readable Hindi characters are rendered flawlessly across both iOS and Android.

### 7. Real-Time YouTube Live Stream Verification
* **The Challenge:** YouTube's PubSubHubbub webhooks often send premature notifications for scheduled broadcasts, and the User App's scraper would falsely identify "Upcoming" videos as "Live".
* **The Solution:** I refactored the backend Lambda to rigorously verify the `liveStreamingDetails.actualStartTime` property using the YouTube Data API. For the User App, I wrote a strict HTML scraping algorithm that safely disregards `"isUpcoming":true` or offline states, ensuring the Live Banner only triggers when a stream is actively transmitting data.

### 8. Streamlined UX & Native Media Pickers
* Upgraded the Admin portal's media selection experience by swapping generic file explorers with native iOS Photos integrations (`react-native-image-picker`). Implemented intelligent predictive input that auto-populates existing albums, dynamically hiding redundant image upload prompts unless a completely new album is created.

### 9. Extended RBAC & CDN Integration
* Scaled media delivery by migrating raw S3 links to an **AWS CloudFront** distribution network, drastically reducing latency and egress costs. Additionally, expanded the Cognito Role structure to include dedicated `AnalyticsAdmin` delegations.

### 10. Native iOS App Icon Badging (Notification Service Extension)
* **The Challenge:** React Native cannot natively increment the iOS app icon badge count when the app is fully terminated, as the JavaScript engine is not running during background push notification delivery.
* **The Solution:** I dropped down into native iOS development and engineered a custom **Notification Service Extension** in Swift. This intercepts the incoming FCM payload at the OS level, reads the current badge count from `NSUserDefaults` via a shared App Group, increments it, and updates the app icon before delivering the notification. I then built a custom Objective-C/Swift bridge (`BadgeModule`) allowing the React Native frontend to reset the OS-level badge counter back to zero upon app launch.

### 11. Advanced Webhook Filtering for Ephemeral Subscriptions
* **The Challenge:** Our YouTube WebSub (PubSubHubbub) webhook receiver was sending "ghost" push notifications to users for YouTube channels the admins had recently unsubscribed from, due to Google's WebSub leases persisting for up to 10 days.
* **The Solution:** I re-architected the AWS Lambda webhook receiver to dynamically fetch the active `youtube.json` configuration directly from Amazon S3 on every invocation. It performs a real-time diff against the incoming webhook's `channelId`, instantly dropping payloads for legacy subscriptions and only processing active ones.

### 12. Uninterrupted Foreground Media Playback
* Engineered a native Android Foreground Service (`FOREGROUND_SERVICE_MEDIA_PLAYBACK`) integration for the audio engine. This guarantees uninterrupted audio streaming for divine Bhajans and Satsangs even when the app is backgrounded or the device screen is locked, seamlessly hooking into the OS-level lock screen media controls.

### 13. Automated WebSub Hub Synchronization via S3 Triggers
* **The Challenge:** When an administrator adds or removes a monitored YouTube channel in the Admin Portal, we need to immediately dispatch subscription or unsubscription lease requests to the Google WebSub Hub to begin (or stop) receiving Live broadcast webhooks.
* **The Solution:** I engineered a serverless **AWS Lambda S3 Trigger**. The moment an admin updates the configuration via the CMS, this Lambda function is invoked asynchronously. It parses the new S3 JSON payload and automatically executes the appropriate PubSubHubbub subscription/unsubscription POST requests. This architecture completely decouples the Admin frontend from Google's complex backend networking requirements, making the experience instantaneous for the admin.

---

## 🛠 The Tech Stack Deep Dive

* **Frontend Framework:** React Native (TypeScript) for cross-platform iOS & Android deployment.
* **Navigation & State:** React Navigation, Context API.
* **Media Processing:** React Native Track Player for background audio streaming; optimized masonry layouts for the image gallery.
* **Authentication:** AWS Cognito (Identity Pools for AWS resource access, User Pools for RBAC).
* **Database:** Amazon DynamoDB (NoSQL).
* **Storage & Delivery:** Amazon S3 (Multipart uploads) & AWS CloudFront (CDN routing).
* **Event-Driven Architecture:** AWS Lambda integrated with Firebase Cloud Messaging (FCM) to trigger instant Push Notifications to the user base whenever an Admin uploads new content to S3.

---

## 💡 What I Learned
Building this ecosystem end-to-end forced me to deeply understand the nuances of **Identity and Access Management (IAM)**, the limitations and powers of **Serverless NoSQL**, and the complexities of **React Native Build Systems**. It honed my ability to make architectural tradeoffs that prioritize speed, cost-efficiency, and developer experience.

---

### 📥 Running Locally (For Reviewers)

1. Clone the repository and install dependencies:
   ```bash
   yarn install
   ```
2. For the Admin Portal, an `.env` file with corresponding AWS Cognito/S3 access keys is required.
3. Start the Metro Bundler and launch the app:
   ```bash
   npx react-native start
   npx react-native run-ios # or run-android
   ```
