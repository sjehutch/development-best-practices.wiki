**Project Settings**

Code marketing and build versions are incremented appropriately
App entitlements are necessary and documented.
It’s clear which target to use for development and which for production.
Project files are arranged in a logical grouping. (E.g. image assets, model, view controllers, etc.)

**Build Settings:**

All build architectures are used.
Code has been built and analyzed on both 32 and 64 bit targets.
Production targets do not contain debug symbols (typically release configuration does not include them)

**Bundle**

Do not store private or proprietary data in the Bundle. It should be downloaded separately after installation using a credential and stored securely with data protection. The Bundle is not secure and can be copied to other devices or have data extracted from it.
Do not store credentials or api keys in the bundle. If API keys are needed, they should be compiled into the app.

**Settings Bundle / User Defaults**

Default or delivered NSUserDefaults are present and are correct are valid and actually work.
The Settings bundle is useful and makes sense to the user.
Confidential or proprietary data is **NEVER** stored in user defaults. There is not any data protection on user defaults.
Credentials should **NEVER** be stored in user defaults. There is not any data protection on user defaults.