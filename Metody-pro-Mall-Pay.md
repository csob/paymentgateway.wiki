### Stručný přehled

Platební metoda Mall Pay používá API metody `mallpay/init` pro založení transakce na bráně a `mallpay/logistics` pro předání stavu doručování zásilky na platební bránu. Zrušení transakce lze provést pomocí metody `mallpay/cancel`, částečnou nebo úplnou vratku částky transakce lze provést pomocí metody `mallpay/refund`. Pro zjištění stavu platby slouží obecná API funkce `payment/status`.

Zpracování Mall Pay platby probíhá na platební bráně Mall Pay, tj. zákazník je z e-shopu přesměrován na Mall Pay. Parametry pro přesměrování jsou výsledkem volání mallpay/init. Pokud Mall Pay zákazníka již zná a ví, že pro konkrétní nákup není platba Mall Pay možná, bude volání mallpay/init zamítnuto, zákazník není obtěžován přesměrováním na Mall Pay bránu a obchodník může nabídnout alternativní způsoby platby.

|Metoda| Popis
|---|---
|[mallpay/init](Metody-pro-Mall-Pay#mallpay-init-operation)|Založení Odložené platby na platební bráně pro mallpay@shop
|[mallpay/logistics](Metody-pro-Mall-Pay#mallpay-logistics-operation)|Pomocí této operace obchodník předá údaje o doručení nebo odeslání zboží zákazníkovi, případně údaje o zrušených položkách objednávky
|[mallpay/cancel](Metody-pro-Mall-Pay#mallpay-cancel-operation)|Pomocí této operace může obchodník zrušit Odloženou platbu
|[mallpay/refund](Metody-pro-Mall-Pay#mallpay-refund-operation)|Provedení vratky částky MALL Pay transakce

⚠️ Věnujte, prosím, pozornost zejména tomu, že metoda MALL Pay (na rozdíl od ostatních metod na platební bráně) používá téměř ve všech voláních identifikaci položek nákupu. 

- Při zakládání transakce (`mallpay/init`) je nutné identifikovat položky a zákazníka.
- Při odesílání/doručování zboží (`mallpay/logistics`) je nutné identifikovat položky, kterých se odeslání, resp. doručení týká. 
- Stejně tak při vratce (`mallpay/refund`) je nutné na bránu odeslat seznam položek, ke kterým se finanční vratka váže.
- Pouze funkce `mallpay/cancel` nevyžaduje identifikaci položek, protože tato funkce ruší celou objednávku.

### Změny dokumentu od vydání

- [24.2.2020] upraveny délky položek u Mall Pay datových struktur
- [4.3.2020] upraven popis totalPrice u položky objednávky a příklady - cena včetně DPH

--------
### <i class="icon-refresh"></i>Datové struktury <a name="mallpay-data-structures">&nbsp;</a>

V rámci volání mallpay metod se používají následující základní datové struktury:

- [address](Metody-pro-Mall-Pay#address) (Adresa)
- [price](Metody-pro-Mall-Pay#price) (Částka)
- [vat](Metody-pro-Mall-Pay#vat) (Daňová sazba a částka)
- [order item](Metody-pro-Mall-Pay#order-item) (Položka objednávky)

Z těchto částí se pro operaci `mallpay/init` seskládají složitější datové struktury:

- [customer](Metody-pro-Mall-Pay#customer) (Údaje o zákazníkovi)
- [order](Metody-pro-Mall-Pay#order) (Údaje o objednávce)

Kromě toho se v rámci operací `mallpay/logistics` a `mallpay/refund` odkazuje na položky objednávky pomocí datových struktur:

- [item reference](Metody-pro-Mall-Pay#item-reference) (Reference na položku objednávky)
- [order reference](Metody-pro-Mall-Pay#order-reference) (Reference objednávky)

V následující části je uveden přehled výše zmíněných **základních datových struktur** a jejich parametrů včetně příkladu plnění:

**Tučně** uvedené parametry jsou pro volání povinné.

-----
>#### **Datová struktura address (Adresa)** <a name="address">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|name|*String*|Jméno, max. délka 40 znaků
|**country**|*String*|Stát, délka 2 znaky (kód ISO alpha-2)
|**city**|*String*|Město, max. délka 50 znaků
|**streetAddress**|*String*|Ulice (část města), max. délka 100 znaků
|streetNumber|*String*|Číslo popisné, max. délka 25 znaků
|**zip**|*String*|Poštovní směrovací číslo, max. délka 10 znaků
|**addressType**|*String*|Typ adresy; adresy se vyplňují u objednávky, povolené hodnoty:<br/>`DELIVERY` (adresa pro doručení)<br/>`BILLING` (fakturační adresa)

***Příklad vyplnění fakturační adresy***
```JSON
{
  "addressType":"BILLING",
  "streetAddress":"Radlická 333",
  "city":"Praha 5",
  "zip":"15000",
  "country":"CZ"
}
```

-----
>#### **Datová struktura price (Částka)** <a name="price">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**amount**|*Number*|Částka v setinách základní měny (např. `12590` odpovídá 125,90 Kč)
|**currency**|*String*|Měna dle formátu ISO 4217; pro Mall Pay platební metodu povolena pouze `CZK`

***Příklad vyplnění částky 125,90 Kč***
```JSON
{
  "amount":12590,
  "currency":"CZK"
}
```

-----
>#### **Datová struktura vat (Daňová sazba)** <a name="vat">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**amount**|*Number*|Částka daně v setinách základní měny (např. `5000` odpovídá 50,00 Kč)
|**currency**|*String*|Měna dle formátu ISO 4217; pro Mall Pay platební metodu povolena pouze `CZK`
|**vatRate**|*Number*|Daňová sazba jako celé číslo (hodnota `15` odpovídá 15% sazbě)


***Příklad vyplnění 15% daňové sazby 50,- Kč***
```JSON
{
  "amount":5000,
  "currency":"CZK",
  "vatRate":15
}
```

-----
>#### **Datová struktura  order item (Položka objednávky)** <a name="order-item">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**code**|*String*|Kód položky (interní pro e-shop). Slouží pro lepší identifikaci položky v případě provádění následných operací (`mallpay/logistics`, `mallpay/refund`). Platební brána ani Mall Pay tento kód nevaliduje, max. délka 50 znaků
|ean|*String*|Kód EAN, max. délka 15 znaků
|**name**|*String*|Název položky, max. délka 200 znaků
|type|*String*|Typ položky. Povolené hodnoty:<br/>`PHYSICAL` pro fyzické zboží, které zákazníkovi obchodník doručuje nebo si jej zákazník vyzvedává; <br/>`DISCOUNT` použijte, pokud uvádíte slevu jako samostatnou položku na faktuře; <br/>`DIGITAL` použijte pro digitální položky, například elektronické licence nebo média; <br/>`GIFT_CARD` použijte při prodeji dárkových karet; <br/>`STORE_CREDIT` použijte, pokud zákazníkovi prodáváte nebo dáváte dárkovou kartu použitelnou pouze ve vašem obchodě; <br/> `SALES_TAX` použijte, pokud uvádíte daně (např. DPH) jako samostatnou položku na faktuře (v českém prostředí se typicky nepoužije); <br/>`SHIPPING_FEE` použijte pro dopravné; <br/>`INSURANCE` použijte, pokud uvádíte pojištění jako samostatnou položku na faktuře; <br/>`FEE` použijte pro ostatní poplatky.
|quantity|*Number*|Množství. Pokud je prázdné, odpovídá hodnotě 1.
|variant|*String*|Varianta produktu (například barva, velikost balení, velikost paměti apod.) - pro *iPhone 7* se jedná o "64 GB Space gray" (zákazníkovi se v systému Mall Pay nikde nezobrazuje), max. délka 50 znaků
|description|*String*|Krátký popisek produktu, max. délka 100 znaků
|producer|*String*|Výrobce, max. délka 50 znaků
|categories|*Array*|Seznam kategorií, do kterých lze položku zařadit (může odpovídat kategoriím v e-shopu, zákazníkovi se v systému Mall Pay nikde nezobrazuje).
|unitPrice|*Object*|Jednotková cena jednoho kusu položky, [viz datová struktura price](Metody-pro-Mall-Pay#price), uvedená jako cena včetně daně (DPH). Daň se vyčísluje v samostatném parametru `unitVat`.
|unitVat|*Object*|Jednotková daň za jeden kus položky, [viz datová struktura vat](Metody-pro-Mall-Pay#vat)
|**totalPrice**|*Object*|Celková cena položky, [viz datová struktura Částka](Metody-pro-Mall-Pay#price), uvedená jako celková cena za nakupovaný počet kusů položky včetně daně (DPH). Daň se vyčísluje v samostatném parametru `totalVat`.
|**totalVat**|*Object*|Celková daň za nakupovaný počet kusů položky, [viz datová struktura vat](Metody-pro-Mall-Pay#vat).
|productUrl|*String*|URL odpovídající popisu položky v e-shopu, max. délka 250 znaků 


***Příklad položky objednávky***
```JSON
{
  "code":"X123",
  "name":"iPhone XS",
  "totalPrice": {
    "amount":1452000,
    "currency":"CZK"
  },
  "totalVat": {
    "amount":252000,
    "currency":"CZK",
    "vatRate":21
  }
}
```

V následující části je uveden přehled výše zmíněných **složitějších datových struktur** a jejich parametrů včetně příkladu plnění:

-----
>#### **Datová struktura customer (Údaje o zákazníkovi)** <a name="customer">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**firstName**|*String*|Křestní jméno zákazníka. Povinné v případě, že `fullName` je prázdné, max. délka 40 znaků
|**lastName**|*String*|Příjmení zákazníka. Povinné v případě, že `fullName` je prázdné, max. délka 40 znaků
|**fullName**|*String*|Celé jméno zákazníka (zadávané na rozdíl od `firstName` a `lastName` jako jedna položka) včetně akademických titulů. Povinné pouze v případě, že `firstName` a `lastName` jsou prázdné, max. délka 100 znaků
|titleBefore|*String*|Akademický titul před jménem, max. délka 20 znaků
|titleAfter|*String*|Akademický titul za jménem, max. délka 20 znaků
|**email**|*String*|E-mailová adresa zákazníka, max. délka 50 znaků
|**phone**|*String*|Telefonní číslo včetně mezinárodní předvolby (včetně úvodního znaku +), max. délka 16 znaků
|tin|*String*|IČO zákazníka, max. délka 10 znaků
|vatin|*String*|DIČ zákazníka, max. délka 10 znaků

***Příklad plnění customer dat (vyplnění oddělených položek pro jméno a příjmení):***
```JSON
{
  "firstName":"Adam",
  "lastName":"Beran",
  "email": "adam.beran@example.com",
  "phone": "+420800300300"
}
```

***Příklad plnění customer dat (vyplnění položky fullName pro jméno a příjmení):***
```JSON
{
  "fullName":"Adam Beran",
  "email": "adam.beran@example.com",
  "phone": "+420800300300"
}
```

-----
>#### **Datová struktura order (Údaje o objednávce)** <a name="order">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**totalPrice**|*Object*|Celková cena včetně DPH, tuto částku obdrží obchodník na účet, popis [viz datová struktura Price](Metody-pro-Mall-Pay#price).
|**totalVat**|*Array*|Rozpad celkové ceny na jednu nebo více daňových sazeb, popis [viz datová struktura vat](Metody-pro-Mall-Pay#vat).
|**addresses**|*Array*|Seznam adres. U objednávky je povinná fakturační adresa (typ `BILLING`), nepovinná je doručovací adresa (typ `DELIVERY`). Doporučujeme zasílat navíc doručovací adresu (pokud je odlišná od fakturační).
|deliveryType|*String*|Typ doručení. V případě hodnoty `DELIVERY_CARRIER` je možné doručení upřesnit v parametru `carrierId` nebo `carrierCustom`.<br/>Povolené hodnoty:<br/>`DELIVERY_CARRIER` (zaslání dopravcem na adresu specifikovanou zákazníkem)<br/>`PERSONAL_BRANCH` (osobní vyzvednutí na provozovně e-shopu)<br/>`PERSONAL_PARTNER` (osobní vyzvednutí na provozovně distribučního partnera e-shopu)<br/>`ONLINE` (elektronické doručení - např. pro elektronické licence, dárkové karty apod.)
|carrierId|*String*|Identifikace dopravce, povolené hodnoty:<br/>`CZ_POST_HAND`<br/>`CZ_POST_OFFICE`<br/>`CZ_POST_OTHER`<br/>`PPL`<br/>`DPD`<br/>`GEIS`<br/>`IN_TIME`<br/>`TOP_TRANS`<br/>`GEBRUDER_WEISS`<br/>`LOCAL_COURIER`<br/>`TNT`<br/>`GLS`<br/>`HDS_COMFORT`<br/>`HDS_STANDARD`<br/>`MALL_DEPOSIT`. 
|carrierCustom|*String*|Upřesnění dopravce v případě, že jej nelze specifikovat pomocí `carrierId`.
|**items**|*Array*|Položky objednávky, popis [viz datová struktura order item](Metody-pro-Mall-Pay#order-item).


***Příklad vyplnění objednávky (jedna položka, uvedena povinná fakturační adresa):***
```JSON
{
  "totalPrice": {
    "amount":1452000,
    "currency":"CZK"
  },
  "totalVat": [{
    "amount":252000,
    "currency":"CZK",
    "vatRate":21
  }],
  "addresses": [{
    "addressType":"BILLING",
    "streetAddress":"Radlická 333",
    "city":"Praha 5",
    "zip":"15000",
    "country":"CZ"
  }],
  "items": [{
    "code":"X123",
    "name":"iPhone XS",
    "totalPrice": {
      "amount":1452000,
      "currency":"CZK"
    },
    "totalVat": {
      "amount":252000,
      "currency":"CZK",
      "vatRate":21
    }
  }]
}
```

***Příklad vyplnění objednávky (dvě položky, každá v jiné daňové sazbě, uvedena povinná fakturační adresa):***
```JSON
{
  "totalPrice": {
    "amount":3047400,
    "currency":"CZK"
  },
  "totalVat": [{
    "amount":522900,
    "currency":"CZK",
    "vatRate":21
  },
  {
    "amount":4500,
    "currency":"CZK",
    "vatRate":15
  }],
  "addresses": [{
    "addressType":"BILLING",
    "streetAddress":"Radlická 333",
    "city":"Praha 5",
    "zip":"15000",
    "country":"CZ"
  }],
  "items": [{
    "code":"A456",
    "name":"Canon EOS 80D",
    "totalPrice": {
      "amount":3012900,
      "currency":"CZK"
    },
    "totalVat": {
      "amount":522900,
      "currency":"CZK",
      "vatRate":21
    }
  },
  {
    "code":"Y987",
    "name":"Fotografická příručka",
    "totalPrice": {
      "amount":34500,
      "currency":"CZK"
    },
    "totalVat": {
      "amount":4500,
      "currency":"CZK",
      "vatRate":15
    }
  }]
}
```

V následující části je uveden přehled výše zmíněných **datových struktur pro mallpay/logistics a mallpay/refund** a jejich parametrů včetně příkladu plnění:


-----
>#### **Datová struktura item referece (Reference na položku objednávky)** <a name="item-reference">&nbsp;</a>

Tato datová struktura se použije pro předání reference na doručené, odeslané nebo zrušené položky objednávky v rámci volání `mallpay/logistics` anebo pro předání reference na vrácené položky objednávky v rámci volání `mallpay/refund`.
Pozor! Do datové struktury reference na položku objednávky je nutné uvádět stejné parametry položky (`code`, `ean`, `name`, `type`) jako při zakládání objednávky v datové struktuře `OrderItem` ve volání `mallpay/init`. Pokud nebudou stejné, neprojdou v systému Mall Pay validace. 

| Položka | Typ | Popis
|---|---|---
|**code**|*String*|Kód položky (interní pro e-shop). Slouží pro identifikaci položky objednávky, max. délka 50 znaků
|ean|*String*|Kód EAN, max. délka 15 znaků 
|**name**|*String*|Název položky, max. délka 200 znaků
|type|*String*|Typ položky, povolené hodnoty:<br/>`PHYSICAL`<br/>`DISCOUNT`<br/>`SHIPPING_FEE`<br/>`SALES_TAX`<br/>`DIGITAL`<br/>`GIFT_CARD`<br/>`STORE_CREDIT`<br/>`FEE`<br/>`INSURANCE`.
|quantity|*Number*|Množství. Pokud je prázdné, odpovídá hodnotě 1.

***Příklad vyplnění reference na položku objednávky:***
```JSON
{
  "code":"X123",
  "name":"iPhone XS"
}
```

-----
>#### **Datová struktura order reference (Reference objednávky)** <a name="order-reference">&nbsp;</a>

Tato datová struktura se použije v rámci volání `mallpay/logistics` pro předání údajů o celkové ceně doručeného nebo odeslaného zboží včetně rozpadu na daňové sazby a doručených nebo odeslaných položek objednávky. Pomocí této struktury může obchodník dále předat v rámci `mallpay/logistics` také údaje o zrušené části objednávky.

| Položka | Typ | Popis
|---|---|---
|**totalPrice**|*Object*|Celková cena včetně DPH, popis [viz datová struktura price](Metody-pro-Mall-Pay#price)
|**totalVat**|*Array*|Daňová sazba, popis [viz datová struktura vat](Metody-pro-Mall-Pay#vat)
|**items**|*Array*|Pole objektů typu "reference na položku objednávky", kterými obchodník odkazuje na položky objednávky, popis [viz datová struktura item reference](Metody-pro-Mall-Pay#item-reference)

***Příklad vyplnění reference objednávky:***
```JSON
{
  "totalPrice": {
    "amount":1452000,
    "currency":"CZK"
  },
  "totalVat": [{
    "amount":252000,
    "currency":"CZK",
    "vatRate":21
  }],
  "items": [{
    "code":"X123",
    "name":"iPhone XS"
  }]
}
```

--------
### <i class="icon-refresh"></i>Metoda `mallpay/init` <a name="mallpay-init-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.8/mallpay/init```

Operace založí Odloženou platbu (mallpay@shop). Do systému Mall Pay předá platební brána údaje o zákazníkovi a objednávce. Mall Pay provede prvotní ověření zákazníka (tzv. pre-check), a pokud je platba pro daného zákazníka možná, je výsledkem této operace zejména URL pro přesměrování do Mall Pay.

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou.
|**orderNo**	|*String*|Referenční číslo objednávky využívané pro párování plateb, které bude uvedeno také na výpisu z banky. Numerická hodnota, maximální délka 10 číslic.
|**customer**|*Object*	|Údaje o zákazníkovi, které budou použity pro vyřízení Odložené platby u Mall Pay. Popis parametrů [viz datová struktura customer](Metody-pro-Mall-Pay#customer).
|**order**|*Object*	|Údaje o objednávce, které budou použity pro vyřízení Odložené platby u Mall Pay. Popis parametrů [viz datová struktura order](Metody-pro-Mall-Pay#order).
|**agreeTC**|*Boolean*|Souhlas zákazníka s obchodními podmínkami Mall Pay. Povolené hodnoty: `true`, `false`. Podmínky není nutné na e-shopu zobrazovat - v takovém případě pošlete prosím `false` a odsouhlasení podmínek si zajistí systém Mall Pay. Pokud budete podmínky zobrazovat, není nutný souhlas ve smyslu zaškrtnutí checkboxu. Jedná se o informovaný souhlas, který stačí zobrazit.
|**dttm**|String|Datum a čas odeslání požadavku ve formátu `YYYYMMDDHHMMSS`.
|**clientIp**|String|IP adresa zákazníka (jeho prohlížeče) přistupujícího na e-shop obchodníka, formát ipv4 nebo ipv6.
|**returnUrl**	|*String*|URL adresa, na kterou bude klient přesměrován zpět do e-shopu v případě zrušení platby zákazníkem. Maximální délka 300 znaků.
|**returnMethod**	|*String*|Metoda návratu na URL adresu e-shopu. Povolené hodnoty `POST`, `GET`. Doporučená metoda je `POST`.
|merchantData	|*String*|Libovolná pomocná data, která budou vrácena ve zpětném redirectu z platební brány na stránku obchodníka. Mohou sloužit např. pro udržení kontinuity procesu na e-shopu, musí být kódována v BASE64. Maximální délka po zakódování 255 znaků.
|ttlSec	|*Number*|Nastavení životnosti transakce, v sekundách, min. povolená hodnota 600, max. povolená hodnota 43200 (10 min - 12 hodin).
|**signature**	|*String*|Podpis požadavku, kódováno v BASE64.


------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "orderNo":"51966",
  "customer": {
    "firstName": "Adam",
    "lastName": "Malý",
    "email": "adam.maly@example.com",
    "phone": "+420800300300"
  },
  "order": {
    "totalPrice": {
    	"amount":1210000,
    	"currency":"CZK"
    },
    "totalVat": [{
    	"amount":210000,
    	"currency":"CZK",
    	"vatRate":21
    }],
    "addresses": [
    	{
    	"addressType":"BILLING",
    	"streetAddress":"Radlická 333",
    	"city":"Praha 5",
    	"zip":"15000",
    	"country":"CZ"
    	}
    ],
    "items": [
    	{
    	"code":"ABC123",
    	"name":"iPhone 8S",
	    "totalPrice": {
	    	"amount":1210000,
	    	"currency":"CZK"
	    },
	    "totalVat": {
	    	"amount":210000,
	    	"currency":"CZK",
	    	"vatRate":21
	    }
      }
    ]
  },
  "agreeTC":true,
  "dttm":"20190901131559",
  "clientIp":"192.0.2.2",
  "returnUrl":"https://vasobchod.cz/gateway-return",
  "returnMethod":"POST",
  "merchantData":"some-base64-encoded-merchant-data",
  "signature":"base64-encoded-signature-of-payment-request"
}
```

#### Návratové hodnoty <a name="mallpay-init-return-values">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|Jednoznačné ID platby (přidělené platební bránou v operaci init, obsahuje 15-znakový řetězec)
|**dttm**|*String*|Datum a čas odpovědi ve formátu `YYYYMMDDHHMMSS`
|**resultCode**|*Number*|Výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code)
|**resultMessage**|*String*|Textový popis výsledku operace
|paymentStatus|*Number*|Stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle)
|mallpayUrl|*String*|URL pro přesměrování zákazníka na Mall Pay, vyplněno v případě, že `resultCode` je `0` 
|**signature**|*String*|Podpis odpovědi, kódováno v BASE64

***Příklad návratových hodnot pro mallpay/init -- úspěšně založená transakce:***

```JSON
{
  "payId":"c165e8c4b624fBD",
  "dttm":"20190901131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 2,
  "mallpayUrl": "https://www.mallpay.cz/...",
  "signature":"base64-encoded-response-signature"
 }
```

***Příklad návratových hodnot pro mallpay/init - zamítnutá transakce (nevalidní vstupní parametry):***

```JSON
{
  "payId":"c165e8c4b624fBD",
  "dttm":"20190901131559",
  "resultCode": 110,
  "resultMessage":"Missing 'customer' parameter",
  "paymentStatus": 6,
  "signature":"base64-encoded-response-signature"
 }
```

--------
### <i class="icon-refresh"></i>Metoda `mallpay/logistics` <a name="mallpay-logistics-operation">&nbsp;</a>

```PUT https://api.platebnibrana.csob.cz/api/v1.8/mallpay/logistics```

Pomocí této operace obchodník předá údaje o doručení nebo odeslání (dle smluvního nastavení s Mall Pay) jednotlivých položek objednávky zákazníkovi. Pokud obchodník neodeslal / nedodal všechny původní položky objednávky (předané na platební bránu v operaci [mallpay/init](Metody-pro-Mall-Pay#metoda-mallpayinit-)), je nutné tyto položky uvést ve zrušených položkách.

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou
|**payId**		|*String*|PayID transakce
|**event**		|*String*|Způsob předání zboží, povolené hodnoty: `delivered`, `sent`
|**date**		|*String*|Datum doručení nebo odeslání zboží, formát `YYYYMMDD`
|**fulfilled** 	|*Object*|Údaje o doručených/odeslaných položkách objednávky včetně celkové částky a rozpadu daňových sazeb, popis [viz datová struktura order reference](Metody-pro-Mall-Pay#order-reference)
|cancelled      |*Object*|Údaje o zrušených položkách objednávky včetně celkové částky a rozpadu daňových sazeb, popis [viz datová struktura order reference](Metody-pro-Mall-Pay#order-reference), vyplněno v případě zrušených položek objednávky u Mall Pay
|deliveryTrackingNumber|*String*|Sledovací číslo u dopravce
|**dttm**		|*String*|Datum a čas odeslání požadavku ve formátu `YYYYMMDDHHMMSS`
|**signature**	|*String*|Podpis požadavku, kódováno v BASE64

------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "payId":"c165e8c4b624fBD",
  "event":"delivered",
  "date":"20191020",
  "fulfilled": {
    "totalPrice": { "amount":24200, "currency":"CZK" },
    "totalVat": [ { "amount":4200, "currency":"CZK", "vatRate":21 } ],
    "items":[
      { 
        "code":"AX1255c",
        "name":"Obal na iPhone XS",
        "type":"PHYSICAL",
        "quantity":1
      }
    ]
  },
  "dttm":"20190901131559",
  "signature":"base64-encoded-request-signature"
}
```

#### Návratové hodnoty

Návratové hodnoty jsou shodné s definicí popsanou u operace [payment/init](Základní-metody#payment-init-return-values).

***Příklad návratových hodnot pro mallpay/logistics:***

```JSON
{
  "payId":"c165e8c4b624fBD",
  "dttm":"20190901131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 7,
  "signature":"base64-encoded-response-signature"
 }
```


--------
### <i class="icon-refresh"></i>Metoda `mallpay/cancel` <a name="mallpay-cancel-operation">&nbsp;</a>

```PUT https://api.platebnibrana.csob.cz/api/v1.8/mallpay/cancel```

Pomocí této operace provede obchodník zrušení Odložené platby, ve vstupních parametrech uvádí důvod zrušení. Ruší se celá objednávka, proto nejsou v tomto volání předávány reference na položky objednávky.

| Položka | Typ | Popis
|---|---|---
|**merchantId** |*String*|ID obchodníka přiřazené platební bránou
|**payId**    |*String*|PayID transakce
|**reason**   |*String*|Důvod zrušení platby obchodníkem, povolené hodnoty:<br/> `aborted` pro zrušenou objednávku zákazníkem; <br/>`other_payment` pro situaci, kdy se zákazník rozhodl změnit způsob platby; <br/>`undeliverable` pro případ, že objednávka byla zrušena z důvodu nedoručitelnosti (např. nevyzvednutý balík); <br/>`unavailable` pro případ zrušení objednávky z důvodu nedostupnosti zboží; <br/> `abandoned` pro případ nedokončení objednávky zákazníkem (pouze pokud e-shop vyžaduje další kroky k dokončení objednávky po potvrzení Mall Pay platby); <br/>`changed` pro případ, že zákazník změnil objednávku a ta z toho důvodu zanikla; <br/>`unprocessed` pro ostatní důvody na straně e-shopu, které vedly k nemožnosti dokončit/naplnit objednávku
|**dttm**   |*String*|Datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS
|**signature**  |*String*|Podpis požadavku, kódováno v BASE64

------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "payId":"c165e8c4b624fBD",
  "reason":"aborted",
  "dttm":"20190901131559",
  "signature":"base64-encoded-request-signature"
}
```

#### Návratové hodnoty

Návratové hodnoty jsou shodné s definicí popsanou u operace [payment/init](Základní-metody#payment-init-return-values).

***Příklad návratových hodnot pro mallpay/cancel:***

```JSON
{
  "payId":"c165e8c4b624fBD",
  "dttm":"20190901131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 3,
  "signature":"base64-encoded-response-signature"
 }
```


--------
### <i class="icon-refresh"></i>Metoda `mallpay/refund` <a name="mallpay-refund-operation">&nbsp;</a>

```PUT https://api.platebnibrana.csob.cz/api/v1.8/mallpay/refund```

Voláním operace je zažádáno o návrat prostředků nazpět plátci. Aplikuje se na již zaúčtované transakce. Lze provést i tzv. částečnou vratku vyplněním nepovinného parametru `amount`. Částečnou vratku lze provádět opakovaně, přičemž platí, že částka v parametru `amount` musí být menší než rozdíl původní autorizované částky a sumy doposud provedených (schválených) částečných vratek.

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou
|**payId**		|*String*|Jednoznačné ID platby (přidělené platební bránou v operaci init)
|**dttm**		|*String*|Datum a čas odeslání požadavku ve formátu YYYYMMDDHHMMSS
|amount		|*Number*|Požadovaná částka pro částečnou vratku v setinách základní měny; pro úplnou vratku nepovinné
|**refundedItems**|*Array*|Údaje o vrácených položkách objednávky, popis [viz datová struktura item reference](Metody-pro-Mall-Pay#item-reference); povinné pro částečnou i úplnou vratku. Suma cen vracených položek musí odpovídat parametru `amount`
|**signature**	|*String*|Podpis požadavku, kódováno v BASE64

------

***Příklad požadavku:***
```JSON
{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBE",
  "refundedItems":[
    { 
      "code":"AX1255c",
      "name":"Obal na iPhone XS"
    }],
  "dttm":"20190901131559",
  "signature":"base64-encoded-request-signature"
}
```


#### Návratové hodnoty

Návratové hodnoty jsou shodné s definicí popsanou u operace [payment/init](Základní-metody#payment-init-return-values). 

Zpracování u této operace je asynchronní, parametr `paymentStatus` v návratových hodnotách proto obsahuje aktuální stav platebního požadavku (*Platba zúčtována*), stav platebního požadavku je možné sledovat přes `payment/status`.

***Příklad návratových hodnot pro mallpay/refund:***

```JSON
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20190901131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 8,
  "signature":"base64-encoded-response-signature"
 }
```