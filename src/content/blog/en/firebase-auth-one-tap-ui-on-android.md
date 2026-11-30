---
title: 'Firebase Auth + One Tap UI on Android'
description: 'Learn how to implement One Tap sign-in and sign-up on your existing Firebase Android app'
pubDate: 'Apr 29 2020'
heroImage: '/images/medium/1_EFU8DF1LUfr1jLhoU_178A.png'
translationKey: 'firebase-auth-one-tap-ui-on-android'
---

Google has recently introduced [One Tap sign-in and sign-up on Android](https://developers.google.com/identity/one-tap/android/overview). This service allows your app’s new users to create an account, securely with just a single tap on a beautiful dialog.  
Users who already have an account can also have the same experience, so they don’t need to remember the username or password they had previously used when they created an account in that app.  
You can read more about One Tap in [this other post](https://medium.com/androiddevelopers/one-tap-sign-in-for-android-apps-2259ce15bc2c).

Here’s what that beautiful dialog looks like:

![](/images/medium/1_ExyWmpskey_jr471HiLKAw.png)

In this post, I’ll show you how to connect the One Tap UI with Firebase Authentication.

## Firebase Auth with Google Sign-In

I’ll assume that you’ve already implemented Google Sign-in using Firebase Auth on your Android app, so I’ll not go over the steps on how to do that. But if you haven’t, you can still do so by following [this guide on the documentation](https://firebase.google.com/docs/auth/android/google-signin#kotlin). Also, I’ll be using some of the methods created on this same documentation, so in case you see a method/property that you don’t recognize, please be sure to look for it on that page or on the [sample app](https://github.com/rosariopfernandes/FirebaseAuthOneTapUI) I’ve created.

Google’s One Tap UI comes bundled in `com.google.android.gms:play-services-auth` , which you might already be using, since this library is needed when you’re implementing Google Sign-In. Just check the dependencies on your `build.gradle(app)` file to make sure you’re using version `18.0.0` or higher.

Now the next thing we need to do is declare some variables and initialize them on the Activity’s `onCreate()` or (in my case) the fragment’s `onViewCreated()`:

```kotlin title="MainActivity.kt"
class MainActivity : AppCompatActivity() {

    private lateinit var oneTapClient: SignInClient
    private lateinit var signInRequest: BeginSignInRequest

    // Control whether user declined One Tap UI
    private var userDeclinedOneTap = false
    private val RC_ONE_TAP = 124

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // ... Your activity code to implement Google Sign in, etc

        oneTapClient = Identity.getSignInClient(this) // On a fragment, use requireContext() instead
        signInRequest = BeginSignInRequest.builder()
            .setGoogleIdTokenRequestOptions(
                BeginSignInRequest.GoogleIdTokenRequestOptions.builder()
                    .setSupported(true)
                    .setServerClientId(getString(R.string.default_web_client_id))
                    // Only show accounts previously used to sign in.
                    .setFilterByAuthorizedAccounts(true)
                    .build())
            .build()
    }
}
```

Notice that on our `BeginSignInRequest` we’re setting `filterByAuthorizedAccounts` to `true`. This means the OneTap UI will only display accounts that have previously logged in to this app. If you’re displaying the Google Sign -In option on a **Sign up** screen, you should set `filterByAuthorizedAccounts` to `false` instead, so that the UI displays all user accounts available on that Android device.

Those variables that we just declared will be used to initiate the One Tap sign-in flow on our `updateUI()` method (the one called from `onStart()`):

```kotlin title="MainActivity.kt"
class MainActivity : AppCompatActivity() {

    // variable declarations omitted for brevity

    override fun onCreate(savedInstanceState: Bundle?) {
        // ... Activity code omitted for brevity
    }

    override fun onStart() {
        super.onStart()
        // Check if user is signed in (non-null) and update UI accordingly.
        val currentUser = auth.currentUser
        updateUI(currentUser)
    }

    private fun updateUI(currentUser: FirebaseUser?) {
        if (currentUser != null) {
            // If currentUser != null, let's go to the next screen
            // TODO: Write your own logic to update your UI or go to a second Activity/Fragment
        } else {
            // If the user hasn't already declined to use One Tap sign-in
            if (!userDeclinedOneTap) {
                // Check if the user has saved credentials on our app
                // and display the One Tap UI
                oneTapClient.beginSignIn(signInRequest)
                    .addOnSuccessListener { result ->
                        // This listener will be triggered if the
                        // user does have saved credentials
                        try {
                            startIntentSenderForResult(
                                result.pendingIntent.intentSender, RC_ONE_TAP,
                                null, 0, 0, 0, null)
                        } catch (e: IntentSender.SendIntentException) {
                            Log.e(TAG, "Couldn't start One Tap UI: ${e.localizedMessage}")
                        }

                    }.addOnFailureListener { e ->
                        // No saved credentials found. Launch the One Tap sign-up flow, or
                        // do nothing and continue presenting the signed-out UI.
                        Log.e(TAG, "No saved credentials: ${e.localizedMessage}")
                    }
            }
        }
    }
}
```

If the `OnFailureListener` gets executed, it means the user has never logged in to this app before or another error occurred. One other error that might happen is the 24-hour cooldown period, which the OneTap UI uses as a way to limit the prompts that it shows. If you face this error during development, the [documentation](https://developers.google.com/identity/one-tap/android/get-saved-credentials#disable-one-tap) recommends:

> “… reset the cooldown by clearing Google Play services’ app storage.”

But otherwise, if the SuccessListener gets executed instead, `startIntentSenderForResult()` will display the One Tap UI for users to select the account they wish to use in order to continue. So we need to update our `onActivityResult` code in order to receive and handle the result coming from One Tap:

```kotlin title="MainActivity.kt"
class MainActivity : AppCompatActivity() {

  // ... Other methods such as onCreate()

  override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        super.onActivityResult(requestCode, resultCode, data)
        when (requestCode) {
            // Result returned from launching the Intent from GoogleSignInApi.getSignInIntent(...);
            RC_SIGN_IN -> { /* handle google sign in */ }
            // Result returned from launching the Intent from startIntentSenderForResult(...)
            RC_ONE_TAP -> {
                try {
                    val credential = oneTapClient.getSignInCredentialFromIntent(data)
                    // This credential contains a googleIdToken which
                    // we can use to authenticate with FirebaseAuth
                    credential.googleIdToken?.let {
                        firebaseAuthWithGoogle(it)
                    }
                } catch (e: ApiException) {
                    when (e.statusCode) {
                        CommonStatusCodes.CANCELED -> {
                            // The user closed the dialog
                            userDeclinedOneTap = true
                        }
                        CommonStatusCodes.NETWORK_ERROR -> {
                            // No Internet connection ?
                        }
                        else -> {
                            // Some other error
                        }
                    }
                }
            }
        }
    }
}
```

Note that if the user closes the One Tap UI, `getSignInCredentialFromIntent()` returns an `ApiException` with the status code `CommonStatusCodes.CANCELED`. In that case, we set our variable back to `false` and we don’t prompt the user again. Although using this variable may work fine, you can also use `SharedPreferences` instead, if you prefer.

And that’s it! You can now run your app and test the One Tap UI. This is what the One Tap UI with Google Sign-In should look like:

![](/images/medium/1_FuwCdQ0PckQcE_Bg4KfkoQ.png)

## Firebase Auth with Email/Password

If your app also provides Email/Password authentication, One Tap UI can also help your users signing in to your app using that method. You’ll need to update the `BeginSignInRequest` we created earlier and handle the result in the `onActivityResult()` function:

```kotlin title="MainActivity.kt"
class MainActivity: AppCompatActivity() {
  // variable declarations
  override fun onCreate(savedInstanceState: Bundle?) {
    // ... other initializations and function calls
    signInRequest = BeginSignInRequest.builder()
            // ADD THIS FOR EMAIL/PASSWORD
            .setPasswordRequestOptions(BeginSignInRequest.PasswordRequestOptions.builder()
                .setSupported(true)
                .build())
            .setGoogleIdTokenRequestOptions(/* the options */)
            .build()
    // the rest of the onCreate method
  }

  override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        super.onActivityResult(requestCode, resultCode, data)
        when (requestCode) {
            // Result returned from launching the Intent from GoogleSignInApi.getSignInIntent(...);
            RC_SIGN_IN -> { /* handle google sign in */ }
            // Result returned from launching the Intent from startIntentSenderForResult(...)
            RC_ONE_TAP -> {
                try {
                    val credential = oneTapClient.getSignInCredentialFromIntent(data)

                    // ... handle the google ID here

                    // ADD THIS FOR EMAIL/PASSWORD
                    credential.password?.let { password ->
                        // Call your method that signs in to Firebase Auth
                        // with Email/Password, passing credential.id as email
                        // and credential.password as password
                        signInWithPassword(credential.id, password)
                    }
                } catch (e: ApiException) { /* handle exception */ }
            }
        }
    }
}
```

This password request feature is backed by the [Autofill](https://developer.android.com/guide/topics/text/autofill) framework which was introduced in Android 8.0 (API level 26), so you’ll need to [optimize your app for Autofill](https://developer.android.com/guide/topics/text/autofill-optimize#kotlin). This means you should add `android:autofillHints` to your `EditText`’s XML as shown below:

```xml title="activity_main.xml"
<!-- Layout Declarations, etc -->

<!-- Email/Username field -->
<com.google.android.material.textfield.TextInputEditText
            ...
            android:autofillHints="username"
            android:hint="Email/Username" />

<!-- Password field -->
<com.google.android.material.textfield.TextInputEditText
            ...
            android:inputType="textPassword"
            android:autofillHints="password"
            android:hint="Password" />
<!-- Other Layout components -->
```

And this should do it. Now in order to test this feature, you’ll need to enable Autofill on your testing device, if you’re not already using it. To do that, make sure your device is running Android 8.0 (or above) and navigate to **Settings > System > Language and Input > Autofill** and select an Autofill framework.

Once you login for the first time on the app, Autofill will prompt if you want to save your credentials. If you accept, the next time you login to the app, One Tap UI should display your saved credentials:

![](/images/medium/1_g98h9zqiHJRtRS94YA9ShA.png)

---

Additionally, if you also have a website or a web app on the same Firebase project, you can also [enable automatic sign-in between apps and websites](https://developers.google.com/identity/smartlock-passwords/android/associate-apps-and-sites), which will allow your users to sign-in to your web app with the password they saved on the mobile app and vice-versa.

And that’s all for today. I hope this helps you implement One Tap sign-in and sign-up in your Firebase Apps. You can find the sample app on Github:

> **[rosariopfernandes/FirebaseAuthOneTapUI](https://github.com/rosariopfernandes/FirebaseAuthOneTapUI)**
> *Sample app to demonstrate how to use Firebase Authentication with Google One Tap UI …*
