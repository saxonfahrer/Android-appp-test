# Test-App

Kleine Android-App (Kotlin, Jetpack Compose), um das Bauen per GitHub Actions auszuprobieren.

**Installieren:** [test-app.apk herunterladen](https://github.com/saxonfahrer/Android-appp-test/releases/latest/download/test-app.apk)

Jede Änderung auf `main` baut automatisch eine neue APK und legt sie unter „Releases“ ab.
Der Code des Bildschirms steht in `app/src/main/java/de/saxonfahrer/testapp/MainActivity.kt`.

`app/debug.keystore` ist ein öffentlicher Test-Schlüssel und nicht für eine echte Veröffentlichung gedacht.
