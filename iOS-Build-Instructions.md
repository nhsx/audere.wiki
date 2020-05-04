# How to start building the app for iOS


* Install cocoapods if you don't have it already  
`$ sudo gem install cocoapods`
* Do whatever you need to do to get node v10+ set up, e.g.:  
`$ nvm use 10`
* Run `yarn install` from `FluStudy_us`
* Run `pod install` from `FluStudy_us/ios`
  * If this spews some errors about missing dependencies (missing compatible versions of Folly, etc), you might want to try `pod repo update` followed by another `pod install` attempt.
* Download the `GoogleService-Info.plist` file
  * Go to https://console.firebase.google.com/project/lateral-flow-test-staging/settings/general/ios:org.auderenow.lateralflow
  * Scroll down and find the button on the right that says "GoogleService-Info.plist"
  * Download this file and put it in `FluStudy_us/ios/fluathome/`
* Run `yarn start` from `FluStudy_us/`
* Open `FluStudy_us/ios/fluathome.xcworkspace` in Xcode
* Select the fluathome Debug scheme, hit the play button to build and run the app


***

# Customization

* Most of the content in the app can be easily customized by editing `FluStudy_us/src/resources/ScreenConfig.ts` and `FluStudy_us/src/i18n/locales/en.json`