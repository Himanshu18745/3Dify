# 3D Magic: Image-to-3D App

This is a cross-platform React Native (Expo) mobile application that allows users to upload a 2D image and generates an interactive 3D model using Meshy AI. 

## 📁 Project Structure

```text
app project/
├── App.js                     # Main application entry point
├── app.json                   # Expo configuration
├── package.json               # Project dependencies
├── babel.config.js            # Babel configuration
└── src/
    ├── api/
    │   └── meshy.js           # Meshy AI API integration
    ├── components/
    │   └── ThreeDViewer.js    # 3D Viewer using React Three Fiber
    ├── firebase/
    │   ├── config.js          # Firebase initialization
    │   └── storage.js         # Firebase storage helpers
    └── screens/
        └── HomeScreen.js      # Main screen UI and logic
```

## 🚀 Step-by-Step Setup Guide

Since this is a brand new application, please follow these steps to set it up locally:

### 1. Install Dependencies
Make sure you have Node.js installed, then open your terminal in the `app project` folder and run:
```bash
npm install
```

### 2. Configure Firebase (For Image Upload)
Meshy AI requires a publicly accessible URL for the image. We use Firebase Storage to handle this.
1. Go to the [Firebase Console](https://console.firebase.google.com/).
2. Create a new project (e.g., "ImageTo3D").
3. Go to **Storage** and click "Get Started".
4. Set the Security Rules to allow uploads. For development, you can use:
   ```rules
   rules_version = '2';
   service firebase.storage {
     match /b/{bucket}/o {
       match /{allPaths=**} {
         allow read, write: if true; // ⚠️ Warning: Change this for production!
       }
     }
   }
   ```
5. Go to **Project Overview > Project Settings** and click the Web icon (`</>`) to create a web app.
6. Copy the `firebaseConfig` object provided.
7. Open `src/firebase/config.js` in your project and replace the placeholder `firebaseConfig` with yours.

### 3. Configure Meshy AI (For 3D Generation)
1. Go to [Meshy AI](https://app.meshy.ai/).
2. Create an account and go to the API settings to generate a new API Key.
3. Open `src/api/meshy.js` in your project.
4. Replace `'YOUR_MESHY_API_KEY'` with your actual API key.

### 4. Run the Application
Start the Expo development server:
```bash
npx expo start
```
- Press `i` to run on iOS simulator (requires Mac)
- Press `a` to run on Android emulator (requires Android Studio)
- Scan the QR code with the **Expo Go** app on your physical device.

## 🛠 Features Included (MVP)
- **Image Upload:** Upload from the gallery using `expo-image-picker`.
- **Firebase Storage:** Securely stores images and gets a public URL.
- **Meshy AI Integration:** Polls the Meshy API to generate high-quality 3D models from images.
- **3D Viewer:** Interactive 3D scene using `@react-three/fiber` allowing zoom, rotate, and pan.
- **Save & Share:** Share the generated `.glb` file natively using `expo-sharing`.

## 🎨 Design & UX
- Minimal, premium look with a sleek dark theme (`#121212`).
- Engaging gradient styling elements.
- Fluid state handling (Loading states with specific messaging so users know what's happening).
