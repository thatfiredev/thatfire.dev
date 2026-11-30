---
title: 'Loading Images From Cloud Storage on Android using Coil'
description: 'Coroutines and extension functions for the rescue'
pubDate: 'Jun 15 2020'
heroImage: '/images/medium/1_k3_xSqvv0mj16W9oB9KfZw.jpeg'
translationKey: 'loading-images-from-cloud-storage-on-android-using-coil'
---

*Photo by [Soragrit Wongsa](https://unsplash.com/@invictar1997?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText) on [Unsplash](https://unsplash.com/s/photos/polaroid?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText)*

If you’re developing an Android app and you’re storing images in cloud storage for Firebase to later display in your app, you’re probably using an image loading library such as [Glide](https://github.com/bumptech/glide), [Picasso](https://github.com/square/picasso), [Fresco](https://github.com/facebook/fresco), or [firebase-ui-storage](https://github.com/firebase/FirebaseUI-Android/blob/master/storage/README.md). Yes, these libraries can do the job, but what if I told you there’s a more pleasant and efficient way?

In this article, I’ll introduce you to the new kid in town, [**Coil**](https://coil-kt.github.io/coil/)**,** and I’ll show you how to use it to load your cloud storage images with less boilerplate code.  
I’ll assume you’re already familiar with cloud storage for Firebase and already know how to use it in an Android app. If not, you may want to take a look at the [Documentation](https://firebase.google.com/docs/storage).

---

## Coil (Coroutines Image Loader)

Coil is an open-source Image Loading Library for Android. Unlike the other pre-existing libraries (Glide, Picasso, etc), Coil was built entirely in Kotlin and is backed by Coroutines. It’s also:

- **Easy to use:** Because it leverages some Kotlin language features, such as Kotlin Extension Functions, which allows you to keep your code simple and concise.
- **Lightweight:** It adds ~2000 methods to your APK, which is almost the same as Picasso and a little less than Glide.
- **Fast:** Its speed compares fairly to Picasso and Glide, as shown in [this benchmark](https://proandroiddev.com/coil-vs-picasso-vs-glide-get-ready-go-774add8cfd40).

---

## Getting Started

Because Coil uses Java 8, one of the prerequisites is that you enable Java 8 in your Android project. You can do so in your module’s `build.gradle` file:

```groovy title="build.gradle"
android {
    // ... all the other configurations

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}

tasks.withType(org.jetbrains.kotlin.gradle.tasks.KotlinCompile).all {
    kotlinOptions {
        jvmTarget = "1.8"
    }
}

dependencies {
    // ...
}
```

Then you add it as a dependency on that same file:

```groovy
dependencies {
    // ... other dependencies
    implementation 'io.coil-kt:coil:0.11.0'
}
```

---

### Usage

The simplest way to use Coil is by calling the `ImageView.load()` extension functions that the library provides:

```
// URL
imageView.load("https://www.example.com/image.jpg")

// Resource
imageView.load(R.drawable.image)
```

You can also specify a `placeholder` or any other additional configuration on a trailing lambda:

```
imageView.load("https://www.example.com/image.jpg") {
    placeholder(R.drawable.image)
    transformations(CircleCropTransformation())
}
```

Apart from the extension functions, Coil also provides other ways to load images, such as [Requests](https://coil-kt.github.io/coil/requests/) and [Image Loaders](https://coil-kt.github.io/coil/image_loaders/), which I won’t go through for brevity. But you can learn more about them in their [Documentation](https://coil-kt.github.io/coil/getting_started/).

---

## Coil Plus Cloud Storage for Firebase

Let’s say you have an image stored on Cloud Storage for Firebase, which can be accessed using the path “users/me/profile.png”. To display this image on an `ImageView` in your Android App, you may need to get its `download URL` first and then pass it to Coil, as [the docs](https://firebase.google.com/docs/storage/android/download-files#download_data_via_url) suggest:

```kotlin title="MainActivity.kt"
val imageView: ImageView
val storageRef = FirebaseStorage.getInstance().reference
val imageRef = storageRef.child("users/me/profile.png")

imageRef.downloadUrl.addOnSuccessListener { url ->
    imageView.load(url)
}.addOnFailureListener {
    // Handle any errors
}
```

It looks simple, right? But what if I told you that even this can be simplified?  
That’s where [firecoil](https://firebaseopensource.com/projects/rosariopfernandes/firecoil/) comes in.

## firecoil: Firebase and Coil

[firecoil](https://firebaseopensource.com/projects/rosariopfernandes/firecoil/) is an open-source library that allows you to load images with Coil by simply providing the `StorageReference` of said image. To use firecoil, you’ll need to add the `jitpack` maven to your project’s `build.gradle` file:

```
repositories {
    // ...
    maven { url 'https://jitpack.io' }
}
```

Next add the firecoil dependency to your module’s `build.gradle` file:

```groovy
implementation 'com.github.rosariopfernandes:firecoil:0.2.0'
```

Now with firecoil you no longer need to get the download URL. You can simply pass your `StorageReference` to the `ImageView.load()` extension function provided by the library:

```kotlin title="MainActivity.kt"
val imageView: ImageView
val imageRef = storageRef.child("users/me/profile.png")

imageView.load(imageRef)
```

Since firecoil is built on top of Coil, you can also use a trailing lambda to specify additional configuration:

```kotlin title="MainActivity.kt"
val imageView: ImageView
val imageRef = storageRef.child("users/me/profile.png")

imageView.load(imageRef) {
  crossfade(true)
  placeholder(R.drawable.ic_person)
  transformations(CircleCropTransformation())
}
```

That’s it! With this simple and concise snippet, your app should now have beautiful images displayed.

---

## Resources

- Coil on GitHub: [https://github.com/coil-kt/coil](https://github.com/coil-kt/coil)
- firecoil on GitHub: [https://github.com/rosariopfernandes/firecoil](https://github.com/rosariopfernandes/firecoil)
- Coil Documentation: [https://coil-kt.github.io/coil/](https://coil-kt.github.io/coil/)
- firecoil Documentation: [https://firebaseopensource.com/projects/rosariopfernandes/firecoil](https://firebaseopensource.com/projects/rosariopfernandes/firecoil)
- Glide vs. Picasso vs. Coil Benchmark: [https://proandroiddev.com/coil-vs-picasso-vs-glide-get-ready-go-774add8cfd40](https://proandroiddev.com/coil-vs-picasso-vs-glide-get-ready-go-774add8cfd40?gi=f21b6d717eec)
