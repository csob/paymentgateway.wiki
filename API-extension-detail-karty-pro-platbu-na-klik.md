Maskované číslo karty + expirace pro prvotní transakce platby Na klik
===

Toto [rozšíření (extension)](koncept-API-rozšíření) předává v operaci `payment/status` nové údaje o prvotní transakci u platby Na klik (u tzv. šablony pro platby Na klik). Pokud je prvotní platba autorizována, předává se obchodníkovi maskované číslo použité platební karty a její expirace. 

Obchodník musí mít tuto funkcionalitu na platební bráně povolenou.


Funkčnost extension v eAPI 1.6 a vyšším
---

#### Rozšíření parametrů odpovědi operace payment/status

Nově přidaný parametr je `extensions`, obsahuje seznam všech předávaných rozšíření pro danou operaci. Rozšíření `maskClnRP` bude vyplněno pouze v odpovědi operace payment/status v případě, že prvotní platba je úspěšně autorizována. 

##### Popis parametrů rozšíření maskClnRP

**Tučně** uvedené parametry budou vždy vráceny (jsou povinné).

| Položka | Typ | Popis
|---|---|---
|**extension**|*String*|ID rozšíření (přidělené na základě konfigurace platební bránou). Pro maskované číslo karty a expiraci u prvotní platby bude vždy nastaveno na konstantu `maskClnRP`.
|**dttm**|*String*|Datum a čas odpovědi ve formátu YYYYMMDDHHMMSS.
|**maskedCln**|*String*|Maskované číslo platební karty ve formátu `****XXXX`, kde `XXXX` jsou poslední 4 číslice z čísla platební karty.
|**expiration**|*String*|Expirace platební karty ve formátu `MM/YY`.
|**longMaskedCln**|*String*|Plné maskované číslo platební karty ve formátu `PPPPPP****XXXX`, kde `PPPPPP` je prvních 6 číslic, `XXXX` jsou poslední 4 číslice z čísla platební karty.
|**signature**|*String*|Podpis rozšíření, kódováno v BASE64.

Příklad doplněného response pro `payment/status` o rozšíření `maskClnRP`

```
{
  "dttm": "20151119113916",
  "signature": "base64-encoded-response-signature",
  "payId": "3090adf87eda7AK",
  "resultCode": 0,
  "resultMessage": "OK",
  "paymentStatus": 7,
  "authCode": "453708",
  "extensions": [
    {
      "dttm": "20151119113916",
      "signature": "base64-encoded-extension-signature",
      "extension": "maskClnRP",
      "longMaskedCln": "415461****0209",
      "maskedCln": "****0209",
      "expiration": "11/16"
    }
  ]
}
```

Řetězec pro výpočet nebo pro ověření podpisu je pro toto rozšíření seskládaný v pořadí, v jakém jsou položky uvedeny ve specifikaci (viz výše).

```
maskClnRP|20151119113916|****0209|11/16|415461****0209
```

Poznámka: Podpis původních parametrů je nezměněn, položka `extensions` obsahující seznam jednotlivých posílaných rozšíření nijak nezasahuje do výpočtu původního podpisu zprávy, každé rozšíření má svůj vlastní podpis. 

**Pro podepisování / ověření podpisu rozšíření je použit stejný algoritmus (SHA1withRSA pro eAPI 1.7 a nižší, nově pak SHA256withRSA pro eAPI 1.8 a vyšší).**