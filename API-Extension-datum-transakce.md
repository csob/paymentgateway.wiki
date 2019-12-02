Datum vytvoření, autorizace a zúčtování transakce
===

Toto [rozšíření (extension)](koncept-API-rozšíření) předává v operaci `payment/status` údaje o datu a času vytvoření transakce, její autorizaci a zúčtování. 

Obchodník musí mít tuto funkcionalitu na platební bráně povolenou.

### Datum a čas vytvoření transakce

Jde o datum a čas založení transakce na platební bráně v rámci operace `payment/init`. Formát `YYYY-MM-DD'T'HH:MM:SS.SSS'Z'` (přesnost na ms).

### Datum a čas autorizace

Úplně přesně se jedná o okamžik začátku zpracování v autorizační části platební brány (po validaci parametrů, těsně před odesláním požadavku na autorizaci). Formát `YYMMDDHHMMSS` (přesnost na sekundy).

### Datum zúčtování

Datum zúčtování určuje, ve kterém výpisu transakce skončí. Formát `YYYYMMDD` (přesnost na dny).


Funkčnost extension v eAPI 1.6 a vyšším
---

#### Rozšíření parametrů odpovědi operace payment/status

Nově přidaný parametr je `extensions`, obsahuje seznam všech předávaných rozšíření pro danou operaci. Rozšíření `trxDates` bude vyplněno pouze v odpovědi operace payment/status. 

##### Popis parametrů rozšíření trxDates

**Tučně** uvedené parametry budou vždy vráceny (jsou povinné).

| Položka | Typ | Popis
|---|---|---
|**extension**|*String*|ID rozšíření (přidělené na základě konfigurace platební bránou). Pro toto rošíření bude vždy nastaveno na konstantu `trxDates`.
|**dttm**|*String*|Datum a čas odpovědi ve formátu `YYYYMMDDHHMMSS`.
|**createdDate**|*String*|Datum a čas vytvoření transakce na platební bráně. Formát `YYYY-MM-DD'T'HH:MM:SS.SSS'Z'`.
|*authDate*|*String*|Datum a čas autorizace. Formát `YYMMDDHHMMSS`. Vyplněno pouze pokud je transakce autorizovaná.
|*settlementDate*|*String*|Datum zúčtování transakce. Formát `YYYYMMDD`. Vyplněno pouze pokud je transakce zařazena do zúčtování nebo je již zúčtována.
|**signature**|*String*|Podpis rozšíření, kódováno v BASE64.

Příklad response pro `payment/status` doplněného o rozšíření `trxDates`

```
{
  "dttm": "20151119113916",
  "signature": "base64-encoded-response-signature",
  "payId": "e80cfaedc3a85BD",
  "resultCode": 0,
  "resultMessage": "OK",
  "paymentStatus": 7,
  "authCode": "453708",
  "extensions": [
    {
      "dttm": "20151119113916",
      "signature": "base64-encoded-extension-signature",
      "extension": "trxDates",
      "createdDate": "2016-04-12T12:06:20.848Z",
      "authDate": "160412100635",
      "settlementDate": "20160412"
    }
  ]
}
```

Řetězec pro výpočet nebo pro ověření podpisu je pro toto rozšíření seskládaný v pořadí, v jakém jsou položky uvedeny ve specifikaci (viz výše).

```
trxDates|20151119113916|2016-04-12T12:06:20.848Z|160412100635|20160412
```

Poznámka: Podpis původních parametrů je nezměněn. Položka `extensions` obsahující seznam jednotlivých posílaných rozšíření nijak nezasahuje do výpočtu původního podpisu zprávy. Každé rozšíření má svůj vlastní podpis. 

**Pro podepisování / ověření podpisu rozšíření je použit stejný algoritmus (SHA1withRSA pro eAPI 1.7 a nižší, nově pak SHA256withRSA pro eAPI 1.8 a vyšší).**