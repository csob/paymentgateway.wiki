### Stručný přehled

|Metoda|Popis
|---|---
|[payment/init](Základní-metody#payment-init-operation)|Založení platby na platební bráně.
|[payment/status](Základní-metody#payment-status-operation)|Zjištění stavu platby.
|[payment/process](Základní-metody#payment-process-operation)|Přesměrování na platební bránu po předchozí inicializaci platby.
|[payment/reverse](Základní-metody#payment-reverse-operation)|Operace reverzuje (zruší před odesláním do uzávěrky) již autorizovanou transakci.
|[payment/close](Základní-metody#payment-close-operation)|Operace zařadí autorizovanou nezaúčtovanou transakci do zúčtování.
|[payment/refund](Základní-metody#payment-refund-operation)|Operace zažádá o plný nebo částečný návrat prostředků nazpět plátci.
|[echo](Základní-metody#echo-operation)|Operace pro ověření dostupnosti platební brány, případně pro ověření podpisu zprávy pro snazší integraci.
|[echo/customer](Základní-metody#echo-customer-operation)|Operace pro zjištění informace o uloženém zákazníkovi.

**Tučně** uvedené parametry jsou pro volání povinné.

--------
### <i class="icon-refresh"></i>Metoda `payment/init` <a name="payment-init-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.8/payment/init```

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou.
|**orderNo**	|*String*|Referenční číslo objednávky využívané pro párování plateb, které bude uvedeno také na výpisu z banky. Numerická hodnota, maximální délka 10 číslic.
|**dttm**|String|Datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS.
|**payOperation**|*String*|Typ platební operace. Povolené hodnoty: `payment`, <!-- newV1.6 -->`oneclickPayment`<!-- /newV1.6 -->, <!-- newV1.8 -->`customPayment`<!-- /newV1.8 -->.
|**payMethod**	|*String*|Typ implicitní platební metody, která bude nabídnuta zákazníkovi. Povolené hodnoty:  `card`.
|**totalAmount**|*Number*|Celková cena v setinách základní měny. Tato hodnota bude zobrazena na platební bráně jako celková částka k zaplacení.
|**currency**	|*String*|Kód měny. Povolené hodnoty: `CZK`, `EUR`, `USD`, `GBP`, `HUF`, `PLN`, `HRK`, `RON`, `NOK`, `SEK`.
|**closePayment**|*Boolean*|Indikuje, zda má být platba automaticky zahrnuta do uzávěrky a proplacena. Povolené hodnoty: `true` / `false`.
|**returnUrl**	|*String*|URL adresa, na kterou bude klient přesměrován zpět do e-shopu po dokončení platby. Maximální délka 300 znaků. Specifikaci [návratových hodnot](Základní-metody#payment-init-return-values) najdete níže.
|**returnMethod**	|*String*|Metoda návratu na URL adresu e-shopu. Povolené hodnoty `POST`, `GET`. Doporučená metoda je `POST`.
|**cart**			|*Object*	|Seznam položek nákupu, který bude zobrazen na platební bráně. Obsahuje položky *Item*, popis položky [viz níže](Základní-metody#cart-items).
|merchantData	|*String*|Libovolná pomocná data, která budou vrácena ve zpětném redirectu z platební brány na stránku obchodníka. Mohou sloužit např. pro udržení kontinuity procesu na e-shopu, musí být kódována v BASE64. Maximální délka po zakódování 255 znaků.
|customerId		|*String*|Jednoznačné ID zákazníka, který přiděluje e-shop. Maximální délka 50 znaků. Používá se při uložení karty a jejím následném použití při další návštěvě tohoto e-shopu.
|**language**	|*String*|Preferovaná jazyková mutace, která se zobrazí zákazníkovi na platební bráně. <!-- newV1.6 -->Od verze 1.6 povinný parametr. Povolené hodnoty: `CZ`, `EN`, `DE`, `FR`, `HU`, `IT`, `JP`, `PL`, `PT`, `RO`, `RU`, `SK`, `ES`, `TR`, `VN`, `HR`, `SI`.<!-- /newV1.6 -->
|ttlSec	|*Number*|<!-- newV1.6 -->Nastavení životnosti transakce, v sekundách, min. povolená hodnota 300, max. povolená hodnota 1800 (5-30 min). Pokud je nastaven typ platby `payOperation` na hodnotu `customPayment`, tato životnost transakce `ttlSec` se ignoruje a zákazník je schopen dokončit platbu po celou dobu až 60 dní, nastavenou v parametru `customExpiry`.<!-- /newV1.6 -->
|logoVersion	|*Number*|<!-- newV1.6 -->Verze schváleného loga obchodníka, které se pro danou transakci zobrazí. Pokud se bude jednat o dosud neschválené logo, použije se aktivní logo obchodníka. Pokud není, použije se defaultní logo platební brány<!-- /newV1.6 -->.
|colorSchemeVersion	|*Number*|<!-- newV1.6 -->Verze schváleného barevného schématu obchodníka, které se pro danou transakci zobrazí. Pokud se bude jednat o dosud neschválené barevné schéma, zobrazí se aktivní barevné schéma obchodníka, pokud není, zobrazí se defaultní barevné schéma platební brány<!-- /newV1.6 -->.
|customExpiry	|*String*|<!-- newV1.8 -->Expirace platby na míru, formát YYYYMMDDHHMMSS (volitelný parametr, který je kontrolován pouze v případě, že `payOperation` je nastaven na hodnotu `customPayment`). Zadaná hodnota nesmí být v minulosti. Maximální povolená platnost platby na míru je 60 dní.<!-- /newV1.8 -->
|**signature**	|*String*|Podpis požadavku, kódováno v BASE64.

<!-- newV1.6 -->
> Upozornění: pokud je `payOperation` nastavena na `oneclickPayment` <!-- newV1.8 --> nebo na `customPayment`, <!-- /newV1.8 --> ignoruje se předávaný parametr `customerId`. Při zpracování *šablony pro platbu* tedy lze zadat v rozhraní platební brány pouze novou kartu, nelze platit dříve uloženou kartou. <!-- /newV1.6 --><!-- newV1.8 --> Podobně u platby na míru - nelze platit dříve uloženými kartami.<!-- /newV1.8 -->

**POZOR:** pořadí parametrů pro operaci `payment/init` je v eAPI 1.9 oproti verzi 1.8 změněno - parametr `cart` je ve verzi 1.9 umístěn před parametrem `returnUrl`. Při přechodu z v1.8 je proto potřeba upravit výpočet podpisu.

-----
>#### **item** - Položka košíku (objekt *cart*) <a name="cart-items">&nbsp;</a>
>Položky jsou uváděny po řádcích. Každý řádek košíku má název položky, počet ks, celkovou cenu za uvedený počet ks dané položky a nepovinný pomocný popis.

| Položka | Typ | Popis
|---|---|---
|**name**|*String*|název zboží, maximální délka 20 znaků
|**quantity**|*Number*|množství, musí být >=1, celé číslo
|**amount**|*Number*|celková cena za uvedené množství položek v setinách měny; měna bude automaticky převzata z položky *currency* celého požadavku
|description|*String*|popis položky košíku, maximální délka 40 znaků

***Pozn:** pokud je amount=0, zobrazení obsahu košíku na platební bráně uvádí text ZDARMA*

<!-- newV1.6 -->
**POZOR:** Od verze v1 musí být v košíku nejméně jedna (například "dobití kreditu") a nejvýše dvě položky, například "nákup na mujobchod" a "poštovné"). Omezení je dáno grafickou úpravou platební brány a v další verzi bude limit položek výrazně posunut.
<!-- /newV1.6 -->

------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "orderNo":"5547",
  "dttm":"20190925131559",
  "payOperation":"payment",
  "payMethod":"card",
  "totalAmount":1789600,
  "currency":"CZK",
  "closePayment": true,
  "returnUrl":"https://vasobchod.cz/gateway-return",
  "returnMethod":"POST",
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
  "merchantData":"some-base64-encoded-merchant-data",
  "language":"CZ",
  "signature":"base64-encoded-signature-of-payment-request"
}
```


#### Návratové hodnoty <a name="payment-init-return-values">&nbsp;</a>

eAPI vrací pro operace `payment/init`,  `payment/status`, `payment/close`, `payment/reverse` a `payment/refund` jednotnou sadu parametrů popisujících aktuální stav platebního požadavku, výsledek operace (kód a textový popis) a případně autorizační kód pro úspěšně autorizované požadavky. U jednotlivých volání funkcí jsou již uvedeny pouze příklady návratových hodnot s odkazem na tuto společnou definici.

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|Jednoznačné ID platby (přidělené platební bránou v operaci init, obsahuje 15-znakový řetězec).
|**dttm**|*String*|Datum a čas odpovědi ve formátu YYYYMMDDHHMMSS.
|**resultCode**|*Number*|Výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code).
|**resultMessage**|*String*|Textový popis výsledku operace.
|paymentStatus|*Number*|Stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle), vyplněno v případě, že `resultCode` je `0`.
|authCode|*String*|Autorizační kód platby. Vrací se pouze v případě, že platba je ve stavu *Platba potvrzena* (4) nebo ve stavu *Čekání na zúčtování* (7) nebo ve stavu *Zúčtováno* (8).
|customerCode|*String*|<!-- newV1.8 -->Kód platby na míru pro předání zákazníkovi. Vrací se pouze v opovědi na operaci `payment/init` pro `payOperation` nastavenou na `customPayment` a pouze v případě, že platba je ve stavu *Platba založena* (1)<!-- /newV1.8 -->.
|statusDetail|*String*|Detailní stav platby (tzv. mikrostav), obsahuje například důvod zamítnutí platby, možné hodnoty viz [číselník](Detailní-mikrostavy-transakcí), vyplněno v případě, že `resultCode` je `0`.
|**signature**|*String*|Podpis odpovědi, kódováno v BASE64.


------


***Příklad návratových hodnot pro payment/init -- úspěšně založená transakce:***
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

***Příklad návratových hodnot pro payment/init -- chybně založená transakce:***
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

<!-- newV1.8 -->
***Příklad návratových hodnot pro payment/init -- úspěšně založená transakce typu platba na míru:***
```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20190925131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "customerCode": "E61EC8",
  "signature":"base64-encoded-response-signature"
 }
```
<!-- /newV1.8 -->



----------


### <i class="icon-refresh"></i>Metoda `payment/process` <a name="payment-process-operation">&nbsp;</a>

Požadavek obsahuje položky přímo v URL adrese.

```GET https://api.platebnibrana.csob.cz/api/v1.8/payment/process/{merchantId}/{payId}/{dttm}/{signature}```

Přesměrování na platební bránu po předchozí inicializaci platby. Na rozdíl od ostatních operací eAPI (které se mohou odesílat pomocí jakéhokoli http klienta ze systému obchodníka a vrací návratové hodnoty ve formátu JSON) se v případě této operace musí GET požadavek odeslat z prohlížeče plátce, výsledkem je stránka platební brány.

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou
|**payId**		|*String*|jednoznačné ID platby (přidělené platební bránou v operaci init)
|**dttm**		|*String*|datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS
|**signature**	|*String*|podpis požadavku, kódováno v BASE64

<!-- newV1.8 -->
V případě *platby na míru* pro přechod na platební bránu nelze použít operaci `payment/process`, platební brána umožní dokončit transakci pouze přes adresu `https://platebnibrana.csob.cz/zaplat/{customerCode}` obsahující přidělený `customerCode`. Pro integrační prostředí platí adresa `https://iplatebnibrana.csob.cz/zaplat/{customerCode}`.
<!-- /newV1.8 -->


------

***Příklad volání:***
```
curl -v –X GET https://api.platebnibrana.csob.cz/api/v1.8/payment/process/012345/d165e3c4b624fBD/20190925131559/base64-encoded-request-signature
```
Server vrací přesměrování na stránku platební brány pro zobrazení výsledku zpracování požadavku ...
```
HTTP/1.1 303 See Other
Location: https://platebnibrana.csob.cz/pay/vasobchod.cz/6544-4564-sd65111-GF544DS/
```
V případě korektního zpracování se zobrazí stránka platební brány pro zadání potřebných údajů pro zaplacení, v případě chyby při zpracování (neplatné parametry, chybný podpis požadavku, platba neexistuje apod.) se zobrazí stránka platební brány s popisem chyby.

#### **Return URL** - návrat do e-shopu <a name="return-params">&nbsp;</a>
V tomto místě je vhodné upřesnit, jaké parametry bude obsahovat přesměrování z platební brány zpět na e-shop. 

Návratové hodnoty jsou shodné s definicí popsanou u operace [`payment/init`](Základní-metody#payment-init-return-values) doplněné o parametr merchantData. Jsou předány na návratovou adresu e-shopu (parametr `returnUrl` získaný v `payment/init`) a to přes prohlížeč plátce pomocí metody `POST` nebo `GET` (parametr `returnMethod`) .

<!-- newV1.6 -->
Poznámka: e-shop musí od v1.5 podporovat zpracování návratovych hodnot pomocí metody `GET` i `POST` (platební brána provádí redirect podle parametru `returnMethod`, u některých akcí -- např. zrušení platby uživatelem -- nicméně provede vždy redirect pomocí `GET` metody).
<!-- /newV1.6 -->

***Příklad návratových hodnot při přesměrování z platební brány na e-shop pomocí metody POST:***
```
Http-Method: POST
Address: https://vasobchod.cz/gateway-return
Payload:
payId=d165e3c4b624fBD&dttm=20190925131559&resultCode=0&resultMessage=OK&paymentStatus=4
&authCode=F7A23E&merchantData=base64-encoded-merchant-data&signature=base64-encoded-response-signature
```
Poznámka: parametry jsou předávané jako Form URL Encoded data posílané v těle POST požadavku.

***Příklad návratových hodnot při přesměrování z platební brány na e-shop pomocí metody GET:***
```
Http-Method: GET
Address: https://vasobchod.cz/gateway-return?payId=d165e3c4b624fBD&dttm=20190925131559&resultCode=0&resultMessage=OK&paymentStatus=4
&authCode=F7A23E&merchantData=base64-encoded-merchant-data&signature=base64-encoded-response-signature
```
Poznámka: hodnoty parametrů jsou „URL enkódovány“.

--------
### <i class="icon-refresh"></i>Metoda `payment/status` <a name="payment-status-operation">&nbsp;</a>

Požadavek obsahuje položky přímo v URL adrese.

```GET https://api.platebnibrana.csob.cz/api/v1.8/payment/status/{merchantId}/{payId}/{dttm}/{signature}```

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou
|**payId**		|*String*|jednoznačné ID platby (přidělené platební bránou v operaci init)
|**dttm**		|*String*|datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS
|**signature**	|*String*|podpis požadavku, kódováno v BASE64


------

***Příklad volání:***
```
curl -v –X GET https://api.platebnibrana.csob.cz/api/v1.8/payment/status/012345/d165e3c4b624fBD/20190925131559/base64-encoded-request-signature
```

#### Návratové hodnoty

Návratové hodnoty jsou shodné s definicí popsanou u operace [payment/init](Základní-metody#payment-init-return-values).


***Příklad návratových hodnot pro payment/status:***
```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20190925131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 4,
  "authCode":"F7A23E",
  "signature":"base64-encoded-response-signature"
 }
```



--------
### <i class="icon-refresh"></i>Metoda `payment/reverse` <a name="payment-reverse-operation">&nbsp;</a>

```PUT https://api.platebnibrana.csob.cz/api/v1.8/payment/reverse```

Operace reverzuje (zruší před odesláním do uzávěrky) již autorizovanou transakci. Při zavolání této funkce na transakci, která již do uzávěrky odešla, se vrací chyba. V takovém případě je pro zrušení transakce potřeba zadat žádost o vrácení prostředků. 

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou
|**payId**		|*String*|jednoznačné ID platby (přidělené platební bránou v operaci init)
|**dttm**		|*String*|datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS
|**signature**	|*String*|podpis požadavku, kódováno v BASE64


------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20190925131559",
  "signature":"base64-encoded-request-signature"
}
```

#### Návratové hodnoty

Návratové hodnoty jsou shodné s definicí popsanou u operace [payment/init](Základní-metody#payment-init-return-values).

***Příklad návratových hodnot pro payment/reverse:***
```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20190925131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 5,
  "signature":"base64-encoded-response-signature"
 }
```





--------
### <i class="icon-refresh"></i>Metoda `payment/close` <a name="payment-close-operation">&nbsp;</a>

```PUT https://api.platebnibrana.csob.cz/api/v1.8/payment/close```

Operace zařadí transakci do zúčtování.

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou
|**payId**		|*String*|jednoznačné ID platby (přidělené platební bránou v operaci init)
|**dttm**		|*String*|datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS
|totalAmount		|*Number*|celková koncová cena v setinách základní měny; hodnota musí být kladná a zároveň menší nebo rovna původní částce (viz parametr `totalAmount` v operaci `payment/init`)
|**signature**	|*String*|podpis požadavku, kódováno v BASE64


------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20190925131559",
  "signature":"base64-encoded-request-signature"
}
```

***Příklad požadavku: (zaúčtování na menší částku)***
```JSON
{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20190925131559",
  "totalAmount":10000,
  "signature":"base64-encoded-request-signature"
}
```

#### Návratové hodnoty

Návratové hodnoty jsou shodné s definicí popsanou u operace [payment/init](Základní-metodyy#payment-init-return-values).

***Příklad návratových hodnot pro payment/close:***
```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20190925131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 7,
  "authCode":"F7A23E",
  "signature":"base64-encoded-response-signature"
 }
```

--------
### <i class="icon-refresh"></i>Metoda `payment/refund` <a name="payment-refund-operation">&nbsp;</a>

```PUT https://api.platebnibrana.csob.cz/api/v1.8/payment/refund```

------

Voláním operace je zažádáno o návrat prostředků nazpět plátci. Aplikuje se na již zaúčtované transakce. 

Od eAPI v1.5 lze provést tzv. částečný refund vyplněním nepovinného parametru `amount`. Částečný refund lze provádět opakovaně, přičemž platí, že částka v parametru `amount` musí být menší než rozdíl původní autorizované částky a sumy doposud provedených (schválených) částečných refundů. 

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou
|**payId**		|*String*|jednoznačné ID platby (přidělené platební bránou v operaci init)
|**dttm**		|*String*|datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS
|amount		|*Number*|požadovaná částka pro částečný refund v setinách základní měny
|**signature**	|*String*|podpis požadavku, kódováno v BASE64

------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20190925131559",
  "signature":"base64-encoded-request-signature"
}
```


#### Návratové hodnoty

Návratové hodnoty jsou shodné s definicí popsanou u operace [payment/init](Základní-metody#payment-init-return-values). 

Zpracování u této operace je asynchronní, parametr `paymentStatus` v návratových hodnotách proto obsahuje aktuální stav platebního požadavku (*Platba zúčtována*), stav platebního požadavku je možné sledovat přes `payment/status`.

***Příklad návratových hodnot pro payment/refund:***
```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20190925131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 8,
  "signature":"base64-encoded-response-signature"
 }
```

--------
### <i class="icon-refresh"></i>Metoda `echo` <a name="echo-operation">&nbsp;</a>

Pomocná operace, která slouží pro ověření správnosti složeného podpisu požadavku a kontrolu podpisu odpovědi při vývoji aplikace. Operaci je možné volat pomocí metody `POST` (parametry poslány v těle požadavku ve formátu JSON) nebo pomocí metody `GET` -- požadavek obsahuje položky přímo v URL adrese :
`https://api.platebnibrana.csob.cz/api/v1.8/echo/{merchantId}/{dttm}/{signature}`

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou
|**dttm**	|*String*|datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS
|**signature**	|*String*|podpis požadavku, kódováno v BASE64


------

***Příklad volání pomocí metody POST:***
```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.8/echo \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "dttm":"20190925131559",
  "signature":"base64-encoded-request-signature"
}'
```

***Příklad volání pomocí metody GET:***
```
curl -v –X GET https://api.platebnibrana.csob.cz/api/v1.8/echo/012345/20190925131559/base64-encoded-request-signature
```
Poznámka: hodnoty parametrů musí být „URL enkódovány“.


#### Návratové hodnoty

| Položka | Typ | Popis
|---|---|---
|**dttm**		|*String*|datum a čas odpovědi ve formátu YYYYMMDDHHMMSS
|**resultCode**|*Number*|výsledek operace, [viz výčet](Volání rozhraní eAPI#operation-return-code)
|**resultMessage**|*String*|textový popis výsledku operace
|**signature**	|*String*|podpis požadavku, kódováno v BASE64

***Příklad návratových hodnot pro echo:***
```JSON
{
  "dttm":"20190925131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "signature":"base64-encoded-response-signature"
 }
```

--------
### <i class="icon-refresh"></i>Metoda `echo/customer` <a name="echo-customer-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.8/echo/customer```

Operace pro zjištění informace o uloženém zákazníkovi. 

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou
|**customerId**	|*String*|ID zákazníka přidělené v e-shopu, maximální délka 50 znaků
|**dttm**		|*String*|datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS
|**signature**	|*String*|podpis požadavku, kódováno v BASE64


------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "customerId":"cust123@mail.com",
  "dttm":"20190925131559",
  "signature":"base64-encoded-request-signature"
}
```

#### Návratové hodnoty


| Položka | Typ | Popis
|---|---|---
|**customerId**	|*String*|ID zákazníka přidělené v e-shopu
|**dttm**	|*String*|datum a čas odpovědi ve formátu YYYYMMDDHHMMSS
|**resultCode**|*Number*|výsledek operace, [viz výčet](Volání rozhraní eAPI#operation-return-code)
|**resultMessage**|*String*|textový popis výsledku operace
|**signature**	|*String*|podpis požadavku, kódováno v BASE64

***Příklad návratových hodnot:***
```JSON
{
  "customerId":"cust123@mail.com",
  "dttm":"20190925131559",
  "resultCode": 800,
  "resultMessage":"Customer not found",
  "signature":"base64-encoded-response-signature",
 }
```