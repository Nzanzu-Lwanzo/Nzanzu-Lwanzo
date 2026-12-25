# Firebase Cloud Messaging and Notifications

This tutorial describes how browser notifications work in this app and how to
rebuild the flow. It covers the Firebase Installation ID (FID) registration,
permission handling, foreground messages, background messages, and decryption
of message previews.

## Architecture at a glance

The browser has two message paths:

1. When a page for this origin is open, Firebase calls `onMessage`. The app
   decrypts the message body and displays an in-app toast.
2. When the page is in the background or closed, the root-scoped service worker
   receives the push, decrypts the body, and displays a system notification.
   Clicking it focuses an open app window or opens the requested same-origin
   link.

The frontend registers the Firebase installation with FCM and sends its FID to
the app backend. The backend associates the FID with the user's device and
targets it when sending a push. This implementation uses the FID-based
`register` / `onRegistered` APIs, not the legacy registration-token
`getToken` API.

## 1. Configure Firebase

Create a Firebase web app, enable Cloud Messaging, and configure a Web Push
certificate key in the Firebase console. Set the resulting web app values and
VAPID public key in [`src/lib/constants.ts`](../constants.ts):

| Constant | Firebase value |
| --- | --- |
| `VITE_FIREBASE_API_KEY` | Web API key |
| `VITE_FIREBASE_AUTH_DOMAIN` | Auth domain |
| `VITE_FIREBASE_PROJECT_ID` | Project ID |
| `VITE_FIREBASE_STORAGE_BUCKET` | Storage bucket |
| `VITE_FIREBASE_MSG_SENDER_ID` | Messaging sender ID |
| `VITE_FIREBASE_APP_ID` | App ID |
| `VITE_FIREBASE_MEASUREMENT_ID` | Measurement ID |
| `VITE_FIREBASE_VAPID_PUBLIC_KEY` | Web Push certificate's public key |

The Firebase web config and VAPID public key are public client configuration;
they do not need Docker build arguments or GitHub Actions secrets. Never put a
service-account key, FCM server credential, or other private credential in
`src/lib/constants.ts`.

In [`index.ts`](./index.ts), `firebaseConfig` is built from these constants.
The initializer first checks `isSupported()`, then reuses or initializes the
default Firebase app and returns its Messaging instance. Keeping one default
app avoids errors if multiple parts of the UI initialize Firebase at once.

Service workers and Push API require a secure context: use HTTPS in deployed
environments (localhost is allowed for development).

## 2. Ask permission and register the service worker

Request browser permission only in response to a user action, such as clicking
the notifications setting. The app checks that `Notification` exists, calls
`Notification.requestPermission()`, and saves the resulting permission in the
local device record. A permission other than `"granted"` stops the registration
flow.

The service worker must be available at the site root so its scope covers app
routes. [`worker.ts`](./worker.ts) registers `/firebase-messaging-sw.js` and appends
the public Firebase config constants as query parameters. The public worker
cannot directly import the app's constants module, so it reads the config from
its own script URL. This is still public data; do not add private server
credentials to the URL.

The service worker registration is then passed explicitly to FCM. This ensures
FCM uses this worker rather than relying on an implicit default registration.

## 3. Register with FCM using the FID

The FID identifies this Firebase installation. Registration has two parts:

1. Attach an `onRegistered` listener to the Messaging instance.
2. Call `register(messaging, { vapidKey, serviceWorkerRegistration })`.

The FID is delivered asynchronously to the listener; `register()` itself does
not return it. The listener posts it to the app backend using the existing
endpoint and request shape:

```json
{ "id": "<Firebase Installation ID>" }
```

In this app, that request is `POST /notification`. The backend must treat this
`id` as an FID and use its FID-based FCM send integration. If migrating an
installation from a legacy token registration, update the backend association
to the new FID rather than keeping both identifiers as if they were
interchangeable.

The listener is installed before calling `register()` so the registration
event cannot be missed. Its callback reports backend failures, and its
unsubscribe function is called when the React hook unmounts. When the app
starts, an existing local `"granted"` setting is checked against the browser
permission; if both still allow notifications, the app initializes Messaging,
registers the worker, and calls `register()` again so Firebase can refresh the
FID registration.

The current settings UI does not implement FCM unregistration yet; its
unsubscribe action is still marked as unavailable. Revoking browser permission
in the browser settings prevents future delivery.

## 4. Send the message payload

Send a notification title containing the sender's name and a body containing
the AES-GCM-encrypted message string. The encrypted string is JSON with
base64-encoded `iv` and `ciphertext`, as produced by
[`aesEncrypt`](../crypto/aes-gcm.ts). Include the chat ID in the data payload
so the receiving device can find the correct local chat key.

The backend sends each notification to the chat's FCM topic. The `chatID` is
also included in `data`, so both the service worker and the foreground page can
open that chat.

Example payload:

```json
{
  "topic": "<chat id>",
  "notification": {
    "title": "Sender Name",
    "body": "{\"iv\":\"<base64 IV>\",\"ciphertext\":\"<base64 ciphertext>\"}"
  },
  "data": {
    "chatID": "<chat id>",
    "senderName": "Sender Name",
    "link": "/chat/<chat id>"
  }
}
```

FCM data values must be strings. The app reads the encrypted body from
`notification.body`, or from `data.body` as a fallback. It prefers
`notification.title` for the sender name and then uses `data.senderName`.
`fcmOptions.link` takes precedence over `data.link`; if neither is supplied,
the toast and notification click open `/chat/<chatID>`.

## 5. Decrypt and display in the foreground

[`NotificationContextProvider`](../contexts/notification/provider.tsx)
subscribes to `onMessage` while a page is open and removes the listener when
the Messaging instance changes or the provider unmounts.

[`showForegroundNotification`](../contexts/notification/helpers.ts) extracts
the sender name, encrypted body, and `chatID`. It gets the chat's AES key via
[`getStoredChatKey`](../crypto/index.ts): use the locally cached raw AES key if
available; otherwise unwrap the chat key using the locally stored RSA private
key and cache the raw key. [`aesDecrypt`](../crypto/aes-gcm.ts) validates the
encrypted JSON, decrypts it with AES-GCM, and returns the plaintext for the
toast.

If the payload has no body, the sender name alone is shown. If the chat ID or
key is unavailable or decryption fails, the app logs the failure and shows a
generic “Nouveau message chiffré” toast rather than exposing ciphertext.

## 6. Handle and decrypt messages in the background

[`firebase-messaging-sw.js`](../../../public/firebase-messaging-sw.js) runs in
the service-worker global scope, separate from the page. It loads Firebase's
compat scripts from Google's CDN, initializes Firebase using the config in its
registration URL, and installs an `onBackgroundMessage` handler. Keep this
compat SDK version aligned with the Firebase SDK version in `package.json`.

The worker cannot import the app's Dexie module, so it reads the existing
IndexedDB database directly. The database is named `texdb`, and the `chats`
object store is defined in [`db/index.ts`](../db/index.ts). To decrypt:

1. Find the chat record using `data.chatID`.
2. Use `localAesKey` when the raw AES key has already been cached.
3. Otherwise, unwrap the encrypted chat key using the stored RSA private JWK.
4. Decode the message's base64 IV and ciphertext, decrypt with Web Crypto
   AES-GCM, and use the plaintext as the notification body.

If the chat is not stored on this device or decryption fails, the worker logs
the error and displays a generic encrypted-message notice. This avoids
displaying encrypted bytes as if they were readable text.

The worker creates the browser notification with the sender's name as the
title. Its `notificationclick` handler closes the notification, rejects links
to a different origin, and then navigates/focuses an existing app window or
opens a new one.

## 7. Reimplementation checklist

- Configure the Firebase web app and VAPID public key.
- Guard initialization with `isSupported()` and reuse the default Firebase app.
- Request browser notification permission from a user gesture.
- Register a root-scoped service worker and provide its Firebase config.
- Attach `onRegistered` before calling FCM `register()`.
- Send the resulting FID to the backend and target the chat topic for delivery.
- Include sender name, encrypted body, and `chatID` in each message.
- Handle `onMessage` in the page and `onBackgroundMessage` in the worker.
- Decrypt only on the receiving device using that chat's locally stored key.
- Show a safe fallback when the key is unavailable, and validate click links.

## Testing

1. Run the app over HTTPS or localhost with the Firebase constants configured
   in `src/lib/constants.ts`.
2. Enable notifications in the app and confirm the backend receives an FID at
   `POST /notification`.
3. Send a payload as described above to that FID.
4. With the app visible, confirm a toast displays the decrypted text.
5. With the app hidden or closed, confirm a system notification displays the
   decrypted text and clicking it opens or focuses the app.
