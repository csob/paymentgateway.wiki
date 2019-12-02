### Stručný přehled metod pro Apple Pay (applepay@shop)

|Metoda| Popis
|---|---
|[applepay/init](Metody-pro-Apple-Pay#applepay-init-operation)|založení Apple Pay transakce pro applepay@shop
|[applepay/start](Metody-pro-Apple-Pay#applepay-start-operation)|spuštění autorizace Apple Pay platby

**Tučně** uvedené parametry jsou pro volání povinné.

--------
### <i class="icon-refresh"></i>Metoda `applepay/init` <a name="applepay-init-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.8/applepay/init```

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou.
|**orderNo**	|*String*|Referenční číslo objednávky využívané pro párování plateb, které bude uvedeno také na výpisu z banky. Numerická hodnota, maximální délka je 10 číslic.
|**dttm**|String|Datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS.
|**clientIp**|String|IP adresa zákazníka (jeho browseru) přistupující na e-shop obchodníka, formát ipv4 nebo ipv6.
|**totalAmount**|*Number*|Celková cena v setinách základní měny. Tato hodnota bude zobrazena na platební bráně jako celková částka k zaplacení.
|**currency**	|*String*|Kód měny. Povolené hodnoty: `CZK`, `EUR`, `USD`, `GBP`, `HUF`, `PLN`, `HRK`, `RON`, `NOK`, `SEK`.
|**closePayment**|*Boolean*|Indikuje, zda má být platba automaticky zahrnuta do uzávěrky a proplacena. Povolené hodnoty: `true` / `false`.
|merchantData|String|Libovolná pomocná data, která předává obchodník na bránu, musí být kódována v BASE64. Maximální délka po zakódování je 255 znaků.
|ttlSec	|*Number*|Nastavení životnosti transakce, v sekundách, min. povolená hodnota 300, max. povolená hodnota 1800 (5-30 min).
|**signature**	|*String*|Podpis požadavku, kódováno v BASE64.

------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "orderNo":"51966",
  "dttm":"20190925131559",
  "clientIp":"192.0.2.2",
  "totalAmount":1789600,
  "currency":"CZK",
  "closePayment": true,
  "signature":"base64-encoded-signature-of-payment-request"
}
```


#### Návratové hodnoty <a name="applepay-init-return-values">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|jednoznačné ID platby (přidělené platební bránou v operaci init, obsahuje 15-znakový řetězec)
|**dttm**|*String*|datum a čas odpovědi ve formátu YYYYMMDDHHMMSS
|**resultCode**|*Number*|výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code)
|**resultMessage**|*String*|textový popis výsledku operace
|paymentStatus|*Number*|stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle), vyplněno v případě, že `resultCode` je `0`
|**signature**|*String*|podpis odpovědi, kódováno v BASE64

------

***Příklad návratových hodnot pro applepay/init -- úspěšně založená transakce:***
```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20190925131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "signature":"base64-encoded-response-signature"
 }
```

***Příklad návratových hodnot pro applepay/init -- chybně založená transakce:***
```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20190925131559",
  "resultCode": 100,
  "resultMessage":"Missing parameter 'totalAmount'",
  "paymentStatus": 6,
  "signature":"base64-encoded-response-signature"
 }
```

--------
### <i class="icon-refresh"></i>Metoda `applepay/start` <a name="applepay-start-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.8/applepay/start```

Operace nastartuje autorizaci Apple Pay platby.

| Položka | Typ | Popis
|---|---|---
|**merchantId**|*String*|ID obchodníka přiřazené platební bránou.
|**payId**|*String*|PayID získané při založení Apple Pay transakce pomocí operace `applepay/init`. 
|**payload**|*String*|Data ve formátu JSON přijatá obchodníkem z Apple Pay (atribut `paymentData` v přijatých [datech](Apple-Pay#implementace-endpointu-pro-posl%C3%A1n%C3%AD-autoriza%C4%8Dn%C3%ADho-po%C5%BEadavku) od Apple Pay). Obchodník kóduje jako BASE64 a následně předává v parametru `payload`.
|totalAmount|*Number*|Celková cena v setinách základní měny. Obchodník může nastavit celkovou cenu, tato hodnota bude poslána do autorizace na platební bráně jako finální celková částka k zaplacení. Pokud není nastavena, přebírá se totalAmount specifikovaný v rámci applepay/init.
|**dttm**|*String*|Datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS.
|**signature**	|*String*|Podpis požadavku, kódováno v BASE64.

Poznámka: nastavení `closePayment` (příznak, zda se platba zařadí do zúčtování) se přebírá z inicializace transakce.

------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "payId":"c165e8c4b624fBD",
  "payload":"eyJzaWduYXR1cmUiOiJNRVVDSUNq[…]UWRjdGhGV1hWaUNRSStzK0hkZXYz",
  "dttm":"20190925131559",
  "signature":"base64-encoded-request-signature"
}
```

#### Návratové hodnoty

Návratové hodnoty jsou shodné s definicí popsanou u operace [`applepay/init`](Metody-pro-Apple-Pay#applepay-init-return-values).

***Příklad návratových hodnot pro /applepay/start***
```JSON
{
  "payId":"c165e8c4b624fBD",
  "dttm":"20190925131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 2,
  "signature":"base64-encoded-response-signature"
 }
```

Pozn. Výsledek autorizace je potřeba zjistit následným voláním `payment/status`. Doporučená doba volání je 2-3 vteřiny po volání `applepay/start`, pokud je stav platby stále `2` (platba probíhá), doporučujeme periodicky volat každých 5 vteřin (celková doba autorizace závisí na zpracování požadavku v systémech VISA/MC a může být v nejhorším případě až 60 vteřin).