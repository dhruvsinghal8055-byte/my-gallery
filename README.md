My Gallery (React Native + Expo)




A cross-platform gallery app built with Expo SDK 54. Works on iOS, Android, and Web.
This project fulfills the assignment requirements for image picking, captions, and sharing functionality.

🚀 Features

Login

Google login placeholder (can be configured with real OAuth)

Guest login (works out of the box)

Gallery

Pick images from the photo library

Capture photos using the camera (mobile only)

View images in a responsive grid with captions

Captions

Add or edit captions for each image

Voice input on Web (Chrome) using the built-in SpeechRecognition API

Persistent captions saved in local storage (AsyncStorage)

Sharing

On Mobile: Share images + captions via native share sheet (expo-sharing)

On Web: Uses navigator.share when available (HTTPS required)

Persistence

Images and captions are stored locally

Data remains available after reload or app restart

Sign out

Clears user session and returns to login screen

🛠️ Tech Stack

Expo SDK 54

React Native 0.81.4 / React 19.1

Key packages:

expo-image-picker

expo-sharing

expo-auth-session

@react-navigation/native

@react-navigation/native-stack

@react-native-async-storage/async-storage

react-native-gesture-handler

react-native-reanimated

react-native-screens

@react-native-masked-view/masked-view

📱 Getting Started
Prerequisites

Node.js v18+

npm v9+

Expo Go app (latest version) on your Android/iOS device

Installation

Clone the repo:

git clone <your-repo-url>
cd my-gallery


Install dependencies:

npm install --legacy-peer-deps


Start the Expo project:

npx expo start -c


Open on your device:

Scan the QR code with Expo Go (Android/iOS)

Or press w to run on Web

⚠️ Ensure Expo Go is updated to match SDK 54 to avoid runtime errors like PlatformConstants.

🔧 Notes

Navigation uses React Navigation v6 with native-stack.

Images and captions are persisted using AsyncStorage.

Sharing is native on mobile and limited on Web.

Voice captions are only supported on Chrome for Web.
