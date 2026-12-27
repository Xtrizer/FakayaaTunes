# Building FakayaaTunes into an APK

## Option A (recommended): free cloud build with GitHub, no PC needed
1. Make a free GitHub account, create an empty repository (e.g. FakayaaTunes).
2. On the phone install Termux (from F-Droid), then:
   pkg install git unzip
   termux-setup-storage
   cd ~ && unzip ~/storage/downloads/FakayaaTunes.zip && cd FakayaaTunes
   git init && git add . && git commit -m "first" && git branch -M main
   git remote add origin https://github.com/YOUR_NAME/FakayaaTunes.git
   git push -u origin main        # password = a Personal Access Token from GitHub > Settings > Developer settings
3. Open the repo in the browser > Actions > "Build APK" (it starts by itself). After ~5-10 minutes open the finished run > Artifacts > download FakayaaTunes-release-apk, unzip, install app-release.apk (allow "install unknown apps").
4. If the run fails, open the run, copy the red error text and send it to me.

## Option B: PC with Android Studio
Open the folder, wait for Gradle sync, Build > Build APK(s), or plug the phone (USB debugging) and press Run.

## Option C: on the phone itself
Possible with Android IDE apps, but Compose + a recent Gradle plugin is heavy for a phone, and the original AndroidIDE project says it is no longer maintained. Treat it as a last resort.
