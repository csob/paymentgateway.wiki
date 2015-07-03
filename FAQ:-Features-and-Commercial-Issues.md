### Can we accept EUR payments?

Sure. Incoming payments will be settled to your EUR account, or converted to CZK. We will just need to know the way you prefer. 

### Which currencies are supported?

The payment gateway currently accepts payments in CZK, EUR, USD and GBP. 

### How do you ensure security of online payments?

Communication between the customers and the gateway is secured using the standard https connection. The integration interface with merchants requires use of encryption keys that sign the messages transmitted in both directions. The payment gateway is therefore sure, that it communicates with the merchant (and not some middlemen attacker) and the merchant can verify the authenticity of bank's messages. 
The transactions itself support the state of the art 3D-Secure technology developed by Visa and MasterCard to authenticate the cardholder. 

### What is 3D-Secure?

3D-Secure is a security technology developed by Visa and MasterCard. All sensitive cardholder data is processed outside the shop and (if supported by the issuer) the customer needs to authenticate the transaction (e.g. using a one-time code send in a text message to customer's phone). The technology is also known as MasterCard SecureCode and Verified by Visa.  

### How can we manage the transactions? 

All transactions from the payment gateway as well as payment terminals can be managed in the [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) system (please check your contract if you are searching for the access credentials).

### We shipped only a part of the original order to the customer. How do we refund the money?

Please log into the [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) system, find the original transaction and request a partial refund of the transaction. 

### Do I need ČSOB account to accept online payments?

Yes, one of the conditions for online card acceptance is settlement of the transactions to an account held with ČSOB. We will be happy to offer you one in our advantageous bundles for online merchants. 


### Do you provide the payment gateway for smartphones and tablets?

Of course. You do not need to change anything on your side, the payment gateway detects the customer's device and adapts automatically. 

### When will you settle the funds to our bank account?

Payments from customers paying with cards issued in the Czech republic are usually settled within the next business day. 

### Will I need to change the technical implementation when you roll-out new features in the future?

We will provide new versions of the merchant eAPI and keep the existing eAPI 1.0 working for you. If you decide you want to switch to a new version in order to use the new features, you can plan your development project and its timing in advance. As the new features come on board, we will however discontinue the very old eAPI versions in the long run. This is by all means a matter of years and you will always have a lot of time for migration. 

### How can we import the transaction information to our accounting system?

Sure. The majority of czech accounting systems supports the format in which we provide transaction statements. 

### Can we pre-authorize the transaction and debit the funds from customer's account only when we ship the goods?

Yes. You can flag each individual transactions to automatically transfer the money at the end of the day or later. If you choose to transfer the money later, you need to complete the transaction within 7 days. You can complete the transaction manually in the POS Merchant system, or using the eAPI from your shop backend. 

### The customer complains that she/he can not pay online on your gateway. What could be the issue?

Based on our experience and data, the customers use very often cards which are blocked for internet payments. In such a case, the customer needs to contact her/his issuing bank and activate internet payments. 
