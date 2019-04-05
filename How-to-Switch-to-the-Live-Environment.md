Before we activate the card acceptance on your e-shop, we need to make sure your integration is ok. When you finish your integration and test everything, you need to complete a few test cases listed here. 

## Communication test - echo (GET)

1. call the `echo` operation using the `GET` method
1. check the response code (200 OK)
1. check the signature of the response (using the key for the integration environment)
1. in the returned JSON response - check `resultCode` (0)

## Communication test - echo (POST)

1. call the `echo` operation using the `POST` method
1. check the response code (200 OK)
1. check the signature of the response (using the key for the integration environment)
1. in the returned JSON response - check `resultCode` (0)

## Successfuly authorized payment

1. perform the payment initialization (`payment/init`) and the subsequent redirect to the payment gateway (`payment/process`)
1. use the test card # 4154610001000209, expiry 11/20 and CVC 100. Submit the payment. This will result in a successful payment authorization and redirect back to the e-shop. Check that you returned to the shop on the desired page. 
1. check the response code (200 OK)
1. check the signature of the response (using the key for the integration environment)
1. in the returned JSON response - check `resultCode` (0),`paymentStatus` (4 or 7 depending on `closePayment` settings for the transaction)

## Payment cancelled by the customer

1. perform the payment initialization (`payment/init`) and the subsequent redirect to the payment gateway (`payment/process`)
1. click the"Cancel payment and return to the shop" button 
1. check the response code (200 OK)
1. check the signature of the response (using the key for the integration environment)
1. in the returned JSON response - check `resultCode` (0), `paymentStatus` (3)

## Expired payment (timeout)

1. perform the payment initialization (`payment/init`) and the subsequent redirect to the payment gateway (`payment/process`)
1. do NOT enter any card details, do NOT submit the payment and wait for 30 minutes for the automatic redirect back to the e-shop. You can alternatively close the window and call the `payment/status` after 30 or more minutes)
1. check the response code (200 OK)
1. check the signature of the response (using the key for the integration environment)
1. in the returned JSON response - check `resultCode` (130), `paymentStatus` (6)

## Payment reversal 

1. perform the payment initialization (`payment/init`) and the subsequent redirect to the payment gateway (`payment/process`)
1. use the test card # 5542860001000224, expiry 06/20 and CVC 100, submit the payment which will be authorized and you will be redirected to the shop
1. check the response code (200 OK)
1. check the signature of the response (using the key for the integration environment)
1. in the returned JSON response - check `resultCode` (0),`paymentStatus` (4 or 7 depending on `closePayment` settings for the transaction)
1. perform `payment/reverse` operation for the particular transaction you just did
1. check the response code (200 OK)
1. check the signature of the response (using the key for the integration environment)
1. in the returned JSON response - check `resultCode` (0), `paymentStatus` (5)

## Confirm the execution of all test cases and submit for review

As soon as you are done with all the scenarios, please confirm the completion in the [ČSOB POS Merchant](https://iposman.iplatebnibrana.csob.cz/posmerchant) system. This confirmation will submit your test cases for account readiness review. 