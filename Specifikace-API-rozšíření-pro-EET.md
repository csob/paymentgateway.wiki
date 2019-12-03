eAPI extension - EET v3
===

Pomocí tohoto [rozšíření (extension)](koncept-API-rozšíření) předává obchodník platební bráně parametry pro nahlášení nebo odhlášení platby v rámci EET a zjišťuje stav EET hlášení.

Obchodník musí mít tuto funkcionalitu na platební bráně aktivovanou. Pro aktivaci kontaktujte svého bankéře nebo obchodního zástupce.

Změny dokumentu od vydání (bez funkčního dopadu):
---

- [1.2.2017] položky `receiptNumber`, `receiptTime`, `evidenceMode`, `uuid`, `sendTime` v EET rozšíření v `payment/status` změněny na nepovinné
- [20.2.2017] doplněny příklady a podrobnější popis použití EET rozšíření pro operaci `payment/oneclick/init`
- [27.2.2017] doplněna poznámka k podepisování EET rozšíření (formátování částky)


Toto rozšíření se váže ke specifikaci [Popis datového rozhraní pro příjem datových zpráv evidovaných tržeb v3](http://www.etrzby.cz/assets/cs/prilohy/EET_popis_rozhrani_v3.1.1.pdf). Pojmenování EET parametrů pro potřeby tohoto rozšíření je popsáno v následujícím přehledu:

| XML jméno (dokumentace EET) | Popis | Parametr v EET rozšíření
|---|---|---
|overeni|příznak ověřovacího módu|verificationMode
|dic_popl|DIČ poplatníka|vatId
|dic_poverujiciho|DIČ pověřujícího poplatníka|delegatedVatId
|id_provoz|ID provozovny|premiseId
|id_pokl|ID pokladny|cashRegisterId
|porad_cis|číslo účtenky|receiptNumber
|dat_trzby|datum uskutečnění tržby|receiptTime
|celk_trzba|celková částka tržby|totalPrice
|zakl_nepodl_dph|celková částka plnění osvobozených od DPH, ostatních plnění|priceZeroVat  
|zakl_dan1|základ daně se základní sazbou DPH|priceStandardVat  
|dan1|DPH se základní sazbou|vatStandard
|zakl_dan2|základ daně s první sníženou sazbou|priceFirstReducedVat  
|dan2|DPH s první sníženou sazbou|vatFirstReduced
|zakl_dan3|základ daně s druhou sníženou sazbou|priceSecondReducedVat
|dan3|DPH s druhou sníženou sazbou|vatSecondReduced  
|cest_sluz|celková částka v režimu DPH pro cestovní službu|priceTravelService  
|pouzit_zboz1|celková částka v režimu DPH pro prodej použitého zboží se základní sazbou|priceUsedGoodsStandardVat
|pouzit_zboz2|celková částka v režimu DPH pro prodej použitého zboží s první sníženou sazbou|priceUsedGoodsFirstReduced  
|pouzit_zboz3|celková částka v režimu DPH pro prodej použitého zboží s druhou sníženou sazbou|priceUsedGoodsSecondReduced
|urceno_cerp_zuct|částka plateb určená k následnému čerpání nebo zúčtování|priceSubsequentSettlement
|cerp_zuct|částka plateb, které jsou následným čerpáním nebo zúčtováním|priceUsedSubsequentSettlement
|rezim|režim tržby|evidenceMode
|uuid_zpravy|UUID zprávy|uuid
|dat_odesl|datum odeslání z platební brány na Finanční správu (dále jen FS)|sendTime
|dat_prij|datum a čas přijetí zprávy na FS|acceptTime
|dat_odmit|datum a čas přijetí zprávy na FS|rejectTime


EET rozšíření doplňuje API metody:
- `payment/init` a `payment/oneclick/init` pro nahlášení tržby (zpravidla se jedná o automatické zařazení transakce do zúčtování)
- `payment/status` pro zjištění výsledku hlášení tržby
- `payment/close` pro nahlášení tržby při zařazení transakce do zúčtování na nižší než autorizovanou částku
- `payment/refund` pro odhlášení (části) tržby

Pro operace `payment/init`, `payment/oneclick/init`, `payment/close` a `payment/refund` vkládá obchodník EET rozšíření do požadavku posílaného na platební bránu, u operace `payment/status` načítá EET rozšíření z odpovědi poslané z platební brány.

V případě, že je transakce ve stavu 7 (zařazeno do zúčtování), bylo provedeno EET nahlášení na Finanční správu (dále FS) a obchodník provede reversal pomocí operace `payment/reverse`, platební brána provede automatické EET odhlášení transakce (použije se stejná částka jako při nahlášení, tato částka bude ale záporná).


API pro EET rozšíření (extension)
---

### Parametry EET rozšíření pro operace `payment/init`, `payment/oneclick/init`, `payment/close` a `payment/refund`

**Tučně** uvedené parametry jsou povinné.

| Položka | Typ | Popis
|---|---|---
|**extension**|*String*|ID rozšíření (přidělené na základě konfigurace platební bránou). Pro EET rozšíření vyplní obchodník hodnotu `eetV3`.
|**dttm**|*String*|Datum a čas požadavku/odpovědi ve formátu YYYYMMDDHHMMSS.
|**data**|*Object*|Parametry potřebné pro nahlášení nebo odhlášení platby.
|verificationMode|*Boolean*|Příznak ověřovacího módu odesílání, povolené hodnoty jsou `true` / `false`. Pokud není vyplněno, je ve zprávě do FS nastavena hodnota `false`.
|**signature**|*String*|Podpis rozšíření, kódováno v BASE64.

---
**Struktura objektu `data`**

| Položka | Typ | Popis
|---|---|---
|**premiseId**|*Number*|označení provozovny
|**cashRegisterId**|*String*|označení pokladního zařízení poplatníka
|**totalPrice**|*Number*|celková částka tržby, v případě nahlášení platby (volání v rámci `payment/init`, `payment/oneclick/init` a `payment/close`) musí být **kladné číslo**; v případě odhlášení platby (volání v rámci `payment/refund`) musí být naopak **záporné číslo**
|delegatedVatId|*String*|DIČ pověřujícího poplatníka
|priceZeroVat|*Number*|celková částka plnění osvobozených od DPH, ostatních plnění
|priceStandardVat|*Number*|celkový základ daně se základní sazbou DPH
|vatStandard|*Number*|celková DPH se základní sazbou
|priceFirstReducedVat|*Number*|celkový základ daně s první sníženou sazbou DPH
|vatFirstReduced|*Number*|celková DPH s první sníženou sazbou
|priceSecondReducedVat|*Number*|celkový základ daně s druhou sníženou sazbou DPH
|vatSecondReduced|*Number*|celková DPH s druhou sníženou sazbou
|priceTravelService|*Number*|celková částka v režimu DPH pro cestovní službu
|priceUsedGoodsStandardVat|*Number*|celková částka v režimu DPH pro prodej použitého zboží se základní sazbou
|priceUsedGoodsFirstReduced|*Number*|celková částka v režimu DPH pro prodej použitého zboží s první sníženou sazbou
|priceUsedGoodsSecondReduced|*Number*|celková částka v režimu DPH pro prodej použitého zboží s druhou sníženou sazbou
|priceSubsequentSettlement|*Number*|celková částka plateb určená k následnému čerpání nebo zúčtování
|priceUsedSubsequentSettlement|*Number*|celková částka plateb, které jsou následným čerpáním nebo zúčtováním platby

Poznámka: všechny předávané částky musí být v řetězci pro podpis EET rozšíření formátované vždy na dvě desetinná místa.

------

#### Příklad volání `payment/init` s EET rozšířením na eAPI v1.8

```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.8/payment/init \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "orderNo":"5547",
  "dttm":"20170125131559",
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
  "description":"Nákup na vasobchod.cz (Lenovo ThinkPad Edge E540, Doprava PPL)",
  "language":"CZ",
  "signature":"base64-encoded-signature-of-payment-request",
  "extensions":[
    {
      "extension": "eetV3",
      "dttm": "20170125131559",
      "data": {
        "premiseId": 181,
        "cashRegisterId": "00/2535/CN58",
        "totalPrice": 17896.00
      },
      "signature": "base64-encoded-extension-signature"
    }
  ]
}'
```

***Příklad řetězce pro podpis EET rozšíření:***

```
eetV3|20170125131559|181|00/2535/CN58|17896.00
```

Poznámka: všechny předávané částky musí být v řetězci pro podpis EET rozšíření formátované vždy na dvě desetinná místa.

#### Příklad volání `payment/init` s EET rozšířením - ověřovací mód

V následujícím příkladu je zapnut ověřovací mód a je vyplněn nepovinný parametr `delegatedVatId`.

```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.8/payment/init \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "orderNo":"5547",
  "dttm":"20170125131559",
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
  "description":"Nákup na vasobchod.cz (Lenovo ThinkPad Edge E540, Doprava PPL)",
  "language":"CZ",
  "signature":"base64-encoded-signature-of-payment-request",
  "extensions":[
    {
      "extension": "eetV3",
      "dttm": "20170125131559",
      "data": {
        "premiseId": 181,
        "cashRegisterId": "00/2535/CN58",
        "totalPrice": 17896.00,
        "delegatedVatId": "CZ00006947"
      },
      "verificationMode": true,
      "signature": "base64-encoded-extension-signature"
    }
  ]
}'
```

***Příklad řetězce pro podpis EET rozšíření:***

```
eetV3|20170125131559|181|00/2535/CN58|17896.00|CZ00006947|true
```

Poznámka: všechny předávané částky musí být v řetězci pro podpis EET rozšíření formátované vždy na dvě desetinná místa.

**Upozornění:**
- V případě nevalidních parametrů EET rozšíření předávaných v rámci operace `payment/init` platební brána danou transakci zamítne (transakce skončí ve stavu 6, Platba zamítnuta).


#### Příklad volání `payment/oneclick/init` s EET rozšířením


```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.8/payment/oneclick/init \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "origPayId":"ef08b6e9f2234BC",
  "orderNo":"5547123",
  "dttm":"20170125131559",
  "signature":"base64-encoded-signature-of-payment-request",
  "extensions":[
    {
      "extension": "eetV3",
      "dttm": "20170125131559",
      "data": {
        "premiseId": 181,
        "cashRegisterId": "00/2535/CN58",
        "totalPrice": 17896.00
      },
      "signature": "base64-encoded-extension-signature"
    }
  ]
}'
```

**Upozornění:**
- V případě nevalidních parametrů EET rozšíření předávaných v rámci operace `payment/oneclick/init` platební brána danou transakci zamítne (transakce skončí ve stavu 6, Platba zamítnuta).


#### Příklad volání `payment/close` s EET rozšířením

V případě zařazení transakce do zúčtování na nižší částku je obchodník povinen poslat v rámci volání operace `payment/close` nové parametry pro nahlášení platby. Původní data z `payment/init` nebo `payment/oneclick/init` se nepoužijí.

Pokud obchodník manuálně uzavírá transakci na stejnou částku (parametr `amount` není vyplněn anebo je stejný jako `totalAmount` v `payment/init` nebo `payment/oneclick/init`), nemusí EET data posílat. Použijí se údaje přijaté v rámci operace `payment/init` nebo `payment/oneclick/init`.
Pokud přesto v `payment/close` při zařazení transakce do zúčtování na stejnou částku pošle obchodník vyplněné EET rozšíření, použijí se tyto nově poslané údaje pro nahlášení platby na FS.


```
curl -v –X PUT https://api.platebnibrana.csob.cz/api/v1.8/payment/close \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fCA",
  "dttm":"20170125131605",
  "signature":"base64-encoded-request-signature",
  "extensions":[
    {
      "extension": "eetV3",
      "dttm": "20170125131605",
      "data": {
        "premiseId": 181,
        "cashRegisterId": "00/2535/CN58",
        "totalPrice": 9896.00
      },
      "signature": "base64-encoded-extension-signature"
    }
  ]
}'
```

**Upozornění:**
- V případě nevalidních parametrů EET rozšíření předávaných v rámci operace `payment/close` platební brána danou operaci neprovede (návratový parametr `resultCode` je nastaven na `110, Invalid parametr {name}`).
- V případě, že FS odmítne daný požadavek na nahlášení (viz [stav E5](Životní-cyklus-tržby) v životním cyklu), platební brána operaci `payment/close` neprovede. Transakce je automaticky reverzována, operace vrátí `resultCode` nastavený na `500, Rejected by EET`. Detailní informace o důvodech odmítnutí lze zjistit provoláním operace `payment/status`.

#### Příklad volání `payment/refund` s EET rozšířením

Pro operaci `payment/refund` nastavuje obchodník v EET rozšíření zápornou částku, kterou chce odhlásit na FS.

```
curl -v –X PUT https://api.platebnibrana.csob.cz/api/v1.8/payment/refund \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fCA",
  "dttm":"20170125131605",
  "amount": 532000,
  "signature":"base64-encoded-request-signature",
  "extensions":[
    {
      "extension": "eetV3",
      "dttm": "20170125131605",
      "data": {
        "premiseId": 181,
        "cashRegisterId": "00/2535/CN58",
        "totalPrice": -2896.00
      },
      "signature": "base64-encoded-extension-signature"
    }
  ]
}'
```

**Upozornění:**
- V případě nevalidních parametrů EET rozšíření předávaných v rámci operace `payment/refund` platební brána danou operaci neprovede (návratový parametr `resultCode` je nastaven na `110, Invalid parametr {name}`).
- V případě, že FS odmítne daný požadavek na odhlášení (viz [stav E10](Životní-cyklus-tržby) v životním cyklu), platební brána operaci `payment/refund` neprovede, vrátí `resultCode` nastavený na `500, Rejected by EET`. Detailní informace o důvodech odmítnutí lze zjistit provoláním operace `payment/status`.

>Pokud je parametr `verificationMode` explicitně vyplněn v operaci `payment/init` nebo `payment/oneclick/init` na hodnotu 'true', musí jej obchodník vyplnit stejně i u případných volání `payment/close` nebo `payment/refund` s EET rozšířením v rámci dané platební transakce. Jinými slovy nelze nahlásit platbu v ověřovacím módu a následně ji odhlásit v neověřovacím módu.


### Parametry EET rozšíření pro operaci `payment/status`

Nově přidaný parametr je `extensions`, obsahuje seznam všech předávaných rozšíření pro danou operaci (společně s EET rozšířením můžete použít i další nyní i v budoucnu dostupná rozšíření). Rozšíření `eetV3` bude vyplněno pouze v odpovědi operace `payment/status` v případě, že u dané platební transakce bylo požadováno nahlášení platby pomocí `payment/init` nebo `payment/oneclick/init`.

**Tučně** uvedené parametry budou vždy vráceny (jsou povinné).

| Položka | Typ | Popis
|---|---|---
|**extension**|*String*|ID rozšíření (přidělené na základě konfigurace platební bránou). Pro EET rozšíření bude nastaveno na hodnotu `eetV3`.
|**dttm**|*String*|Datum a čas požadavku/odpovědi ve formátu YYYYMMDDHHMMSS.
|report|*Object*|Struktura obsahující výsledek nahlášení platby.
|cancel|*List*|Seznam objektů obsahujících výsledek jednoho nebo více odhlášení platby.
|**signature**|*String*|Podpis rozšíření, kódováno v BASE64.

---
**Struktura objektu `report`**

| Položka | Typ | Popis
|---|---|---
|**eetStatus**|*Number*|stav nahlášení platby, viz [životní cyklus tržby](Životní-cyklus-tržby)
|**data**|*Object*|parametry pro nahlášení platby zadané obchodníkem, viz výše popis struktury `data`
|**verificationMode**|*Boolean*|příznak ověřovacího módu odesílání
|**vatId**|*String*|DIČ poplatníka
|receiptNumber|*String*|pořadové číslo účtenky, formát `YYYYMMRXXXXXXXXXX`, kde `YYYY` je rok, `MM` měsíc, `R` znak identifikující nahlášení platby, `XXXXXXXXXX` pořadové číslo účtenky, např. `201701R0000000004`
|receiptTime|*String*|datum a čas přijetí tržby
|evidenceMode|*Number*|režim platby, platební brána podporuje pouze běžný režim, bude vrácena hodnota `0`
|uuid|*String*|UUID datové zprávy evidované tržby
|sendTime|*String*|datum a čas odeslání zprávy z platební brány
|acceptTime|*String*|datum a čas přijetí zprávy na FS
|bkp|*String*|bezpečnostní kód poplatníka
|pkp|*String*|podpisový kód poplatníka
|fik|*String*|fiskální identifikační kód
|rejectTime|*String*|datum a čas odmítnutí zprávy na FS
|error|*Object*|error zpracování na FS, viz popis objektu `error`
|warning|*List*|seznam případných varování z FS, viz popis objektu `warning`

---
**Struktura položky v seznamu `cancel`**

| Položka | Typ | Popis
|---|---|---
|**eetStatus**|*Number*|stav odhlášení platby, viz [životní cyklus](Životní-cyklus-tržby)
|**data**|*Object*|parametry pro odhlášení platby zadané obchodníkem, viz výše popis struktury `data`
|**verificationMode**|*Boolean*|příznak ověřovacího módu odesílání
|**vatId**|*String*|DIČ poplatníka
|receiptNumber|*String*|pořadové číslo účtenky, formát `YYYYMMCXXXXXXXXXX`, kde `YYYY` je rok, `MM` měsíc, `C` znak identifikující odhlášení platby, `XXXXXXXXXX` pořadové číslo účtenky, např. `201701C0000000005`
|receiptTime|*String*|datum a čas přijetí tržby
|evidenceMode|*Number*|režim platby, platební brána podporuje pouze běžný režim, bude vrácena hodnota `0`
|uuid|*String*|UUID datové zprávy evidované tržby
|sendTime|*String*|datum a čas odeslání zprávy z platební brány
|acceptTime|*String*|datum a čas přijetí zprávy na FS
|bkp|*String*|bezpečnostní kód poplatníka
|pkp|*String*|podpisový kód poplatníka
|fik|*String*|fiskální identifikační kód
|rejectTime|*String*|datum a čas odmítnutí zprávy na FS
|error|*Object*|error zpracování na FS, viz popis objektu `error`
|warning|*List*|seznam případných varování z FS, viz popis objektu `warning`

---
**Struktura objektu `error`**

| Položka | Typ | Popis
|---|---|---
|**code**|*Number*|kód chyby
|**desc**|*String*|textový popis chyby

---
**Struktura položky v seznamu `warning`**

| Položka | Typ | Popis
|---|---|---
|**code**|*Number*|kód varování
|**desc**|*String*|textový popis varování


#### Příklad response pro `payment/status` s rozšířením `eetV3` - příklad nahlášení

```
{
  "dttm": "20170119113916",
  "signature": "base64-encoded-response-signature",
  "payId": "3090adf87eda7CA",
  "resultCode": 0,
  "resultMessage": "OK",
  "paymentStatus": 7,
  "authCode": "453708",
  "extensions": [
    {
      "extension": "eetV3",
      "dttm": "20170119113916",
      "report": {
        "eetStatus": 3,
        "data": {
          "premiseId": 181,
          "cashRegisterId": "00/2535/CN58",
          "totalPrice": 17896.00
        },
        "verificationMode": false,
        "vatId": "CZ72080043",
        "receiptNumber": "201701R0000000004",
        "receiptTime": "2017-01-19T11:38:44+01:00",
        "evidenceMode": 0,
        "uuid": "4eba2649-1f5e-48bd-a8f8-046c0b1a5d29",
        "sendTime": "2017-01-19T11:38:45+01:00",
        "acceptTime": "2017-01-19T11:38:46+01:00",
        "bkp": "03ec1d0e-6d9f77fb-1d798ccb-f4739666-a4069bc3",
        "fik": "ab0fabcc-fa83-4de1-a3d3-fb055ebf5b70"
      },
      "signature": "base64-encoded-extension-signature"
    }
  ]
}
```

Řetězec pro výpočet nebo pro ověření podpisu je pro toto rozšíření seskládaný v pořadí, v jakém jsou položky uvedeny ve specifikaci (viz výše).

```
eetV3|20170119113916|3|181|00/2535/CN58|17896.00|false|CZ72080043|201701R0000000004|2017-01-19T11:38:44+01:00|0|4eba2649-1f5e-48bd-a8f8-046c0b1a5d29|2017-01-19T11:38:45+01:00|2017-01-19T11:38:46+01:00|03ec1d0e-6d9f77fb-1d798ccb-f4739666-a4069bc3|ab0fabcc-fa83-4de1-a3d3-fb055ebf5b70
```

#### Příklad response pro `payment/status` s rozšířením `eetV3` - příklad neúspěšného nahlášení, transakce je automaticky okamžitě reverzována

```
{
  "dttm": "20170119113916",
  "signature": "base64-encoded-response-signature",
  "payId": "3090adf87eda7CA",
  "resultCode": 0,
  "resultMessage": "OK",
  "paymentStatus": 5,
  "extensions": [
    {
      "extension": "eetV3",
      "dttm": "20170119113916",
      "report": {
        "eetStatus": 5,
        "data": {
          "premiseId": 181,
          "cashRegisterId": "00/2535/CN58",
          "totalPrice": 17896.00
        },
        "verificationMode": false,
        "vatId": "CZ72080043",
        "receiptNumber": "201701R0000000004",
        "receiptTime": "2017-01-19T11:38:44+01:00",
        "evidenceMode": 0,
        "uuid": "4eba2649-1f5e-48bd-a8f8-046c0b1a5d29",
        "sendTime": "2017-01-19T11:38:45+01:00",
        "rejectTime": "2017-01-19T11:38:46+01:00",
        "bkp": ""01234567-89abcdef-01234567-89abcdef-01234567",
        "error": {
          "code": 5
          "desc":"Neplatny kontrolni bezpecnostni code poplatnika (BKP)"
         }
      },
      "signature": "base64-encoded-extension-signature"
    }
  ]
}
```

Řetězec pro výpočet nebo pro ověření podpisu je pro toto rozšíření seskládaný v pořadí, v jakém jsou položky uvedeny ve specifikaci (viz výše).

```
eetV3|20170119113916|5|181|00/2535/CN58|17896.00|false|CZ72080043|201701R0000000004|2017-01-19T11:38:44+01:00|0|4eba2649-1f5e-48bd-a8f8-046c0b1a5d29|2017-01-19T11:38:45+01:00|2017-01-19T11:38:46+01:00|01234567-89abcdef-01234567-89abcdef-01234567|5|Neplatny kontrolni bezpecnostni code poplatnika (BKP)
```


#### Příklad response pro `payment/status` s rozšířením `eetV3` - příklad nahlášení s varováním

```
{
  "dttm": "20170119113916",
  "signature": "base64-encoded-response-signature",
  "payId": "3090adf87eda7CA",
  "resultCode": 0,
  "resultMessage": "OK",
  "paymentStatus": 7,
  "authCode": "453708",
  "extensions": [
    {
      "extension": "eetV3",
      "dttm": "20170119113916",
      "report": {
        "eetStatus": 3,
        "data": {
          "premiseId": 181,
          "cashRegisterId": "00/2535/CN58",
          "totalPrice": 17896.00
        },
        "verificationMode": false,
        "vatId": "CZ72080043",
        "receiptNumber": "201701R0000000004",
        "receiptTime": "2017-01-19T11:38:44+01:00",
        "evidenceMode": 0,
        "uuid": "4eba2649-1f5e-48bd-a8f8-046c0b1a5d29",
        "sendTime": "2017-01-19T11:38:45+01:00",
        "acceptTime": "2017-01-19T11:38:46+01:00",
        "bkp": "03ec1d0e-6d9f77fb-1d798ccb-f4739666-a4069bc3",
        "fik": "ab0fabcc-fa83-4de1-a3d3-fb055ebf5b70",
        "warning": [
         {
            "code": 1,
            "desc":"DIC poplatnika v datove zprave se neshoduje s DIC v certifikatu"
          },
          {
            "code": 2,
            "desc":"Chybny format DIC poverujiciho poplatnika"
          }
        ]
      },
      "signature": "base64-encoded-extension-signature"
    }
  ]
}
```

Řetězec pro výpočet nebo pro ověření podpisu je pro toto rozšíření seskládaný v pořadí, v jakém jsou položky uvedeny ve specifikaci (viz výše).

```
eetV3|20170119113916|3|181|00/2535/CN58|17896.00|false|CZ72080043|201701R0000000004|2017-01-19T11:38:44+01:00|0|4eba2649-1f5e-48bd-a8f8-046c0b1a5d29|2017-01-19T11:38:45+01:00|2017-01-19T11:38:46+01:00|03ec1d0e-6d9f77fb-1d798ccb-f4739666-a4069bc3|ab0fabcc-fa83-4de1-a3d3-fb055ebf5b70|1|DIC poplatnika v datove zprave se neshoduje s DIC v certifikatu|2|Chybny format DIC poverujiciho poplatnika
```

#### Příklad response pro `payment/status` s rozšířením `eetV3` - příklad nahlášení - transakce zařazená do zúčtování na nižší částku

```
{
  "dttm": "20170119113916",
  "signature": "base64-encoded-response-signature",
  "payId": "3090adf87eda7CA",
  "resultCode": 0,
  "resultMessage": "OK",
  "paymentStatus": 7,
  "authCode": "453708",
  "extensions": [
    {
      "extension": "eetV3",
      "dttm": "20170119113916",
      "report": {
        "eetStatus": 3,
        "data": {
          "premiseId": 181,
          "cashRegisterId": "00/2535/CN58",
          "totalPrice": 12896.00
        },
        "verificationMode": false,
        "vatId": "CZ72080043",
        "receiptNumber": "201701R0000000004",
        "receiptTime": "2017-01-19T11:38:44+01:00",
        "evidenceMode": 0,
        "uuid": "4eba2649-1f5e-48bd-a8f8-046c0b1a5d29",
        "sendTime": "2017-01-19T11:38:45+01:00",
        "acceptTime": "2017-01-19T11:38:46+01:00",
        "bkp": "03ec1d0e-6d9f77fb-1d798ccb-f4739666-a4069bc3",
        "fik": "ab0fabcc-fa83-4de1-a3d3-fb055ebf5b70"
      },
      "signature": "base64-encoded-extension-signature"
    }
  ]
}
```


#### Příklad response pro `payment/status` s rozšířením `eetV3` - příklad nahlášení i odhlášení - autorizovaná transakce s několikerým částečným vrácením

```
{
  "dttm": "20170119113916",
  "signature": "base64-encoded-response-signature",
  "payId": "3090adf87eda7CA",
  "resultCode": 0,
  "resultMessage": "OK",
  "paymentStatus": 10,
  "extensions": [
    {
      "extension": "eetV3",
      "dttm": "20170119113916",
      "report": {
        "eetStatus": 3,
        "data": {
          "premiseId": 181,
          "cashRegisterId": "00/2535/CN58",
          "totalPrice": 17896.00
        },
        "verificationMode": false,
        "vatId": "CZ72080043",
        "receiptNumber": "201701R0000000010",
        "receiptTime": "2017-01-18T09:38:44+01:00",
        "evidenceMode": 0,
        "uuid": "4eba2649-1f5e-48bd-a8f8-046c0b1a5d29",
        "sendTime": "2017-01-18T09:38:44+01:00",
        "acceptTime": "2017-01-18T09:38:45+01:00",
        "bkp": "03ec1d0e-6d9f77fb-1d798ccb-f4739666-a4069bc3",
        "fik": "ab0fabcc-fa83-4de1-a3d3-fb055ebf5b70"
      },
      "cancel": [{
        "eetStatus": 9,
        "data": {
          "premiseId": 181,
          "cashRegisterId": "00/2535/CN58",
          "totalPrice": -1896.00
        },
        "verificationMode": false,
        "vatId": "CZ72080043",
        "receiptNumber": "201701R0000000015",
        "receiptTime": "2017-01-19T11:35:44+01:00",
        "evidenceMode": 0,
        "uuid": "4eba2649-1f5e-48bd-a8f8-046c0b1a5d01",
        "sendTime": "2017-01-19T11:35:45+01:00",
        "acceptTime": "2017-01-19T11:35:46+01:00",
        "bkp": "03ec1d0e-6d9f77fb-1d798ccb-f4739666-a4069bc3",
        "fik": "987a6be5-6af5-44f3-b4fc-987654321000-03"
      },
      {
        "eetStatus": 12,
        "data": {
          "premiseId": 181,
          "cashRegisterId": "00/2535/CN58",
          "totalPrice": -521.00
        },
        "verificationMode": false,
        "vatId": "CZ72080043",
        "receiptNumber": "201701R0000000017",
        "receiptTime": "2017-01-19T11:39:14+01:00",
        "evidenceMode": 0,
        "uuid": "4eba2649-1f5e-48bd-a8f8-046c0b1a5d01",
        "sendTime": "2017-01-19T11:39:15+01:00",
        "acceptTime": "2017-01-19T11:39:16+01:00",
        "bkp": "03ec1d0e-6d9f77fb-1d798ccb-f4739666-a4069bc3",
        "fik": "112a6be5-6af5-44f3-b4fc-987654321000-03"
      }
      ],
      "signature": "base64-encoded-extension-signature"
    }
  ]
}
```

Poznámka: Podpis původních parametrů operace `payment/status` je nezměněn. Položka `extensions` obsahující seznam jednotlivých posílaných rozšíření nijak nezasahuje do výpočtu původního podpisu zprávy. Každé rozšíření má svůj vlastní podpis. Pro podepisování / ověření podpisu rozšíření je použit stejný algoritmus (SHA1withRSA).