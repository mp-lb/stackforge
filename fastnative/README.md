# Fastnative

Set up a standalone Expo app with npm. Use [Arcnative](../arcnative/README.md) for signed builds and OTA publication.

1. Create and clone the mobile repository, then run `npx create-expo-app@latest . --template tabs@latest --no-install` and `npm install`.
2. Install `@mp-lb/react-native-updates` and use `npx expo install expo-updates` to select the native module matching the app's Expo SDK. Follow [Automatic updates](updates.md). This is required for every app, including apps without authentication. Mount the provider once above navigation and expose its debug panel from the app's debug page.
3. Add one native flow against the existing API. Install the backend's published mobile-safe tRPC client if needed. Forum's [client package](https://github.com/mp-lb/forum/tree/main/packages/trpc) is an example.
4. Install [mobile-kit](https://github.com/mp-lb/tools/tree/main/packages/mobile-kit) when shared native helpers are useful. Authentication is optional. Follow the [Clerk augmentation](augmentations/clerk.md) when using Clerk.
5. If the app lets people create accounts, set up [account deletion](https://github.com/mp-lb/tools/tree/main/packages/mobile-kit#account-deletion) during app setup. Connect the deletion request to the signed-in account and let users initiate it within the app. Choose the screen and navigation that fit the app.
6. Run `npx expo lint` and `npx tsc --noEmit`. Verify the core flow on a device with an Expo development build, then verify automatic updates in a release build using the update acceptance steps.
