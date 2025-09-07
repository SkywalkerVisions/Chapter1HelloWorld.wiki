## **Context**
RootCellar reduces household food waste by tracking freezer/pantry items and surfacing expiration reminders. After installing the Android tools, this guide will document the initial setup, allowing development to begin. Continuous integration helps to deliver reliable updates quickly as the project grows (Google, n.d.; Moreira, 2020; Codemagic, 2021; TechBeacon, n.d.; Farheen, 2016).

### I. Install Android Studio & SDK
1. Download & Install Android Studio
2. Launch & accept default settings
3. Confirm the emulator and platform are installed

### II. Emulator
1. Android Studio -> Device Manager -> Create device
2. Choose Pixel 7
()

### III. Create a Project
1. New Project -> Empty Activity
2. Name: RootCellar Language: Java -> Finish
3. Wait for Gradle sync
()

### IV. Run Emulator
1. Run -> select AVD
2. Verify the starter app launches
()

### V. View Lifecycle logs
1. Open Logcat
2. Trigger lifecycle events by pressing Home, Back, and Overview on the emulator
()

References
- Codemagic. (2021). What is CI and how to set up your CI pipeline. https://blog.codemagic.io/what-is-ci-and-how-to-setup-your-ci-pipeline/
- Farheen, S. (2016). Android application development: Things to consider. YourStory. https://yourstory.com/mystory/f1b102c527-android-application-de
- Google. (n.d.). Continuous integration. Android Developers. https://developer.android.com/studio/projects/continuous-integration
- Moreira, L. (2020). 3 CI options for Android projects. Dev.to. https://dev.to/levimoreira/3-ci-options-for-android-projects-ohf
- TechBeacon. (n.d.). 5 steps to building a cloud-ready application architecture. https://techbeacon.com/enterprise-it/5-steps-building-cloud-ready-application-architecture