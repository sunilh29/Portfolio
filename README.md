# Jai Sai Ki - Mobile Ecosystem

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React Native" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/AWS_Cognito-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS Cognito" />
  <img src="https://img.shields.io/badge/AWS_S3-569A31?style=for-the-badge&logo=amazon-s3&logoColor=white" alt="AWS S3" />
  <img src="https://img.shields.io/badge/Amazon_DynamoDB-4053D6?style=for-the-badge&logo=amazon-dynamodb&logoColor=white" alt="DynamoDB" />
  <img src="https://img.shields.io/badge/AWS_Lambda-FF9900?style=for-the-badge&logo=aws-lambda&logoColor=white" alt="AWS Lambda" />
</p>

## 📖 Overview
The **Jai Sai Ki Mobile Ecosystem** consists of two interconnected React Native applications: a user-facing **Spiritual Companion App** and a powerful **Admin Portal**. 

Designed with a completely serverless, zero-maintenance backend on AWS, this ecosystem allows administrators to dynamically update content, manage user roles, and trigger push notifications in real-time without ever needing to submit updates to the App Store or Google Play.

---

## 📱 The User App (Client)
The user-facing application serves as a centralized spiritual hub for streaming devotional audio, viewing photo galleries, watching ephemeral stories, and keeping track of important dates via a customized Tipno (calendar).

### Key Features
* **High-Quality Audio Streaming:** Users can browse through various Bhajan albums and stream devotional audio tracks seamlessly. Features integrated audio controls, album artwork, and dynamic data mapping from Amazon DynamoDB.
* **Immersive Image Gallery:** A fast, responsive masonry-style image gallery fetching high-resolution images dynamically from AWS S3.
* **Ephemeral Stories:** An engaging, Instagram-style "Stories" feature displaying short-lived visual updates. Driven by an intelligent backend that automatically expires and cleans up old stories via an AWS Lambda cron job.
* **Tipno (Devotional Calendar):** Keeps users informed about upcoming spiritual dates, festivals, and events.
* **Real-time Push Notifications:** Alerts users instantly when new Bhajans, Stories, or Gallery items are published via an integrated FCM Lambda function.
* **Remote Configuration:** The app reads a remote `config.json` file from S3 upon launch. This allows administrators to dynamically redirect buttons (such as linking out to the official YouTube channel) on the fly.

---

## 🛠 The Admin Portal
The Admin application is a highly secure, role-based tool built to manage the content, users, and configuration for the user-facing mobile application. 

### Key Features
* **Fine-Grained Role-Based Access Control (RBAC):** Powered by **AWS Cognito**, the app utilizes a strict, highly granular permissions system. Specific roles (e.g., `UploadBhajanAdmins`, `ManageGalleryAdmins`) instantly toggle UI elements and capabilities.
* **Auto-Migrating User Management:** Super Admins can create users, reset passwords, and edit user roles on the fly using a dynamic UI that communicates directly with AWS Cognito APIs to intelligently add/remove roles without recreating profiles.
* **Content Management (Bhajans & Gallery):** Admins can upload, edit, reorder, and delete media content with direct, secure multipart uploads to S3 buckets.
* **Smart Album Sorting:** Swap item positions to reorder lists, edit album covers, and instantly cascade image updates to all children items across DynamoDB.
* **Integrated Push Notifications:** Deeply integrated with AWS Lambda to automatically broadcast Push Notifications to end-users whenever an admin uploads new content.

---

## 🏗 Tech Stack & Architecture

### Frontend
* **Framework:** React Native, TypeScript
* **Navigation:** React Navigation
* **Audio Processing:** React Native Track Player / Expo Audio

### Serverless Backend (AWS)
* **Authentication:** AWS Cognito (Identity Pools & User Pools) securely handles the JWT generation and RBAC logic.
* **Storage:** AWS S3 (Stores images, audio, JSON configs, and ephemeral stories)
* **Database:** Amazon DynamoDB (NoSQL database mapped directly to React Native for high-performance querying)
* **Serverless Functions:** AWS Lambda (Handles Push Notifications and scheduled S3 garbage collection for expired stories)

### Technical Highlights
* **Zero-Backend Architecture:** The user app is architected as a pure client that communicates securely and exclusively with AWS services, resulting in incredibly low latency and zero server-maintenance costs.
* **Optimized Reordering Logic:** Developed a custom sorting algorithm to safely exchange the positions of items in DynamoDB by performing dual `UpdateCommand` calls using a `serialNumber` attribute.
* **Secure Metro Bundler configuration:** Utilized `node-libs-react-native` and injected custom mocks to securely run Node.js-specific AWS SDK core modules seamlessly inside the React Native JavaScriptCore engine.

---

## 🏃‍♂️ Running Locally

To run either the User App or the Admin Portal locally:

1. Navigate to the respective project directory.
2. Install dependencies:
   ```bash
   yarn install
   ```
3. Set up your `.env` file with your AWS credentials (required for Admin App):
   ```env
   AWS_REGION=your_region
   S3_BHAJANS_BUCKET_NAME=your_bucket
   S3_GALLERY_BUCKET_NAME=your_bucket
   LAMBDA_FCM_URL=your_lambda_url
   COGNITO_USER_POOL_ID=your_pool_id
   COGNITO_CLIENT_ID=your_client_id
   COGNITO_IDENTITY_POOL_ID=your_identity_id
   ```
4. Run the application:
   ```bash
   npx react-native run-ios
   # or
   npx react-native run-android
   ```

---
*Built with ❤️ for the Jai Sai Ki community.*
