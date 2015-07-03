Users of the ČSOB GP Webpay gateway can choose from two migration scenarios. The scenario described here is the simple one, which does not require large development with most of the merchants, just parametrization. Please bear in mind that this Legacy API will not be further developed to support features we prepare. If your current implementation of GP Webpay interface requires significant rework to work with our new gateway, please do not invest in the old interface. Implement our new [eAPI.V1](https://github.com/csob/paymentgateway/wiki/eAPI-v1-(English-version)) right now. This new API will bring new features, coming as soon as September 2015 with the acceptance of v.me without the need to redirect your customers to the payment gateway. 

**If you are using the SOAP interface of the GP Webpay gateway to check transaction status, or manage the post-authorization transaction lifecycle, please implement the [eAPI.V1](https://github.com/csob/paymentgateway/wiki/eAPI-v1-(English-version)). The Legacy API (and the migration process described here) does not support the old SOAP calls.**

Migration from GP Webpay is easy. Please follow the next three steps:

### 1. Generate the new keys and enter them to your system

Change the public key of the payment gateway first. Download the new one here [from the GitHub repo](https://github.com/csob/paymentgateway/tree/master/eshop-integration/keys). 

Generate your own pair of keys on [https://platebnibrana.csob.cz/keygen/](https://platebnibrana.csob.cz/keygen/). Enter your technical contact e-mail address (you will find it in the contract). Enter the Merchant ID that you can see in the payment gateway list in the [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) system (when you migrate from GP Webpay, it always starts with M1E3CB, followed by 4 digits). The private key will be stored to your computer and the public key will be uploaded securely to the bank. Use the private key for your setup and confirm the public key on the [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) system, using the one-time key we sent to your technical contact e-mail address. 

### 2. Change the settings (endpoint) and merchant ID

Change your settings and call the gateway on `https://platebnibrana.csob.cz/pay/entry/merchant`

**Note:** the payment gateway supports `GET` requests as well as `POST` requests. When using the `POST` method, the resulting URL will be extended by additional parameters e.g. 

`https://platebnibrana.csob.cz/pay/entry/merchant?AMOUNT=12300&MERCHANTNUMBER=...`

When using the `POST` method, the parameters need to be "form-url-encoded". The chosen method depends on the actual chosen solution within your integration / plugin for GP Webpay.

**Now change the Merchant ID** and replace it with the ID you used to generate the keys.  nahraďte za ID, které jste používali již při generování klíčů (when you migrate from GP Webpay, it always starts with M1E3CB, followed by 4 digits). You will not be able to pay using the old ID. 

If all these parameters are available in the administrator UI of your shop solution, you are unlikely to need any development.

### 3. Upload your logo

Do systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) nahrajte logo, které se bude na nové platební bráně zobrazovat klientům. Celá platba tak pro ně bude důvěryhodnější a budou si jisti, že po přesměrování na platební bránu "jsou stále s vámi".

Pokud vlastní logo nenahrajete, bude brána při transakcích zobrazovat výchozí logo stylizující nákupní košík.

Please check the [[Merchant logo personalization](https://github.com/csob/paymentgateway/wiki/Merchant-logo-personalization) chapter for more details and guide. The logo is subject to approval, please upload it in advance. 

_And that's it. Please check that everything works and you are all set to use the new gateway. You might also want to check out the custom color scheme option [custom colour scheme option](https://github.com/csob/paymentgateway/wiki/Setting-the-colour-scheme). If you encounter problems, please check the [Technical questions](https://github.com/csob/paymentgateway/wiki/Technical-FAQ) or raise an issue here on GitHub._

_Please consider also implementation of our new [eAPI.V1](https://github.com/csob/paymentgateway/wiki/eAPI-v1-(English-version)), which will allow your to easily use new features that we plan to release in the upcoming months. _