---
title: 'Firebase News: April 19th — 25th'
description: 'The Hello World'
pubDate: 'Apr 27 2020'
heroImage: '/images/medium/1_RYgcmVpE133EiA9EO8aVaw.png'
translationKey: 'firebase-news-april-19th-25th'
---

This is Article 01 of “Firebase News” - a series of articles where you can find the most recent news from the Firebase World. A new article will be posted every 1–2weeks discussing (most of) the changes made on the official tools, SDKs, sample apps and some of the 3rd party libraries. Also expect to see what’s new on: the [official Firebase blog](https://firebase.googleblog.com/), the [Firebase Developers Medium publication](https://medium.com/firebase-developers), the [Firebase Youtube Channel](https://www.youtube.com/user/Firebase/) and the [Firebase Open Source site](https://firebaseopensource.com/).

**Disclaimer: I do not work for Firebase, Google or any other organization here mentioned. Views, thoughts, and opinions expressed in this article belong solely to me, and not necessarily to these organizations.**

---

## Firebase Android SDK

Let’s start with the Android SDK, one of my personal favorites.

A bunch of libraries from the Android SDK were updated. Most notably:

### Authentication got a KTX library

General Availability of the [KTX libraries was announced](http://firebase.googleblog.com/2020/03/firebase-kotlin-ga.html) by the end of March 2020 and recently, Authentication got its KTX library.

This means that if you use Kotlin to build your Android Apps, you can update your code to be more concise and idiomatic while leveraging some of the Kotlin language features.  
To get started with Authentication KTX, simply add the `-ktx` suffix to the gradle dependency and make sure you’re using version 19.3.1 or above:

```groovy
dependencies {
  // Other dependencies
  implementation "com.google.firebase:firebase-auth-ktx:19.3.1"
}
```

This allows you to use some of the new Extension Functions:

```kotlin title="AuthActivity.kt"
val firebaseAuth = Firebase.auth // Equivalent to FirebaseAuth.getInstance()

// Update a user's profile
// https://firebase.google.com/docs/auth/android/manage-users#update_a_users_profile
firebaseAuth.currentUser?.updateProfile(userProfileChangeRequest {
    displayName = "Jane Doe"
    photoUri = Uri.parse("https://profile.picture.url")
})

// Passing state/continue URL in email actions
// https://firebase.google.com/docs/auth/android/passing-state-in-email-actions#passing_statecontinue_url_in_email_actions
firebaseAuth.currentUser?.sendEmailVerification(actionCodeSettings {
    url = "https://my_custom.url"
    iosBundleId = "com.example.ios"
    setAndroidPackageName("com.example.android", false, null)
})
```

You can find more Extensions included in the Auth KTX on the [reference docs](https://firebase.google.com/docs/reference/kotlin/com/google/firebase/auth/ktx/package-summary).

### Firebase Crashlytics SDK out of beta

This year, Firebase announced a [new Crashlytics SDK](https://firebase.google.com/docs/crashlytics/get-started-new-sdk?platform=android), which should replace [Fabric’s Crashlytics](https://firebase.google.com/docs/crashlytics/get-started). The new SDK, that just graduated from beta, is more consistent with the other Firebase SDKs and offers improved APIs. It also includes a [SDK for NDK](https://github.com/firebase/firebase-android-sdk/tree/master/firebase-crashlytics-ndk) and a gradle Plugin. This gradle plugin should replace the previous fabric plugin that was necessary to use the Crashlytics SDK.

What I personally like about this SDK is the fact that it offers a Singleton just like all the other Firebase libraries. This makes it easier to mock a Crashlytics instance when writing tests for you app. So instead of `Fabric.with(getContext(), Crashlytics())`, you’ll now be using `FirebaseCrashlytics.getInstance()`.

And to learn how to upgrade to the new Firebase Crashlytics SDK, you can check the [migration guide](https://firebase.google.com/docs/crashlytics/upgrade-sdk?platform=android).

### Atomic field value increments for the Realtime Time Database

This is a feature that I was hoping for. As you might know, it is hard to keep counters or any other field that might suffer concurrent modifications. In order to solve this problem, you can either [make use of Cloud Functions](https://github.com/firebase/functions-samples/tree/master/child-count) or [update your fields using Transactions](https://firebase.google.com/docs/database/android/read-and-write#save_data_as_transactions). Starting in version 19.3.0, you can now use `ServerValue.increment(double)` to increment your counters atomically.

For example, if you were to increment a user’s score in the database, you can simply do:

```
val reference: DatabaseReference = ...
reference.child("userId").updateChildren(
  hashMapOf("score" to ServerValue.increment(5)) //incrementing by 5
)
```

---

## Firebase iOS SDK

Obviously, the iOS SDK couldn’t be left behind. Like the Android SDK, it also got:

- The [new Crashlytics SDK](https://firebase.google.com/docs/crashlytics/upgrade-sdk) out of beta;
- Realtime Database’s [atomic field value increments](https://firebase.google.com/support/release-notes/ios#realtime-database) with `ServerValue.increment()`.

---

## Server Admin SDKs

### Node.js

- Since this SDK depends on the JavaScript client SDK, it has inherited the `admin.database.ServerValue.increment()` for atomic field value increments.
- ML Kit for Firebase now provides an API for creating, updating, getting, listing, publishing, unpublishing, and deleting Firebase-hosted custom ML models. You can use this API by calling `admin.machineLearning()` learn more on the [Firebase Documentation](https://firebase.google.com/docs/ml-kit/manage-hosted-models#nodejs).
- Another API that was recently added is the Remote Config API, which enables developers to programmatically manage the set of JSON-formatted parameters and conditions known as the Remote Config template. The API can be used by `admin.remoteConfig()` and you can see all the available functions on the [Reference Docs](https://firebase.google.com/docs/reference/admin/node/admin.remoteConfig.RemoteConfig).

### Python

Just like the Node.js Admin SDK, the Python Admin SDK also got the api to manage hosted ML modules. You can use it by importing the ml module: `from firebase_admin import ml`. More usage details on the [Firebase Documentation](https://firebase.google.com/docs/ml-kit/manage-hosted-models#python).

### .NET

The Admin .NET Authentication SDK has 2 new APIs: `RevokeRefreshTokensAsync()`for revoking any previously issued refresh tokens to a user and `VerifyIdTokenAsync()` to check if a given ID token has been revoked since it was issued.

---

## Firebase Extensions

### storage-resize-images now supports WebP

The storage-resize-images extension was backed by the [imagemagick](https://www.npmjs.com/package/imagemagick) npm module, which does not include WebP support. In order to provide WebP support, the Extensions Team changed the extension to use the [sharp](https://www.npmjs.com/package/sharp) npm module instead. This change comes in [version 0.1.6](https://github.com/firebase/extensions/releases/tag/storage-resize-images-v0.1.6) of the extension. See the documentation to find out [how to upgrade extensions](https://firebase.google.com/docs/extensions/manage-installed-extensions?platform=console#update-version).

---

## Firebase Youtube Channel

A [new video](https://www.youtube.com/watch?v=6iTmteRd07Q) from the [Build a to-do list app w/ SwiftUI & Firebase Semi-live Series](https://www.youtube.com/playlist?list=PLl-K7zZEsYLkTjfUJvjiPZ14F5c81uDuN) was posted. On this one, [Peter Friese](https://medium.com/u/ea0b1eb1f5d2) shows how to implement Sign in with Apple on iOS using Firebase Authentication for users to sign in with Apple ID.

---

## [Bonus] Firebase Virtual Meetups

This month, Firebase has also been hosting a series of [Virtual Meetups](https://events.withgoogle.com/firebase-virtual-meetup/) aimed at bringing together Firebasers and developers in intimate online settings.  
Last week they hosted “Building Secure Apps with Firebase” with a great presentation from [Megha Bangalore](https://medium.com/u/d46602c082f7) and this week, on April 29th, they’ll be hosting “Achieving Continuous Deployment with Firebase Remote Config” with [Steve Wilber](https://medium.com/u/731f9e4a45a3). You can see the schedule for future meetups and/or register to attend on [their website](https://events.withgoogle.com/firebase-virtual-meetup/registrations/new/).

---

And that’s it for this week. Bellow you can find the other minor releases that happened over the past week.

As mentioned in the beginning of the article, this is the first one of the series. So please let me know in the comments if this was helpful to you and what would you like to see featured here.

Hat tip to [Chet Haase](https://medium.com/u/cb2c4874d3e9) for the amazing job he’s been doing with the [Now In Android](https://medium.com/androiddevelopers/now-in-android-16-9a282ebd3f42) Blog, Video and Podcast series, which was the inspiration for the creation of this series.

---

## Other Minor Releases

### Android

- [Analytics 17.4.0](https://firebase.google.com/support/release-notes/android#analytics_v17-4-0) - bug fixes and deprecation of the [Install Referrer Broadcast](https://android-developers.googleblog.com/2019/11/still-using-installbroadcast-switch-to.html) Receiver;
- [Cloud Firestore 21.4.3](https://firebase.google.com/support/release-notes/android#firestore_v21-4-3) - limited the number of concurrent document lookups it will perform when resolving inconsistencies in the local cache.
- [Cloud Messaging 20.1.6](https://firebase.google.com/support/release-notes/android#messaging_v20-1-6) - Bug fixes
- [In-App-Messaging](https://firebase.google.com/support/release-notes/android#inappmessaging_v19-0-6) and In-App-Messaging Display 19.0.6 - bug fixes.
- [Firebase Instance IID 20.1.6](https://firebase.google.com/support/release-notes/android#iid_v20-1-6) - improved `FirebaseOptions` validation. This may not sound like a huge change, but it might show you some errors if you do not provide an `api key`, an `app id` and a `project id`. In some cases, re-downloading the `google-services.json` file from the Firebase Console might help you fix the errors.
- [MLKit Common 22.1.1](https://firebase.google.com/support/release-notes/android#mlkit-common_v22-1-1), [Predictions 19.0.7](https://firebase.google.com/support/release-notes/android#performance_v19-0-7) and [Remote Config 19.1.4](https://firebase.google.com/support/release-notes/android#remote-config_v19-1-4) - internal changes to later migrate from Firebase Instance IID to [Firebase Installations](https://firebase.google.com/docs/projects/manage-installations).

### iOS

Bug fixes and internal changes on the modules: [Analytics](https://firebase.google.com/support/release-notes/ios#analytics), [Auth](https://firebase.google.com/support/release-notes/ios#authentication), [Cloud Firestore](https://firebase.google.com/support/release-notes/ios#cloud-firestore), [In App Messaging](https://firebase.google.com/support/release-notes/ios#firebase-in-app-messaging), [FCM](https://firebase.google.com/support/release-notes/ios#fcm) and [Storage](https://firebase.google.com/support/release-notes/ios#storage).

### JavaScript (Web) 7.14.2

- [Cloud Firestore](https://firebase.google.com/support/release-notes/js#cloud-firestore) now rejects write operations if they cannot be persisted in IndexedDB. Previously, these errors crashed the client. This should also fix more crashes related to IndexedDB.
- [Cloud Messaging](https://firebase.google.com/support/release-notes/js#fcm) - changed to compare hostname instead of the entire URL to decide if there is a matching window client.

### Unity 6.14.0

- [Cloud Firestore](https://firebase.google.com/support/release-notes/unity#cloud-firestore) - `Firestore.LoggingEnabled` is replaced with `Firestore.LogLevel` for consistency with other Firebase Unity APIs and its getter was removed.
- [Crashlytics](https://firebase.google.com/support/release-notes/unity#crashlytics) - (iOS) Removed references to UIWebView APIs to prevent App Store rejections.

### Server Admin SDKs

- [Node. Auth](https://firebase.google.com/support/release-notes/admin/node#authentication) - Exposed `email`, `email_verified`, `phone_number`, and `picture` fields from the `DecodedIdToken` type.
- [Go 3.12.1](https://firebase.google.com/support/release-notes/admin/go#version_3121_-_23_april_2020) - Deferred credential loading until required, which allows some APIs like `auth.VerifyIDToken()` to be called without credentials.  
  - Cloud Firestore updated the remote endpoint used by topic management operations.

### Firebase Extensions

- [firestore-bigquer-export-v0.1.4](https://github.com/firebase/extensions/releases/tag/firestore-bigquery-export-v0.1.4) - bug fixes

### Cloud Functions

- [Cloud Functions v3.6.1](https://github.com/firebase/firebase-functions/releases/tag/v3.6.1) - updates TypeScript dependency to fix build issues.

### Firebase CLI

- [Firebase Tools v8.1.1](https://github.com/firebase/firebase-tools/releases/tag/v8.1.1) - Fixes error when deploying Cloud Functions for Firebase from a project subdirectory.
