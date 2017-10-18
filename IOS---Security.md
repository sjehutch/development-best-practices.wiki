There is security guidance throughout this document; this section is a summary of key items and contains items that do not fit into other sections.

* iOS7 adds first unlock level of security by default, additional levels may be needed when working with sensitive data.
* The Keychain and only the keychain is used to store credentials and secret keys. No Exceptions.
* Data is **NEVER** written using NSFileProtectionNone.
* Secret/private/sensitive data is **NEVER** written to logs or the console.
* Do not store secret/private/sensitive data in the Bundle.  It should be downloaded separately after installation using a credential and stored securely with data protection.
* Do not store credentials or api keys in the bundle.  If API keys are needed, they should be compiled into the app.
* Confidential or proprietary data is **NEVER** stored in user defaults.  There is not any data protection on user defaults.  
* Credentials should NEVER be stored in user defaults. There is not any data protection on user defaults.
* Secret/private/sensitive data and credentials are **NEVER** included in code repository