# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Dev server

Always activate Node 20 via nvm before running any commands — the system Node is 18 and will crash metro:

```bash
export NVM_DIR="$HOME/.nvm" && source "$NVM_DIR/nvm.sh" && nvm use 20
cd "example project/MyApp"
npx expo start        # starts metro + shows QR code
```

To open a new terminal window with the server (useful for phone testing):
```bash
osascript -e 'tell application "Terminal" to do script "export NVM_DIR=\"$HOME/.nvm\" && source \"$NVM_DIR/nvm.sh\" && nvm use 20 && cd \"/Users/mariakamynina/example project/MyApp\" && npx expo start"'
```

## SDK version constraint

**The project must stay on Expo SDK 54.** The App Store version of Expo Go (what the user tests on their phone) is pinned to SDK 54 because Apple has held up Expo's SDK 55 update in review since May 2026. Do not upgrade to a newer SDK without first verifying that Expo Go on the App Store supports it (check expo.dev/changelog).

When adding new Expo packages, install with `npm install` (not `npx expo install` — that requires Node 20 specifically and can break on version mismatches). Use the `sdk-54` dist-tag to find compatible versions: `npm view <package>@sdk-54 version`.

## Architecture

The app is a habit tracker with two tabs using Expo Router (file-based routing).

**State**: All habit data lives in `context/HabitsContext.tsx` — a single React context wrapping the entire app. Both tabs consume it via `useHabits()`. Data is persisted to device storage via AsyncStorage under the key `habit_tracker_v1`. The shape is `{ habits: Habit[], completions: Record<dateString, habitId[]> }`.

**Routing**: `app/_layout.tsx` is the root — it loads fonts, wraps everything in `HabitsProvider`, and defines the stack. `app/(tabs)/_layout.tsx` defines the two tabs. Adding a new tab means creating a new file in `app/(tabs)/` and registering it in the tab layout.

**Path aliases**: `@/` maps to the project root (configured in `tsconfig.json`), so imports look like `@/context/HabitsContext`.

**Icons**: Uses `@expo/vector-icons/Ionicons` (not `expo-symbols`, which is SDK 56+).
