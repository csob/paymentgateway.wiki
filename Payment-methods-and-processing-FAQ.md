### Can we accept EUR payments?

Sure. Incoming payments will be settled to your EUR account, or converted to CZK. We will just need to know the way you prefer. Currencies and accounts are defined in the contract. If you need to make any changes to your account or service setup, please contact akceptacekaret@csob.cz.

### Which currencies are supported?

The payment gateway currently accepts payments in CZK, EUR, USD, GBP, HUF, PLN, RON, NOK and SEK.
Currencies and accounts are defined in the contract. If you need to make any changes to your account or service setup, please contact akceptacekaret@csob.cz.

### How do you ensure security of online payments?

Communication between the customers and the gateway is secured using the standard https connection. The integration interface with merchants requires the use of encryption keys that sign the messages transmitted in both directions. The payment gateway is therefore sure that it communicates with the merchant (and not some middleman attacker) and the merchant can verify the authenticity of the bank's messages. 
The transactions itself support the state of the art 3D Secure technology developed by Visa and Mastercard to authenticate the cardholder. 

### What is 3D-Secure?

3D-Secure is [authentication](Payment-Authentication) technology for card payments that complies with the [PSD2](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32015L2366&from=EN) directive of the European Union.

It is a security technology developed by Visa and Mastercard. All sensitive cardholder data is processed outside the shop and (if supported by the issuer) the customer needs to authenticate the transaction (e.g. using a one-time code sent in a text message to the customer's phone). The technology is also known as Mastercard SecureCode and Verified by Visa.

### How can we manage the transactions? 

All transactions from the payment gateway as well as payment terminals can be managed in the [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) system (please check your contract if you are searching for the access credentials).

### We shipped only a part of the original order to the customer. How do we refund the money?
Please use the [`payment/refund`](Basic-Methods#payment-refund-operation) API operation to initiate a partial refund. Alternatively, you can log into the [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) system, find the original transaction and request a partial refund of the transaction. 

### Do I need ČSOB account to accept online payments?

Yes, one of the conditions for online card acceptance is settlement of the transactions to an account held with ČSOB. We will be happy to offer you one in our advantageous bundles for online merchants. 

### Do you provide the payment gateway for smartphones and tablets?

Of course. You do not need to change anything on your side, the payment gateway detects the customer's device and adapts automatically. 

### When will you settle the funds to our bank account?

Payments from customers paying with cards issued in the Czech republic are usually settled within the next business day. 

### Will I need to change the technical implementation when you roll-out new features in the future?

As the API of the payment gateway evolves, you do not need to immediately upgrade to the new version. However, in the longer term, some services will be closed (such as the ESR reporting, that is not available on the version 1.9 anymore). You will be informed in advance about the need to upgrade your integration in such cases.  

### How can we import the transaction information to our accounting system?

Sure. The majority of czech accounting systems supports the format in which we provide transaction statements. 

### Can we pre-authorize the transaction and debit the funds from the customer's account only when we ship the goods?

Yes. You can flag each individual transaction to automatically transfer the money at the end of the day or later. If you choose to transfer the money later, you need to complete the transaction within 7 days. You can complete the transaction manually in the [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) system, or using the eAPI from your shop backend.

### ČSOB payment button transaction is paid by the customer, the ČSOB POS Merchant shows the transaction as “authorized”, but my e-shop system says the transaction is declined.

Payment button transactions have one specific of the lifecycle - the authorized transaction immediately transitions to state 8. Your e-shop system may evaluate only states 4 and 7 as “paid”. Therefore a small adjustment of the integration is necessary.

### The customer complains that she/he can not pay online on your gateway. What could be the issue?

Based on our experience and data, the customers very often use cards which are blocked for internet payments. In such a case, the customer needs to contact her/his issuing bank and activate internet payments.

### Can I accept cards also in my store or pickup location?

Yes, of course. We will be happy to offer you a payment terminal as an add-on to the payment gateway. Transactions made on the payment gateway as well as on the terminals can be conveniently managed in the [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) system (user name is found in the contract with the bank).

### What is the minimum amount for an authorization payment?

We recommend an amount higher than 0.41 CZK (or equivalent in other currency, for example 0,017 EUR).