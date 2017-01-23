### Payment gateway
This is the main payment page shown after the redirect from your e-shop. The left side shows the merchant and purchase details. 

[[img/cz/features/brana-cz.png]]

***

### Stored cards
If you identify the customer in the transaction call and this particular customer has stored one or more cards in previous transactions, the gateway will show the cards. Cards are listed in the order (priority) corresponding to the usage frequency. Expired cards are not deleted, but shown in grey and the customer can change the card without losing the priority of the card. 

[[img/cz/features/ulozene-karty-cz.png]]

***

### Card brand and issuer recognition
As soon as the customer enters the first 6 digits, the gateway will show the brand (e.g. MasterCard) and the issue (if the issuer is known to the gateway). Should the customer enter a card brand which is not accepted (e.g. the particular merchant does not accept Diners Club), we will alert this customer already at this moment. 

[[img/cz/features/rozpoznani-vydavatele-cz.png]]

***

### Mistakes in card entry before authorization submit 
The gateway alerts the customer before sending the transaction to authorization and therefore saving her/him the time needed to repeat the transaction. Typical mistakes include typos in the card number. The gateway also does not allow for a past expiry date. CVC can not be validated before authorization. 

[[img/cz/features/in-line-chyba-cz.png]]

***

### Multiple attempts 
Declined payments happen. And you are likely to lose the client at that exact moment. Therefore we give the customer another attempt - to check the CVC, use another card (when the first attempt resulted in insufficient funds decline).

[[img/cz/features/blokovana-karta-cz.png]]

***

### Payment status information after transaction completion 
When the customer closes the browser window and reopens the gateway page from browsing history, or just refreshes the payment window at any time, the gateway will alway show the status of the transaction at that particular moment. When the transaction is alive, the customer is shown the main payment page or the processing window and can continue with the transaction. Should the transaction be already completed in any way (authorized or not), the gateway is within several next days able to show the result. 

:heavy_exclamation_mark:_**Please make sure you provide the bank with the right customer support contact information. It is very important in exactly this situation.**_ 

[[img/cz/features/jiz-zpracovana-platba-cz.png]]

***

### Colours and your own branding
The gateway can change colours and can match your branding. Youj will just need to define the colours of the selected elements. Please check the guide in the wiki - [Setting the colour scheme](https://github.com/csob/paymentgateway/wiki/Setting-the-colour-scheme).

[[img/cz/features/zmena-barevneho-schematu-cz.png]]