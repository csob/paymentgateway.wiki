K zabezpečení a zajištění důvěryhodnosti komunikace mezi obchodníkem a bránou slouží podepisování volání (a odpovědí) pomocí klíčů, jejichž získání je popsané [v části věnované postupu integrace](Postup-integrace,-zabezpečení-pomocí-klíčů). 

[Podpisy volání obchodníkem](Podpis-požadavku-a-ověření-podpisu-odpovědi#request-signing) jsou povinné, [ověřování podpisů](Podpis-požadavku-a-ověření-podpisu-odpovědi#response-verification) odpovědí brány u obchodníka doporučujeme. 

Sestavení podpisu volání <a name="request-signing">&nbsp;</a>
---
Z dat odesílaných na server sestavíme `RETEZEC_ZPRAVY` tak, že jednotlivé datové položky seřadíme za sebe v pořadí, v jakém jsou ve specifikaci uvedeny. Pro oddělení jednotlivých položek se použije oddělovač „`|`“. Do výpočtu zahrneme všechny parametry odeslané v požadavku. Pokud tedy nebude některý nepovinný parametr použit, nebude ani ve výsledném řetězci. 

Pokud je položkou zprávy vnořený datový objekt, prostupuje se položkami tohoto objektu. V případě seznamu (např. položky items v inicializaci platby) se do výsledného řetězce vkládají položky ve stejném pořadí, v jakém jsou uvedeny ve zprávě. 

Čísla jsou reprezentována v ASCII podobě, znaky jsou zapisované ve své binární reprezentaci (nejsou povoleny entity `\uXXXX`).

Pro samotný výpočet podpisu se pak použije privátní klíč obchodníka
```
signature = BASE64_ENCODE(RSA_SIGN(RETEZEC_ZPRAVY))
```

V případě ověření podpisu na platební bráně u GET operací do podpisu vstupují hodnoty parametrů, které jsou „URL dekódovány“.

Pro podepisování je potřeba použít algoritmus založený na <!--<newV1.8>-->**SHA-256**. (Pozor, v předchozích verzích eAPI byl použit algoritmus SHA-1). <!-- </newV1.8>--> Například v Javě je potřeba použít při inicializaci třídy `java.security.Signature` algoritmus "SHA256withRSA", v PHP je potřeba použít "OPENSSL_ALGO_SHA256", což je defaultní algoritmus pro funkce `openssl_sign()` a `openssl_verify()`.

***Příklad sestavení podpisu pro požadavek posílaný pomocí metody POST:***

V operaci pro *založení platby* podepisujeme parametry následujícím způsobem:

```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.8/payment/init \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "orderNo":"5547",
  "dttm":"20140425131559",
  "payOperation":"payment",
  "payMethod":"card",
  "totalAmount":1789600,
  "currency":"CZK",
  "closePayment": true,
  "cart":[
    {
      "name": "Nákup: vasobchod.cz",
      "quantity": 1,
      "amount": 1789600,
      "description":"Lenovo ThinkPad Edge E540"
    },
    {
      "name": "Poštovné",
      "quantity": 1,
      "amount": 0,
      "description": "Doprava PPL"
    }
  ],
  "description":"Nákup na vasobchod.cz (Lenovo ThinkPad Edge E540, Doprava PPL)",
  "merchantData":"some-base64-encoded-merchant-data",
  "language":"CZ",
  "returnUrl":"https://vasobchod.cz/gateway-return",
  "returnMethod":"POST",
  "signature":"base64-encoded-signature-of-payment-request"
}'
```
```
RETEZEC_ZPRAVY = "012345|5547|20140425131559|payment|card|1789600|CZK|true|https://vasobchod.cz/gateway-return|POST|Nákup: vasobchod.cz|1|1789600|Lenovo ThinkPad Edge E540|Poštovné|1|0|Doprava PPL|Nákup na vasobchod.cz (Lenovo ThinkPad Edge E540, Doprava PPL)|some-base64-encoded-merchant-data|CZ"

signature = BASE64_ENCODE(RSA_SIGN(RETEZEC_ZPRAVY))
```
Jak je vidět, nepovinný parametr `customerId` není v požadavku vyplněn, není ani součástí hodnoty `RETEZEC_ZPRAVY`. Po hodnotě `merchantData` následuje hodnota parametru `language` -- bez nutnosti vkládat extra odddělovač `|` pro nevyplněný parametr. 

Při vytváření hodnoty `RETEZEC_ZPRAVY` nezáleží na pořadí položek v JSON požadavku, určující je pořadí parametrů uvedených v této specifikaci -- viz. příklad umístění parametrů `returnUrl` a `returnMethod`.


***Příklad sestavení podpisu pro požadavek posílaný pomocí metody PUT:***

V operaci pro *zařazení transakce do zúčtování* podepisujeme parametry `merchantId`, `payId` a `dttm` následujícím způsobem:
```
curl -v –X PUT https://api.platebnibrana.csob.cz/api/v1.8/payment/close \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "signature":"base64-encoded-request-signature",
}'
```
```
RETEZEC_ZPRAVY = "012345|d165e3c4b624fBD|20140425131559"
signature = BASE64_ENCODE(RSA_SIGN(RETEZEC_ZPRAVY))
```


***Příklad sestavení podpisu pro požadavek posílaný pomocí metody GET:***

V operaci pro *zjištění informací o uloženém zákazníkovi* podepisujeme parametry `merchantId`, `customerId` a `dttm` následujícím způsobem:

Přenášené parametry musí být „URL enkódovány“.
```
curl -v –X GET https://api.platebnibrana.csob.cz/api/v1.8/customer/info/012345/cust123%40mail.com/20140425131559/url-encoded-signature
```
```
RETEZEC_ZPRAVY = "012345|cust123@mail.com|20140425131559"
signature = BASE64_ENCODE(RSA_SIGN(RETEZEC_ZPRAVY))
```



Postup ověření podpisu odpovědi <a name="response-verification">&nbsp;</a>
---
Podobně jako u vytvoření podpisu požadavku se pro ověření podpisu odpovědi z jednotlivých položek odpovědi vytvoří `RETEZEC_ZPRAVY` a pro ověření podpisu se použije veřejný klíč platební brány. Ten lze [stáhnout zde z Gitu](https://github.com/csob/paymentgateway/tree/master/keys).

Pro následující odpověď pro založení platby pomocí `payment/init`
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "signature":"base64-encoded-response-signature"
 }
```
bude řetězec pro ověření podpisu následující:

```
RETEZEC_ZPRAVY = "d165e3c4b624fBD|20140425131559|0|OK|1"
```

U transakcí ve stavu `4` nebo `7` (odpověď u operací `payment/status`, `payment/close` apod.) se posílá i autorizační kód, který je také součástí podpisu:
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 4,
  "authCode": "qwFDF32",
  "signature":"base64-encoded-response-signature"
 }
```
řetězec pro ověření podpisu bude následující:
```
RETEZEC_ZPRAVY = "d165e3c4b624fBD|20140425131559|0|OK|4|qwFDF32"
```

Při přesměrování z platební brány zpět na e-shop je součástí odpovědi i parametr `merchantData` (pokud byl předán v rámci operace `payment/init`) ...
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 7,
  "authCode": "qwFDF32",
  "merchantData": "base64-encoded-merchant-data",
  "signature":"base64-encoded-response-signature"
 }
```
řetězec pro ověření podpisu bude následující:
```
RETEZEC_ZPRAVY = "d165e3c4b624fBD|20140425131559|0|OK|7|qwFDF32|base64-encoded-merchant-data"
```
Poznámka: obecně platí, že parametry `paymentStatus`, `authCode` a `merchantData` se přidávají do řetězce pro ověření podpisu, jen pokud jsou vyplněné (např. pro transakci ve stavu `3` nebude vyplněn `authCode`, ale bude vyplněn parametr `merchantData`, výsledný řetězec pak bude ve formátu `payId|dttm|resultCode|resultMessage|paymentStatus|merchantData`).