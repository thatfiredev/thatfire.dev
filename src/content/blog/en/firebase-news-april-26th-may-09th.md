---
title: 'Firebase News: April 26th — May 09th?'
description: 'This is Article 02 of “Firebase News” — a series of articles where you can find the most recent news from the Firebase World. A new…'
pubDate: 'May 11 2020'
heroImage: '/images/medium/1_RYgcmVpE133EiA9EO8aVaw.png'
translationKey: 'firebase-news-april-26th-may-09th'
---

This is Article 02 of “Firebase News” — a series of articles where you can find the most recent news from the Firebase World. A new article is posted every 1–2weeks discussing (most of) the changes made on the official tools, SDKs, sample apps and some of the 3rd party libraries. Also expect to see what’s new on: the [official Firebase blog](https://firebase.googleblog.com/), the [Firebase Developers Medium publication](https://medium.com/firebase-developers), the [Firebase Youtube Channel](https://www.youtube.com/user/Firebase/) and the [Firebase Open Source site](https://firebaseopensource.com/).

**Disclaimer: I do not work for Firebase, Google or any other organization here mentioned. Views, thoughts, and opinions expressed in this article belong solely to me, and not necessarily to these organizations.**

---

## Firebase Admin SDKs

### Python Admin SDK

[Version 4.2.0](https://firebase.google.com/support/release-notes/admin/python#version_420_-_30_april_2020) was released and it introduces a new`tenant_mgt` module that provides APIs to work with [Multi-tenancy](https://cloud.google.com/blog/products/identity-security/multi-tenancy-support-identity-platform-now-generally-available). You can read more about Multi-tenant applications in [this blog post](https://medium.com/firebase-developers/multi-tenant-applications-with-firebase-and-google-cloud-4d0d02b7d859) by [Hiranya Jayathilaka](https://medium.com/u/7f5798693e07).

### Node.js Admin SDK

Starting in [version 8.12.0](https://firebase.google.com/support/release-notes/admin/node#version_8120_-_06_may_2020), developers using the NodeJS Admin SDK can now retrieve and delete users in bulk, using the newly added `getUsers()` and `deleteUsers()` functions. Learn more about it on [this other blog post](https://medium.com/@hiranya911/firebase-fetching-and-deleting-user-accounts-in-bulk-44ad84926539) by Hiranya.

### .Net Admin SDK

[Version 1.12.0](https://firebase.google.com/support/release-notes/admin/dotnet#version_1120_-_06_may_2020) of the .Net Admin SDK has 2 new methods to manage Firebase session cookies: `CreateSessionCookieAsync()` and `VerifySessionCookieAsync()`.

## Firebase Open Source

Two (2) new Kotlin projects have been added to [firebaseopensource.com](https://firebaseopensource.com) :

- [firebase-kotlin-sdk](https://firebaseopensource.com/projects/GitLiveApp/firebase-kotlin-sdk/) from [GitLiveApp](https://github.com/GitLiveApp/). As the name suggests, this project is an unofficial Kotlin SDK for Firebase. Unlike the official Firebase KTX, this project does not extend the Java SDK, instead, it was built on top of it, with Kotlin-first design in mind. It also supports writing for Kotlin multiplatform, which means you can use the same code for Android, iOS and JavaScript.
- [kotfirebase](https://firebaseopensource.com/projects/raipankaj/kotfirebase/) by [raipankaj](https://github.com/raipankaj) - a Kotlin wrapper for the Firebase SDK. The project aims to bring the usage of each API down to one line of code.

## Firebase Youtube Channel

We have four (4) new videos on the Youtube Channel:

<iframe src="https://www.youtube.com/embed/5GzFDXvZxKM?feature=oembed" title="Embedded video" style="width: 100%; aspect-ratio: 16 / 9; border: 0;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe>

<iframe src="https://www.youtube.com/embed/JAaCUmQ6LBo?feature=oembed" title="Embedded video" style="width: 100%; aspect-ratio: 16 / 9; border: 0;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe>

<iframe src="https://www.youtube.com/embed/yE3AiheI54g?feature=oembed" title="Embedded video" style="width: 100%; aspect-ratio: 16 / 9; border: 0;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe>

<iframe src="https://www.youtube.com/embed/f6u3AnOKZd0?feature=oembed" title="Embedded video" style="width: 100%; aspect-ratio: 16 / 9; border: 0;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe>

---

## Other Minor Releases

### Android

- [Firebase Installations 16.3.0](https://firebase.google.com/support/release-notes/android#installations_v16-3-0) and [Firebase Instance ID 20.1.7](https://firebase.google.com/support/release-notes/android#iid_v20-1-7) improved the detection of invalid `FirebaseOptions` values.
- [Crashlytics Gradle plugin version 2.1.0](https://firebase.google.com/support/release-notes/android#crashlytics_gradle_plugin_v2-1-0) - minor bug fixes.
- [App Distribution Gradle plugin version 1.4.1](https://firebase.google.com/support/release-notes/android#appdistro_gradle_plugin_v1-4-1) - bug fixes.
- [Analytics 17.4.1](https://firebase.google.com/support/release-notes/android#analytics_v17-4-1) - the Event [SELECT_CONTENT](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics.Event#SELECT_CONTENT) has been un-deprecated.

### iOS

[Version 6.24.0](https://firebase.google.com/support/release-notes/ios#version_6240_-_may_5_2020) - bug fixes to Analytics, Authentication, Crashlytics, Realtime Database, Cloud Firestore, In App Messaging, FCM and Remote Config.

### Firebase Tools 8.2.0

[Version 8.2.0](https://github.com/firebase/firebase-tools/releases/tag/v8.2.0) - Minor improvements and dependency updates.

### **Firebase Extensions**

- [storage-resize-images 0.1.7](https://github.com/firebase/extensions/releases/tag/storage-resize-images-0.1.7) - fixed a bug that prevents resized images from being shown in the Firebase Console.  
  Fixed an issue where the extensions would resize the wrong image, due to caching errors.
- [firestore-translate-text 0.1.2](https://github.com/firebase/extensions/releases/tag/firestore-translate-text-0.1.2) - target languages can now be reconfigured.
- [firestore-send-email 0.1.4](https://github.com/firebase/extensions/releases/tag/firestore-send-email-0.1.4) - the “default FROM” parameter now accepts a name before the email. E.g: `Friendly User <foobar@example.com>`
