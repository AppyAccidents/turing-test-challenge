# Turing Test Challenge

Guess which text a human wrote and which an AI generated.

## Development

Keep incremental edits inside `src/` and the test suites (`__tests__/` and colocated tests). Test each step. Ask before network or secret-dependent work.

Use `npm ci` with the committed lockfile, `npm start`, `npm run ios`, `npx expo start --android`, `npm run web`, `npm run typecheck` and `npm test` (Jest). Install Expo libraries with `npx expo install`. After code changes run `npx expo install --fix` followed by `npx expo prebuild --clean`. Protect native work first because clean prebuild regenerates both native projects, particularly after native module or app.json changes.

## EAS Build Commands

```bash
eas build --profile development --platform ios
eas build --profile development --platform android
eas build --profile production --platform ios
eas build --profile production --platform android
eas submit --platform ios
eas submit --platform android
```

Use the profiles in `eas.json`. Check platform configuration and permissions in `app.json` before builds. The new architecture is enabled. Verify Android configuration before targeting Android.

## Runtime

The MVP includes local play, scoring and milestones. Treat social, monetization and expansion phase labels in the roadmap as historical. Check the code for individual capabilities.

- Expo SDK 54, React Native, strict TypeScript. `index.ts` loads `App.tsx`. Keep React Navigation bottom tabs for Play, Local (leaderboard), Achieve (milestones) and Profile.
- Keep XP and streaks offline-first. Initialize async Expo SQLite once at startup with `initDb` in `src/db/client.ts`. Zustand in `src/store/useStore.ts` delegates `addXp` to `addXpWithOptions`. Keep milestone checks with the score update. Do not assume separate database writes are atomic.
- The leaderboard reads local data. The Supabase schema is for possible future auth and secondary sync. If connected, sync profiles after successful XP gains for signed-in users.
- `src/utils/mockData.ts` creates TextPair entries from `src/data/questions.ts`. Expand that source when adding pairs.
- `src/utils/iap.ts` uses react-native-iap for non-consumable Pro purchases and restore. Gate premium behavior with `isPro`. Notifications live in `src/utils/notifications.ts`.
- `src/utils/widget.ts` writes streak and XP to `widget_data.json` via FileSystem.writeAsStringAsync. A native home screen widget still needs a reader and shared access in a development build.
- Preserve the high-contrast Synthwave look (“AI Slop”), navy, purple, cyan, pink and translucent glass cards. Use StyleSheet, expo-haptics and Reanimated for effects such as the QuizView scanline. Call hooks at component level, never in callbacks.

## Design requirements for future work

The earlier Expo template describes features beyond this checkout. Keep these constraints when working on those features.

- Use functional components, memoize where useful, prefer padding or margins over lineHeight, and avoid hardcoded strings. Prefer Expo SQLite storage over AsyncStorage.
- Localize with i18next, react-i18next and expo-localization. Preserve Turkish characters including ı, İ, ü, ö, ç, ş and ğ. Restart on language change. Keep theme and navigation providers consistent.
- Swipe onboarding uses a full-screen remote video with gradient overlay. Use expo-video, expo-audio and expo-linear-gradient. Persist completion and show the paywall immediately, then enter tabs after purchase or skip.
- The template’s RevenueCat subscription design calls for weekly by default and a highlighted yearly option with a 50% discount badge. Verify pricing before displaying discounts. Keep the current non-consumable flow unless the product changes.
- Settings should offer language, light/dark/system theme, notifications, Remove Ads for non-Pro users and onboarding reset.
- If ads are introduced, use only react-native-google-mobile-ads. Gate tab banners on non-Pro status, use test IDs in development and configure real IDs only for release. Check tracking permission and iOS push entitlements where applicable.
- Check all languages, light and dark modes, multiple screen sizes, notifications, premium and restore flows, offline play and target SDK currency before release.
