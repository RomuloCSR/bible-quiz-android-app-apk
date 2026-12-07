# Bible Quiz – Android Phone App

A free Bible quiz for your Android phone: 1,338 questions from the 66 books of the Bible.

## 📱 [DOWNLOAD FOR ANDROID (tap here)](https://github.com/RomuloCSR/bible-quiz-android-app-apk/releases/latest/download/BibleQuiz.apk)

**Free • No ads • Works without internet • Always the newest version**

**Share it:** copy this link and send it by WhatsApp:

```
https://github.com/RomuloCSR/bible-quiz-android-app-apk/releases/latest/download/BibleQuiz.apk
```

---

## How to install (Android 7 or newer)

1. On your phone, tap **DOWNLOAD FOR ANDROID** above. The file `BibleQuiz.apk` is downloaded.
2. Open the downloaded file (from the notification or from the *Downloads* folder).
3. If the phone asks to allow installs from this source (for example, from Chrome or Files), tap **Settings**, turn on **Allow from this source** and go back.
4. Tap **Install**.
5. Open **Bible Quiz** from your apps.

> **Already have the app?** Download it and install it again over the old one. You do not need to uninstall it.

### Is it safe? (about the warning when you install)

Yes. Android shows a warning for any app that does not come from the Play Store. If **Google Play Protect** shows a warning, tap **More details** and then **Install anyway**.

* The app is free and is not sold in a store. That is the only reason for the warning.
* The app asks for **no permissions**: no contacts, no camera, no location, no files.
* All the code is open on this page, so anyone can check it.

---

## What the app does

* **1,338 questions** from the 66 books of the Bible.
* Play **All**, **Old Testament**, **New Testament** or **by book**.
* **3 answers** and one is right. If you are unsure, the **hint** shows the verse.
* After you answer, read the **verse** and the **lesson**.
* **Final score** at the end of each round and a next challenge, always a little bigger.
* Questions are drawn **without repeats**, and your progress is saved on the phone.
* **4 colors** and **light or dark** mode.
* **Recommend the app** button to send it by WhatsApp.
* **Bible text:** WEB, a public domain Bible in modern English ([ebible.org](https://ebible.org/)).
* **Free, no ads, no sign-up, no data collected, and it works without internet.**

## Links

* **Play online:** [biblialivre.app.br/bible-quiz](https://www.biblialivre.app.br/bible-quiz/)
* **Bible Quiz for Windows:** [bible-quiz-windows-app](https://github.com/RomuloCSR/bible-quiz-windows-app)
* **Bible Quiz for Linux:** [bible-quiz-linux-app](https://github.com/RomuloCSR/bible-quiz-linux-app)

**Found an error?** Please report it only in the [Issues](https://github.com/RomuloCSR/bible-quiz-android-app-apk/issues) tab. Write the book, the question and what is wrong.

**Voluntary donations to the ministry via PayPal:** rocosari@gmail.com

---

## For developers

Everything the app needs is in this repository; nothing is read from other folders.

| Folder / file | What it is |
|---|---|
| `ui/` | the quiz screen (HTML, CSS and JavaScript); `ui/dados/perguntas.js` is generated, do not edit it by hand |
| `android/` | the Android project (Kotlin, WebView); `android/montar-apk.sh` builds and checks the APK |
| `dados/perguntas-en/` | the questions, one JSON file per book (01-GEN to 66-REV) |
| `dados/site/` | `livros.js` (book names) and `todas.js` (verse reference and text), copied from the site |
| `ferramentas/gerar_dados.py` | makes `ui/dados/perguntas.js` from `dados/` |
| `ferramentas/conferir_dados.py` | checks `ui/dados/perguntas.js` field by field against `dados/` |
| `ferramentas/gerar-icones.ps1` | makes the Android icons from `ui/imagens/icone.png` |
| `ferramentas/teste-sorteio.html` | test of the question draw and the screen flow (open it in a browser) |

**Build and check** (PowerShell, in the repository root; needs WSL Ubuntu with the Android SDK in `~/android-sdk`):

```powershell
wsl -e sh -c "python3 -B ferramentas/gerar_dados.py && python3 -B ferramentas/conferir_dados.py"
wsl -e bash android/montar-apk.sh
```

The check must say `RESULTADO: OK, iguais`. The APK goes to `release-1.1\BibleQuiz.apk` (outside git), signed with the
Android SDK debug key of the build machine, and the script shows the signature, the package data, the permissions and the SHA-256.

App ID `br.app.biblialivre.biblequiz`, version 1.1 (code 2), Android 7 or newer, no permissions.

## License

The code and the questions are under the [GNU GPL v3](LICENSE). The Bible verses come from a public domain text.
