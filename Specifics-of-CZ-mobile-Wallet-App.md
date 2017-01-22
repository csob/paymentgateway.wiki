Mobile Wallet MasterPass by MasterCard (previously InCard MasterPass) is the most frequently used wallet in the Czech Republic. The app is used both for payments in desktop browser (by scanning the QR code shown in the MasterPass checkout) and on mobile, both in browser and in-app. Mobile MasterPass checkout is able to open the MasterPass by MasterCard app (using the wallet's URL scheme) and pass the payment details to app for authorisation. 

No extra steps need to be taken when implementing our payment gateway to a mobile version of your e-shop. The payment gateway, MasterPass checkout as well as the invoke of the MasterPass by MasterCard app will work in your customer's mobile browser without limitations. 

However, given some limitations of iOS and Android, you need to be more careful when implementing the payment gateway in your mobile app. Developer of the MasterPass by MasterCard app strongly recommends to use external browser (not web view) to open the payment process. This solution works well on both Android and iOS, including iOS 10. Should you still want to use web view (which is not recommended by the developer of the MasterPass by MasterCard app), you need to take some precautions in order to make the payment work on Android and iOS 10+:

**Android** - implement overrideURLLoading e.g. based on this [tutorial](http://stackoverflow.com/questions/3583264/support-for-other-protocols-in-android-webview) (external link).

**iOS** - starting with iOS 10, you will need to "whitelist" the URL schemes your app is allowed call from a webview. For the CZ MasterPass by MasterCard wallet, please add the following to plist.info of your app:

```
<key>LSApplicationQueriesSchemes</key>
<array>
<string>cz.csob.mcmobile.era://payment</string>
</array>
```

In case these measures on both Android and iOS are not implemented correctly, customers will not be able to pay with the CZ MasterPass by MasterCard app. The button that is supposed to invoke the app will not work. So in case there is no action after you press the "launch app" button, please check your implementation.