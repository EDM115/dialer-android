# `dialer-android`
An Android dialer exercise with a deliberately simple login gate. `MainActivity` checks hardcoded credentials (`admin`/`password`), opens an unlock screen, then enables a call button that launches Android's dialer intent with the chosen phone number.  
So yes, it is absolutely not a secure authentication system, but that is kind of the point : it demonstrates activities, intents, result passing, button states, toasts, and `ACTION_DIAL` in a compact app.  
Open it in Android Studio, sync Gradle, and run the `app` module on an emulator or device. The prebuilt APK in the app module can also be useful if you only want to test the result quickly.
