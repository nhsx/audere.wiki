# How to start building the app for iOS


* Install cocoapods if you don't have it already  
`$ sudo gem install cocoapods`
* Do whatever you need to do to get node v10+ set up, e.g.:  
`$ nvm use 10`
* Run `yarn install` from `FluStudy_us`
* Run `pod install` from `FluStudy_us/ios`
  * If this spews some errors about missing dependencies (missing compatible versions of Folly, etc), you might want to try `pod repo update` followed by another `pod install` attempt.
* Create `FluStudy_us/ios/fluathome/GoogleService-Info.plist`
  * (@mathewsb to add more details here)
* Run `yarn start` from `FluStudy_us/`
* Open `FluStudy_us/ios/fluathome.xcworkspace` in Xcode
* Select the fluathome Debug scheme, hit the play button to build and run the app
