### Stručný přehled

|Metoda| Popis
|---|---
|[button/init](Metody-pro-platební-tlačítko#button-init-operation)|založení platby pro platební tlačítko (pt@shop)

**Tučně** uvedené parametry jsou pro volání povinné.

--------
### <i class="icon-refresh"></i>Metoda `button/init` <a name="button-init-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.8/button/init```

Založí platbu platebním tlačítkem (pt@shop) a připraví parametry pro přesměrování uživatele z e-shopu na elektronické bankovnictví. Z elektronického bankovnictví je uživatel přesměrován zpět do e-shopu obchodníka přes platební bránu, která zobrazuje výsledek autorizace.

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou.
|**orderNo**	|*String*|Referenční číslo objednávky využívané pro párování plateb, které bude uvedeno také na výpisu z banky. Numerická hodnota, maximální délka je 10 číslic.
|**dttm**|String|Datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS.
|**clientIp**|String|IP adresa zákazníka (jeho prohlížeče) přistupujícího na e-shop obchodníka, formát ipv4 nebo ipv6.
|**totalAmount**|*Number*|Celková cena v setinách základní měny. Tato hodnota bude zobrazena na platební bráně jako celková částka k zaplacení.
|**currency**	|*String*|Kód měny. Povolené hodnoty: `CZK`.
|**returnUrl**	|*String*|URL adresa, na kterou bude klient přesměrován zpět do e-shopu. Maximální délka je 300 znaků.
|**returnMethod**	|*String*|Metoda návratu na URL adresu e-shopu. Povolené hodnoty `POST`, `GET`. Doporučená metoda je `POST`.
|**brand**	|*String*|Platební tlačítko, které zákazník zvolil, povolené hodnoty `csob`, `era`.
|merchantData	|*String*|Libovolná pomocná data, která budou vrácena ve zpětném redirectu z platební brány na stránku obchodníka. Mohou sloužit např. pro udržení kontinuity procesu na e-shopu, musí být kódována v BASE64. Maximální délka po zakódování je 255 znaků.
|**language**	|*String*|Preferovaná jazyková mutace, která se zobrazí zákazníkovi na platební bráně (platební brána je zobrazena při přechodu z elektronického bankovnictví zpět na e-shop, zobrazuje výsledek autorizace). Povolené hodnoty: `CZ`, `EN`, `DE`, `FR`, `HU`, `IT`, `JP`, `PL`, `PT`, `RO`, `RU`, `SK`, `ES`, `TR`, `VN`, `HR`, `SI`.
|**signature**	|*String*|Podpis požadavku, kódováno v BASE64.

------

***Příklad požadavku***
```JSON
{
  "merchantId":"012345",
  "orderNo":"11345325",
  "dttm":"20140425131559",
  "clientIp":"193.1.2.3",
  "totalAmount":1789600,
  "currency":"CZK",
  "returnUrl":"https://vasobchod.cz/gateway-return",
  "returnMethod":"POST",
  "brand":"csob",
  "merchantData":"some-base64-encoded-merchant-data",
  "language":"CZ",
  "signature":"base64-encoded-signature-of-payment-request"
}
```

#### Návratové hodnoty

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|jednoznačné ID platby (přidělené platební bránou v operaci init, obsahuje 15-znakový řetězec)
|**dttm**|*String*|datum a čas odpovědi ve formátu YYYYMMDDHHMMSS
|**resultCode**|*Number*|výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code)
|**resultMessage**|*String*|textový popis výsledku operace
|paymentStatus|*Number*|stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle), vyplněno v případě, že `resultCode` je `0`
|redirect|*Object*|struktura obsahující potřebné parametry pro přesměrování na elektronické bankovnictví
|**signature**|*String*|podpis odpovědi, kódováno v BASE64

---
>#### **redirect** - parametry pro přesměrování

| Položka | Typ | Popis
|---|---|---
|**method**|*String*|Typ HTTP metody, povolené hodnoty jsou `GET`, `POST`.
|**url**|*String*|URL pro přesměrování.
|params|*Map*|Vyplněno pouze v případě přesměrování pomocí `POST`, mapa obsahující key-value hodnoty, do řetězce pro ověření podpisu odpovědi se vkládají pouze "value" hodnoty (bez klíčů) v pořadí, v jakém přijdou v odpovědi.


***Příklad návratových hodnot***
```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus":1,
  "redirect": {
    "method":"GET",
    "url":"https://platebnibrana.csob.cz/pay/vasobchod.cz/2c72d818-9788-45a1-878a-9db2a706edc5/pt-detect/csob"
  },
  "signature":"base64-encoded-response-signature"
 }
```

Příklad řetězce pro ověření podpisu odpovědi:

```
d165e3c4b624fBD|20140425131559|0|OK|1|GET|https://platebnibrana.csob.cz/pay/vasobchod.cz/2c72d818-9788-45a1-878a-9db2a706edc5/pt-detect/csob
```
