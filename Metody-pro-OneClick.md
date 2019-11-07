### Stručný přehled

|metoda| popis
|---|---
|[oneclick/echo](Metody-pro-OneClick#oneclick-echo-operation)|Ověření stavu šablony pro platby na klik
|[oneclick/init](Metody-pro-OneClick#oneclick-init-operation)|Založení platby na klik na platební bráně
|[oneclick/start](Metody-pro-OneClick#oneclick-start-operation)|Operace nastartuje autorizaci platby na klik

**Tučně** uvedené parametry jsou pro volání povinné

--------
### <i class="icon-refresh"></i>Metoda `oneclick/echo` <a name="oneclick-echo-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.8/oneclick/echo```

Operace ověří stav šablony pro platby Na klik. Zjištění stavu šablony doporučujeme použít před nabídnutím platby Na klik v košíku, případně při zobrazení uložených karet v zákaznickém účtu ([více informací v obecném popisu funkce platby Na klik](Platba-na-klik#ověření-stavu-šablony-pro-platbu)). Pro ověření stavu šablony použijte tuto operaci, nevolejte stav prvotní (registrační) transakce.

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou
|**origPayId**		|*String*|payID *oneclick šablony*
|**dttm**		|*String*|Datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS
|**signature**	|*String*|Podpis požadavku, kódováno v BASE64

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "origPayId":"ef08b6e9f2234BC",
  "dttm":"20190925131559",
  "signature":"base64-encoded-request-signature"
}
```

#### Návratové hodnoty <a name="oneclick-echo-return-values">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**origPayId**|*String*|ID oneclick šablony (obsahuje 15ti znakový řetězec)
|**dttm**|*String*|Datum a čas odpovědi ve formátu YYYYMMDDHHMMSS
|**resultCode**|*Number*|Výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code)
|**resultMessage**|*String*|Textový popis výsledku operace
|**signature**|*String*|Podpis odpovědi, kódováno v BASE64


***Příklad návratových hodnot pro oneclick/echo - oneclick šablona je aktivní:***
```JSON
{
  "origPayId":"c165e8c4b624fBD",
  "dttm":"20190925131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "signature":"base64-encoded-response-signature"
 }
```


***Příklad návratových hodnot pro oneclick/echo - oneclick šablona nenalezena:***
```JSON
{
  "origPayId":"c165e8c4b624fBD",
  "dttm":"20190925131559",
  "resultCode": 700,
  "resultMessage":"Oneclick template not found",
  "signature":"base64-encoded-response-signature"
 }
```

Návratové hodnoty relevantní pro operaci `oneclick/echo` (kódy 700-740) jsou uvedeny [v číselníku návratových hodnot](Volání-rozhraní-eAPI#operation-return-code).

--------
### <i class="icon-refresh"></i>Metoda `oneclick/init` <a name="oneclick-init-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.8/oneclick/init```

Operace založí platbu na klik. Podmínkou je, že existuje autorizovaná platba (tzv. "šablona pro platbu"), která byla provedena na platební bráně standardním způsobem. 

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou.
|**origPayId**		|*String*|payID dříve vytvořené *šablony pro platbu*.
|**orderNo**		|*String*|Referenční číslo objednávky využívané pro párování plateb, které bude uvedeno také na výpisu z banky. Numerická hodnota, maximální délka 10 číslic. 
|**dttm**		|*String*|Datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS.
|**clientIp**		|*String*|IP adresa zákazníka (jeho prohlížeče) přistupujícího na e-shop obchodníka, formát ipv4 nebo ipv6.
|totalAmount		|*Number*|Celková cena v setinách základní měny. Pokud není vyplněno, přebírá se hodnota ze *šablony pro platbu*. Pokud je `totalAmount` vyplněn, musí být vyplněn také parametr `currency`.
|currency		|*String*|Kód měny. Povolené hodnoty: `CZK`, `EUR`, `USD`, `GBP`, `HUF`, `PLN`, `HRK`, `RON`, `NOK`, `SEK`. Pokud není vyplněno, přebírá se hodnota ze *šablony pro platbu*.  Pokud je `currency` vyplněn, musí být vyplněn také parametr `totalAmount`.
|merchantData|*String*|Libovolná pomocná data, která předává obchodník na bránu, musí být kódována v BASE64. Maximální délka po zakódování 255 znaků.
|**signature**	|*String*|Podpis požadavku, kódováno v BASE64.

Poznámka: z *šablony pro platbu* se přebírá nastavení `closePayment` (příznak, zda se platba zařadí do zúčtování).

------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "origPayId":"ef08b6e9f2234BC",
  "orderNo":"51966",
  "dttm":"20190925131559",
  "clientIp":"192.0.2.2",
  "signature":"base64-encoded-request-signature"
}
```

#### Návratové hodnoty <a name="oneclick-init-return-values">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|Jednoznačné ID platby (přidělené platební bránou v operaci init, obsahuje 15-znakový řetězec)
|**dttm**|*String*|Datum a čas odpovědi ve formátu YYYYMMDDHHMMSS
|**resultCode**|*Number*|Výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code)
|**resultMessage**|*String*|Textový popis výsledku operace
|paymentStatus|*Number*|Stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle), vyplněno v případě, že `resultCode` je `0`
|**signature**|*String*|Podpis odpovědi, kódováno v BASE64


***Příklad návratových hodnot pro oneclick/init -- úspěšně založená transakce:***
```JSON
{
  "payId":"c165e8c4b624fBD",
  "dttm":"20190925131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "signature":"base64-encoded-response-signature"
 }
```

***Příklad návratových hodnot pro oneclick/init -- zamítnutá transakce (nevalidní vstupní parametry):***
```JSON
{
  "payId":"c165e8c4b624fBD",
  "dttm":"20190925131559",
  "resultCode": 110,
  "resultMessage":"Invalid 'totalAmount' parameter, must be positive",
  "paymentStatus": 6,
  "signature":"base64-encoded-response-signature"
 }
```

--------
### <i class="icon-refresh"></i>Metoda `oneclick/start` <a name="oneclick-start-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.8/oneclick/start```

Operace nastartuje autorizaci platby Na klik.

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou
|**payId**		|*String*|payID *platby Na klik* vytvořené v předchozím kroku pomocí operace `oneclick/init` 
|**dttm**		|*String*|Datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS
|**signature**	|*String*|Podpis požadavku, kódováno v BASE64


Poznámka: z *šablony platbu* se přebírá nastavení `closePayment` (příznak, zda se platba zařadí do zúčtování).

------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "payId":"c165e8c4b624fBD",
  "dttm":"20190925131559",
  "signature":"base64-encoded-request-signature"
}
```

#### Návratové hodnoty <a name="oneclick-start-return-values">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|Jednoznačné ID platby (přidělené platební bránou v operaci init, obsahuje 15-znakový řetězec)
|**dttm**|*String*|Datum a čas odpovědi ve formátu YYYYMMDDHHMMSS
|**resultCode**|*Number*|Výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code)
|**resultMessage**|*String*|Textový popis výsledku operace
|paymentStatus|*Number*|Stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle), vyplněno v případě, že `resultCode` je `0`
|**signature**|*String*|Podpis odpovědi, kódováno v BASE64


***Příklad návratových hodnot pro oneclick/start***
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

Pozn. Výsledek autorizace je potřeba zjistit následným voláním `payment/status`. Doporučená doba volání je 2-3 vteřiny po volání `oneclick/start`, pokud je stav platby stále `2` (platba probíhá), doporučujeme periodicky volat v intervalu 5 vteřin (celková doba autorizace závisí na zpracování požadavku v systémech VISA/MC a může být v opravdu nejhorším případě až 60 vteřin).
