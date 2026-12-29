# Cooky

A mobile app that tracks the food you have at home and tells you what you can cook with it. I built it in 2020 with React Native and Firebase. It is archived and no longer maintained.

## What it does

- Keeps a list of your food, sorted by expiry date
- Adds food by hand or by scanning its barcode with the camera
- Stores your recipes with their ingredients and steps
- Suggests the recipes you have every ingredient for
- Works in English and Romanian

## How it works

The app reads and writes Firestore directly and listens for live updates. When food is added or removed, or a recipe is added, a Cloud Function compares the user's food with the recipes and saves the ones that match.

| Folder | Contents |
|---|---|
| `src/screens`, `src/components` | Screens and shared interface parts |
| `src/navigation` | Tabs and screen stacks |
| `src/api` | Sign-in and Firestore access |
| `src/locales` | English and Romanian text |
| `functions` | Cloud Functions that match recipes to food |

**Built with:** React Native 0.61, React Navigation 5, Firebase Authentication, Firestore, Cloud Functions, react-native-camera.
