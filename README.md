# MyApp — Habit Tracker

A simple daily habit tracker built with Expo and React Native.

## Features

- **Today tab** — check off habits for the day with a progress bar and streak counter
- **Habits tab** — add and delete habits, each with a custom emoji
- Data persists across sessions on-device via AsyncStorage
- Pre-loaded with 5 demo habits to get started

## Running locally

Requires Node 20 (via nvm) and the [Expo Go](https://expo.dev/go) app on your phone.

```bash
export NVM_DIR="$HOME/.nvm" && source "$NVM_DIR/nvm.sh" && nvm use 20
cd MyApp
npx expo start
```

Scan the QR code with your iPhone camera to open in Expo Go.

> **Note:** The project targets Expo SDK 54 to match the App Store version of Expo Go.

## Tech stack

- [Expo](https://expo.dev) SDK 54
- [Expo Router](https://expo.github.io/router) — file-based navigation
- [React Native](https://reactnative.dev) 0.81
- [AsyncStorage](https://react-native-async-storage.github.io/async-storage/) — on-device persistence
