### Stručný přehled metod pro MasterPass (mpass@shop)

|Metoda| Popis
|---|---
|[masterpass/init](Metody-pro-MasterPass#masterpass-init-operation)|založení MasterPass transakce pro mpass@shop
|[masterpass/basic/checkout](Metody-pro-MasterPass#masterpass-basic-checkout-operation)|získání parametrů pro volání MasterPass wallet pro scénář `basic`
|[masterpass/basic/finish](Metody-pro-MasterPass#masterpass-basic-finish-operation)|dokončení checkoutu a spuštění autorizace platby pro scénář `basic`
|[masterpass/standard/checkout](Metody-pro-MasterPass#masterpass-standard-checkout-operation)|získání parametrů pro volání MasterPass wallet pro scénář `standard`
|[masterpass/standard/extract](Metody-pro-MasterPass#masterpass-standard-extract-operation)|dokončení checkoutu, získání potřebných parametrů pro dopočítání ceny pro scénář `standard`
|[masterpass/standard/finish](Metody-pro-MasterPass#masterpass-standard-finish-operation)|spuštění autorizace platby s dopočítanou finální cenou pro scénář `standard`

**Tučně** uvedené parametry jsou pro volání povinné.

--------
### <i class="icon-refresh"></i>Metoda `masterpass/init` <a name="masterpass-init-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.8/masterpass/init```

------

Založení MasterPass platby (mpass@shop)

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou.
|**orderNo**	|*String*|Referenční číslo objednávky využívané pro párování plateb, které bude uvedeno také na výpisu z banky. Numerická hodnota, maximální délka je 10 číslic.
|**dttm**|String|Datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS.
|**clientIp**|String|IP adresa zákazníka (jeho browseru) přistupujícího na e-shop obchodníka, formát ipv4 nebo ipv6.
|**totalAmount**|*Number*|Celková cena v setinách základní měny.
|**currency**	|*String*|Kód měny. Povolené hodnoty: `CZK`, `EUR`, `USD`, `GBP`, `HUF`, `PLN`, `HRK`, `RON`, `NOK`, `SEK`.
|**closePayment**|*Boolean*|Indikuje, zda má být platba automaticky zahrnuta do uzávěrky a proplacena. Povolené hodnoty: `true` / `false`.
|merchantData	|*String*|Libovolná pomocná data, která budou vrácena ve zpětném redirectu z platební brány na stránku obchodníka. Mohou sloužit např. pro udržení kontinuity procesu na e-shopu, musí být kódována v BASE64. Maximální délka po zakódování je 255 znaků.
|ttlSec	|*Number*|Nastavení životnosti transakce v sekundách, min. povolená hodnota 300, max. povolená hodnota 1800 (5-30 min).
|**signature**	|*String*|Podpis požadavku, kódováno v BASE64.

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "orderNo":"5547",
  "dttm":"20140425131559",
  "clientIp":"192.0.2.2",
  "totalAmount":1789600,
  "currency":"CZK",
  "closePayment": true,
  "merchantData":"some-base64-encoded-merchant-data",
  "signature":"base64-encoded-signature-of-payment-request"
}
```

#### Návratové hodnoty <a name="masterpass-init-return-values">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|jednoznačné ID platby (přidělené platební bránou, obsahuje 15-znakový řetězec)
|**dttm**|*String*|datum a čas odpovědi ve formátu YYYYMMDDHHMMSS
|**resultCode**|*Number*|výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code)
|**resultMessage**|*String*|textový popis výsledku operace
|paymentStatus|*Number*|stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle)
|**signature**|*String*|podpis odpovědi, kódováno v BASE64

------

***Příklad návratových hodnot pro masterpass/init -- úspěšně založená transakce:***
```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "signature":"base64-encoded-response-signature"
 }
```

***Příklad návratových hodnot pro masterpass/init -- chybně založená transakce:***
```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 100,
  "resultMessage":"Missing parameter 'totalAmount'",
  "paymentStatus": 6,
  "signature":"base64-encoded-response-signature"
 }
```


--------
### <i class="icon-refresh"></i>Metoda `masterpass/basic/checkout` <a name="masterpass-basic-checkout-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.8/masterpass/basic/checkout```

------

Voláním operace je provedena inicializace masterpass session (získání request tokenu a inicializace masterpass košíku). Výsledkem jsou parametry pro javascriptové volání pro otevření lighboxu v e-shopu obchodníka.

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou
|**payId**		|*String*|jednoznačné ID platby (přidělené platební bránou v operaci masterpassinit)
|**dttm**		|*String*|datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS
|**callbackUrl**	|*String*|Callback URL, kterou masterpass wallet použije pro předání parametrů po zavření masterpass wallet, musí obsahovat platnou adresu e-shopu obchodníka včetně protokolu `http://` nebo `https://`
|**signature**	|*String*|podpis požadavku, kódováno v BASE64

------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "callbackUrl":"https://www.vasobchod.cz/masterpass/callback",
  "dttm":"20140425131559",
  "signature":"base64-encoded-request-signature"
}
```

#### Návratové hodnoty <a name="masterpass-basic-checkout-return-values">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|jednoznačné ID platby (přidělené platební bránou v operaci init, obsahuje 15-znakový řetězec)
|**dttm**|*String*|datum a čas odpovědi ve formátu YYYYMMDDHHMMSS
|**resultCode**|*Number*|výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code)
|**resultMessage**|*String*|textový popis výsledku operace
|paymentStatus|*Number*|stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle), vyplněno v případě, že `resultCode` je `0`
|lightboxParams|*Object*|potřebné parametry pro volání lightboxu pro následné zobrazení MasterPass wallet v e-shopu obchodníka, vyplněno v případě, že `resultCode` je `0`
|**signature**|*String*|podpis odpovědi, kódováno v BASE64

Popis parametrů objektu `lightboxParams`, datový typ všech parametrů je záměrně String (obchodník pouze dané hodnoty vezme a v nezměněné podobě je vyplní do js volání `MasterPass.client.checkout`, viz dále).

| Položka | Typ | Popis
|---|---|---
|**requestToken**|*String*|Session ID pro MasterPass wallet
|**callbackUrl**|*String*|Callback URL obchodníka předaná v parametrech požadavku
|**merchantCheckoutId**|*String*|identifikace obchodníka registrovaného v MasterPass
|**allowedCardTypes**|*String*|povolené typy karet, které se zákazníkovi zobrazí v MasterPass wallet, vyplněno platební bránou v souladu s nastavením obchodníka
|**suppressShippingAddressEnable**|*String*|povolení/zakázání výběru adresy v MasterPass wallet; pro scénář `basic` (pouze platba) bude vždy vyplněno na hodnotu `true` (= výběr adresy je zakázán)
|**loyaltyEnabled**|*String*|povolení/zakázání výběru věrnostního programu wallet; pro scénář `basic` (pouze platba) bude vždy vyplněno na hodnotu `false` (= výběr věrnostního programu je zakázán)
|**version**|*String*|verze použitého MasterPass wallet
|**shippingLocationProfile**|*String*|nastavení restrikce při výběru dodací adresy

------


***Příklad návratových hodnot pro masterpass/basic/checkout -- úspěšně provedená inicializace MasterPass wallet:***
```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "lightboxParams": {
    "requestToken": "6a79bf9e320a0460d08aee7ad154f7dab4e19503",
    "callbackUrl": "https://www.vasobchod.cz/masterpass/callback",
    "merchantCheckoutId": "a4a6w4vzajswviqy5oeu11irc2e3yb51ws",
    "allowedCardTypes": "master,visa",
    "suppressShippingAddressEnable": "true",
    "loyaltyEnabled": "false",
    "version": "v6",
    "shippingLocationProfile": "SP-0001"
  },
  "signature":"base64-encoded-response-signature"
 }
```

#### Ukázka volání MasterPass.client.checkout

Parametry získané ve volání `masterpass/basic/checkout` vyplní obchodník do javascriptového volání.

```
MasterPass.client.checkout({
  "requestToken":"6a79bf9e320a0460d08aee7ad154f7dab4e19503",
  "callbackUrl":"https://www.vasobchod.cz/masterpass/callback",
  "failureCallback": mpassCallback,
  "cancelCallback": mpassCallback,
  "successCallback": mpassCallback,
  "merchantCheckoutId":"a4a6w4vzajswviqy5oeu11irc2e3yb51ws",
  "allowedCardTypes":"master,visa",
  "suppressShippingAddressEnable": "true",
  "loyaltyEnabled" : "false",
  "version":"v6",
  "shippingLocationProfile":"SP-0001"
});
```

--------
### <i class="icon-refresh"></i>Metoda `masterpass/basic/finish` <a name="masterpass-basic-finish-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.8/masterpass/basic/finish```

------

Voláním operace předává obchodník callback parametry z MasterPass na platební bránu. Po kontrole a validaci parametrů je provedeno na platební bráně následné vytažení parametrů potřebných pro autorizaci a její spuštění. Získání výsledku autorizace provádí obchodník již standardně pomocí existující operace `payment/status`.

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou
|**payId**		|*String*|jednoznačné ID platby (přidělené platební bránou v operaci init)
|**dttm**		|*String*|datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS
|**callbackParams**	|*Object*|struktura obsahující parametry předané z MasterPass wallet zpět obchodníkovi přes `callbackUrl`, detailnější popis viz dále
|**signature**	|*String*|podpis požadavku, kódováno v BASE64

Popis položek objektu `callbackParams`

| Položka | Typ | Popis
|---|---|---
|**mpstatus**	|*String*|Status checkoutu v MasterPass wallet, hodnota získaná z parametru `mpstatus` předaného z MasterPass obchodníkovi přes `callbackUrl`.
|oauthToken	|*String*|Verifikační token, hodnota získaná z parametru `oauth_token` předaného z MasterPass obchodníkovi přes `callbackUrl`.
|checkoutResourceUrl|*String*|URL pro získání dat z MasterPass wallet. Vyplněno v případě, že zákazník úspěšně dokončí výběr karty v MasterPass wallet, hodnota získaná z parametru `checkout_resource_url` předaného z MasterPass obchodníkovi přes `callbackUrl`.
|oauthVerifier	|*String*|Verifikační řetězec, který platební brána použije pro získání dat z MasterPass wallet. Vyplněno v případě, že zákazník úspěšně dokončí výběr karty v MasterPass wallet, hodnota získaná z parametru `oauth_verifier` předaného z MasterPass obchodníkovi přes `callbackUrl`.


------

***Příklad požadavku: (zákazník dokončil výběr karty v MasterPass wallet)***
```
{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "callbackParams": {
    "mpstatus":"success",
    "oauthToken": "6a79bf9e320a0460d08aee7ad154f7dab4e19503",
    "checkoutResourceUrl":"https://sandbox.api.mastercard.com/masterpass/v6/checkout/616764812",
    "oauthVerifier":"fc8f41bb76ed7d43ea6d714cb8fdefa606611a7d"
  },
  "signature":"base64-encoded-request-signature"
}
```

***Příklad požadavku: (zákazník nedokončil výběr, zavřel MasterPass wallet)***
```JSON
{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "callbackParams": {
    "mpstatus":"cancel"
  },
  "signature":"base64-encoded-request-signature"
}
```

#### Návratové hodnoty <a name="masterpass-basic-finish-return-values">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|jednoznačné ID platby (přidělené platební bránou v operaci init, obsahuje 15-znakový řetězec)
|**dttm**|*String*|datum a čas odpovědi ve formátu YYYYMMDDHHMMSS
|**resultCode**|*Number*|výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code)
|**resultMessage**|*String*|textový popis výsledku operace
|paymentStatus|*Number*|stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle), vyplněno v případě, že `resultCode` je `0`
|**signature**|*String*|podpis odpovědi, kódováno v BASE64

------

***Příklad návratových hodnot pro masterpass/basic/finish -- autorizace spuštěna, platba probíhá***
```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 2,
  "signature":"base64-encoded-response-signature"
 }
```


--------
### <i class="icon-refresh"></i>Metoda `masterpass/standard/checkout` <a name="masterpass-standard-checkout-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.8/masterpass/standard/checkout```

------

Voláním operace je provedena inicializace masterpass session (získání request tokenu a inicializace masterpass košíku). Výsledkem jsou parametry pro javascriptové volání pro otevření lighboxu v e-shopu obchodníka.

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou.
|**payId**		|*String*|Jednoznačné ID platby (přidělené platební bránou v operaci init).
|**dttm**		|*String*|Datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS.
|**callbackUrl**	|*String*|Callback URL, kterou masterpass wallet použije pro předání parametrů po zavření masterpass wallet, musí obsahovat platnou adresu e-shopu obchodníka včetně protokolu `http://` nebo `https://`.
|shippingLocationProfile|*String*|Volitelné nastavení restrikce při výběru dodací adresy. V případě, že parametr nebude vyplněn, nastavuje platební brána pro volání `MasterPass.client.checkout` defaultní hodnotu `SP-0001`.
|**signature**	|*String*|Podpis požadavku, kódováno v BASE64.


------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "callbackUrl":"https://www.vasobchod.cz/masterpass/callback",
  "dttm":"20140425131559",
  "signature":"base64-encoded-request-signature"
}
```

***Příklad požadavku včetně nastavení shippingLocationProfile:***

```JSON
{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "callbackUrl":"https://www.vasobchod.cz/masterpass/callback",
  "shippingLocationProfile":"CSOBCZ001",
  "dttm":"20140425131559",
  "signature":"base64-encoded-request-signature"
}
```

#### Návratové hodnoty <a name="masterpass-standard-checkout-return-values">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|jednoznačné ID platby (přidělené platební bránou v operaci init, obsahuje 15-znakový řetězec)
|**dttm**|*String*|datum a čas odpovědi ve formátu YYYYMMDDHHMMSS
|**resultCode**|*Number*|výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code)
|**resultMessage**|*String*|textový popis výsledku operace
|paymentStatus|*Number*|stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle), vyplněno v případě, že `resultCode` je `0`
|lightboxParams|*Object*|potřebné parametry pro volání lightboxu pro následné zobrazení MasterPass wallet v e-shopu obchodníka; vyplněno v případě, že `resultCode` je `0`
|**signature**|*String*|podpis odpovědi, kódováno v BASE64

Popis parametrů objektu `lightboxParams`, datový typ všech parametrů je záměrně String (obchodník pouze dané hodnoty vezme a v nezměněné podobě je vyplní do js volání `MasterPass.client.checkout`, viz dále)

| Položka | Typ | Popis
|---|---|---
|**requestToken**|*String*|Session ID pro MasterPass wallet.
|**callbackUrl**|*String*|Callback URL obchodníka předaná v parametrech požadavku.
|**merchantCheckoutId**|*String*|Identifikace obchodníka registrovaného v MasterPass.
|**allowedCardTypes**|*String*|Povolené typy karet, které se zákazníkovi zobrazí v MasterPass wallet. Vyplněno platební bránou v souladu s nastavením obchodníka.
|**suppressShippingAddressEnable**|*String*|Povolení/zakázání výběru adresy v MasterPass wallet. Pro scénář `standard` bude vždy vyplněno na hodnotu `false` (= výběr adresy je povolen).
|**loyaltyEnabled**|*String*|Povolení/zakázání výběru věrnostního programu wallet. Pro scénář `standard` bude vždy vyplněno na hodnotu `true` (= výběr věrnostního programu je povolen).
|**version**|*String*|Verze použitého MasterPass wallet.
|**shippingLocationProfile**|*String*|Nastavení restrikce při výběru dodací adresy.

------


***Příklad návratových hodnot pro masterpass/standard/checkout -- úspěšně provedená inicializace MasterPass wallet:***
```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "lightboxParams": {
    "requestToken": "6a79bf9e320a0460d08aee7ad154f7dab4e19503",
    "callbackUrl": "https://www.vasobchod.cz/masterpass/callback",
    "merchantCheckoutId": "a4a6w4vzajswviqy5oeu11irc2e3yb51ws",
    "allowedCardTypes": "master,visa",
    "suppressShippingAddressEnable": "false",
    "loyaltyEnabled": "true",
    "version": "v6",
    "shippingLocationProfile": "CSOBCZ001"
  },
  "signature":"base64-encoded-response-signature"
 }
```

#### Ukázka volání MasterPass.client.checkout

Parametry získané ve volání `masterpass/standard/checkout` vyplní obchodník do javascriptového volání.

```
MasterPass.client.checkout({
  "requestToken":"6a79bf9e320a0460d08aee7ad154f7dab4e19503",
  "callbackUrl":"https://www.vasobchod.cz/masterpass/callback",
  "failureCallback": mpassCallback,
  "cancelCallback": mpassCallback,
  "successCallback": mpassCallback,
  "merchantCheckoutId":"a4a6w4vzajswviqy5oeu11irc2e3yb51ws",
  "allowedCardTypes":"master,visa",
  "suppressShippingAddressEnable": "false",
  "loyaltyEnabled" : "true",
  "version":"v6",
  "shippingLocationProfile":"CSOBCZ001"
});
```

--------
### <i class="icon-refresh"></i>Metoda `masterpass/standard/extract` <a name="masterpass-standard-extract-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.8/masterpass/standard/extract```

------

Voláním operace předává obchodník callback parametry z MasterPass na platební bránu. Po kontrole a validaci parametrů je provedeno následné vytažení parametrů (karta, adresa, loyalty program) potřebných pro vypočtení finální ceny v e-shopu obchodníka a následné dokončení nákupu (spuštění autorizace na platební bráně). Citlivé údaje jako číslo karty jsou po vytažení z MasterPass uchovávány pouze na platební bráně, nejsou předávány obchodníkovi.

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou
|**payId**		|*String*|jednoznačné ID platby (přidělené platební bránou v operaci init)
|**dttm**		|*String*|datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS
|**callbackParams**	|*Object*|struktura obsahující parametry předané z MasterPass wallet zpět obchodníkovi přes `callbackUrl`; detailnější popis viz dále
|**signature**	|*String*|podpis požadavku, kódováno v BASE64

Popis položek objektu `callbackParams`

| Položka | Typ | Popis
|---|---|---
|**mpstatus**	|*String*|Status checkoutu v MasterPass wallet, hodnota získaná z parametru `mpstatus` předaného z MasterPass obchodníkovi přes `callbackUrl`.
|oauthToken	|*String*|Verifikační token, hodnota získaná z parametru `oauth_token` předaného z MasterPass obchodníkovi přes `callbackUrl`.
|checkoutResourceUrl|*String*|URL pro získání dat z MasterPass wallet. Vyplněno v případě, že zákazník úspěšně dokončí výběr karty v MasterPass wallet. Hodnota získaná z parametru `checkout_resource_url` předaného z MasterPass obchodníkovi přes `callbackUrl`.
|oauthVerifier	|*String*|Verifikační řetězec, který platební brána použije pro získání dat z MasterPass wallet. Vyplněno v případě, že zákazník úspěšně dokončí výběr karty v MasterPass wallet, hodnota získaná z parametru `oauth_verifier` předaného z MasterPass obchodníkovi přes `callbackUrl`.

------

***Příklad požadavku: (zákazník dokončil výběr karty a adresy v MasterPass wallet)***
```JSON
{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "callbackParams": {
    "mpstatus":"success",
    "oauthToken": "6a79bf9e320a0460d08aee7ad154f7dab4e19503",
    "checkoutResourceUrl":"https://sandbox.api.mastercard.com/masterpass/v6/checkout/616764812",
    "oauthVerifier":"fc8f41bb76ed7d43ea6d714cb8fdefa606611a7d"
  },
  "signature":"base64-encoded-request-signature"
}
```

***Příklad požadavku: (zákazník nedokončil výběr, zavřel MasterPass wallet)***
```JSON
{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "callbackParams": {
    "mpstatus":"cancel"
  },
  "signature":"base64-encoded-request-signature"
}
```

#### Návratové hodnoty <a name="masterpass-standard-extract-return-values">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|jednoznačné ID platby (přidělené platební bránou v operaci init, obsahuje 15-znakový řetězec)
|**dttm**|*String*|datum a čas odpovědi ve formátu YYYYMMDDHHMMSS
|**resultCode**|*Number*|výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code)
|**resultMessage**|*String*|textový popis výsledku operace
|paymentStatus|*Number*|stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle); vyplněno v případě, že `resultCode` je `0`
|**checkoutParams**|*Object*|parametry vyčtené z MasterPass wallet po úspěšném výběru karty, doručovací adresy a věrnostního programu; struktura je vyplněna v případě, že `resultCode` je `0`
|**signature**|*String*|podpis odpovědi, kódováno v BASE64

Struktura objektu `checkoutParams`

| Položka | Typ | Popis
|---|---|---
|**card**|*Object*|zákazníkem vybraná bankovní karta
|shippingAddress|*Object*|zákazníkem vybraná doručovací adresa
|contact|*Object*|informace o zákazníkovi
|rewardProgram|*Object*|zákazníkem vybraný věrnostní program

Struktura objektu `card`

| Položka | Typ | Popis
|---|---|---
|**maskedCln**|*String*|maskované číslo platební karty ve formátu `****XXXX`, kde `XXXX` jsou poslední 4 číslice z čísla platební karty
|**expiration**|*String*|expirace platební karty ve formátu `MM/YY`
|**billingAddress**|*Object*|zákazníkem vybraná fakturační adresa

Struktura objektu `billingAddress` obsahující údaje o fakturační adrese zákazníka

| Položka | Typ | Popis
|---|---|---
|**city**|*String*|fakturační adresa - město
|**country**|*String*|fakturační adresa - země
|countrySubdivision|*String*|fakturační adresa - region
|**line1**|*String*|fakturační adresa - první řádek adresy - obsahuje zpravidla ulici a číslo
|line2|*String*|fakturační adresa - druhý řádek adresy
|line3|*String*|fakturační adresa - třetí řádek adresy
|postalCode|*String*|fakturační adresa - poštovní směrovací kód

Struktura objektu `shippingAddress` obsahující údaje o doručovací adrese zákazníka spolu s kontaktními údaji

| Položka | Typ | Popis
|---|---|---
|**recipientName**|*String*|jméno a příjmení zákazníka
|**recipientPhoneNumber**|*String*|telefonní číslo zákazníka
|**city**|*String*|doručovací adresa - město
|**country**|*String*|doručovací adresa - země
|countrySubdivision|*String*|doručovací adresa - region
|**line1**|*String*|doručovací adresa - první řádek adresy - obsahuje zpravidla ulici a číslo
|line2|*String*|doručovací adresa - druhý řádek adresy
|line3|*String*|doručovací adresa - třetí řádek adresy
|postalCode|*String*|doručovací adresa - poštovní směrovací kód

Struktura objektu `contact`

| Položka | Typ | Popis
|---|---|---
|**firstName**|*String*|křestní jméno
|middleName|*String*|prostřední jméno
|**lastName**|*String*|příjmení
|**country**|*String*|stát
|**emailAddress**|*String*|e-mail
|**phoneNumber**|*String*|telefonní číslo

Struktura objektu `rewardProgram`

| Položka | Typ | Popis
|---|---|---
|**rewardNumber**|*String*|číslo věrnostní karty
|**rewardId**|*String*|identifikátor věrnostní karty
|**rewardName**|*String*|název věrnostního programu
|**expiration**|*String*|expirace věrnostní karty ve formátu `MM/YY`

------

***Příklad návratových hodnot pro masterpass/standard/extract***
```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "checkoutParams": {
    "card": {
      "maskedCln":"****4242",
      "expiration":"11/21",
      "billingAddress": {
        "city":"Praha 5",
        "country":"CZ",
        "line1":"Radlická 333",
        "postalCode":"15000"
      }
    },
    "shippingAddress": {
      "recipientName":"Jan Novák",
      "recipientPhoneNumber":"+420467007444",
      "city":"Pardubice",
      "country":"CZ",
      "line1":"Masarykovo náměstí 1458",
      "postalCode":"53002"
    }
  },
  "signature":"base64-encoded-response-signature"
 }
```


--------
### <i class="icon-refresh"></i>Metoda `masterpass/standard/finish` <a name="masterpass-standard-finish-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.8/masterpass/standard/finish```

------

Voláním operace předává obchodník platební bráně finální cenu pro autorizaci požadavku, platební brána spouští autorizaci. Získání výsledku autorizace provádí obchodník již standardně pomocí existující operace `payment/status`.

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou
|**payId**		|*String*|jednoznačné ID platby (přidělené platební bránou v operaci init)
|**dttm**		|*String*|datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS
|**oauthToken**		|*String*|verifikační token, hodnota získaná z parametru `oauth_token` předaného z MasterPass obchodníkovi přes `callbackUrl`; potřebné pro správné spárování jednotlivých MasterPass volání na straně platební brány
|**totalAmount**	|*Number*|celková cena v setinách základní měny; finální částka transakce vypočtená obchodníkem na základě parametrů získaných po checkoutu v MasterPass wallet (dodací adresa pro úpravu poštovného, věrnostní program pro aplikování slevy)
|**signature**	|*String*|podpis požadavku, kódováno v BASE64



------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "oauthToken":"6a79bf9e320a0460d08aee7ad154f7dab4e19503",
  "totalAmount":10500,
  "signature":"base64-encoded-request-signature"
}
```

:memo: platební brána neumožňuje změnit `currency`, ta zůstává stejná z `payment/init`

#### Návratové hodnoty <a name="masterpass-standard-finish-return-values">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|jednoznačné ID platby (přidělené platební bránou v operaci init, obsahuje 15-znakový řetězec)
|**dttm**|*String*|datum a čas odpovědi ve formátu YYYYMMDDHHMMSS
|**resultCode**|*Number*|výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code)
|**resultMessage**|*String*|textový popis výsledku operace
|paymentStatus|*Number*|stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle); vyplněno v případě, že `resultCode` je `0`
|**signature**|*String*|podpis odpovědi, kódováno v BASE64

------

***Příklad návratových hodnot pro masterpass/standard/finish -- autorizace spuštěna, platba probíhá***
```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 2,
  "signature":"base64-encoded-response-signature"
 }
```