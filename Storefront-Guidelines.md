For all Eno8 iOS/Android projects below steps should be followed before uploading the application to the App Store/Play Store :-

# General: 
* Decide on the branch that's going to hold the release candidate. 
* We have to ensure that we have valid login credentials for play store and app store. 
* Increment the version number of build, following the lines of its previous build. 
* Create a tag based on the release candidate version number.
* The Tag commit should have a detailed release note. 

# IOS:
* Ensure that the build is mapped to production provision file and has proper bundle identifier. 
* Ensure that we have set a valid org name. 
* Ensure that we have selected the appropriate minimum deployment target for IOS

# Android:
* Ensure that we have a valid production release keystore file and password. 
* Ensure that we have a valid production bundle identifier. 
* Ensure that we are generating a "release signed apk".
* Ensure that we cross checked the minimum and the maximum deployment target.