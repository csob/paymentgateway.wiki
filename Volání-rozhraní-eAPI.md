Pro vývoj a integraci řešení je testovací platební brána pro obchodníky dostupná na adrese https://iapi.iplatebnibrana.csob.cz/.

Migraci na produkční prostředí (po odsouhlasení řešení ze strany banky) lze provést výměnou testovacích klíčů za produkční a přesměrováním api na https://api.platebnibrana.csob.cz/.

> **Omezení autorizace v integračním prostředí**
> 
> Aby nedošlo k nechtěné záměně integračního a produkčního prostředí, je v integračním prostředí omezena úspěšná autorizace plateb pouze na [testovací karty](Testovací-karty). V integračním prostředí je autorizace plateb prováděna oproti simulátoru, nelze použít opravdové "živé" platební karty. Simulace zamítnutí platby v autorizaci podle CVC kódu zůstává nezměněna.
> 
> Toto omezení minimalizuje způsobené škody v případě, kdy se na "živém e-shopu" nechtěně přepne z produkčního prostředí zpět na integraci. 

eAPI vychází z principů REST API, je dostupné přes HTTPS protokol, data jsou posílána v JSON formátu. Jednotlivé operace jsou implementované pomocí následujících HTTP metod:

| Metoda volání | Popis 
|:-:|---
| POST   | Vytvoření transakce
| GET	 | Získání aktuálního stavu transakce
| PUT	 | Změna stavu transakce

V odpovědích na volání operací eAPI jsou použity následující HTTP status kódy:

| Hodnota | Význam | Popis
|:-:|:--|---
|`200`|OK|Požadavek byl úspěšný. Standardní odpověď.
|`400`|Bad Request|Požadavek nemůže být vyřízen. Chyba syntaxe zápisu nebo adresy.
|`403`|Forbidden|Přístup odepřen.
|`404`|Not Found|Zdroj nebyl nalezen.
|`405`|Method Not Allowed|Požadovaná metoda není podporována.
|`429`|Too Many Requests|Příliš mnoho požadavků.
|`503`|Service Unavailable|Služba je dočasně mimo provoz.

Při zpracování požadavku jsou nejprve kontrolovány základní parametry a je ověřen podpis požadavku. V případě chyby při této základní kontrole obsahuje odpověd z hlediska bezpečnosti pouze obecný HTTP status kód (např. `400 Bad Request` nebo  `403 Forbidden`).  

Číselník návratových kódů <a name="operation-return-code">&nbsp;</a>
---


| resultCode | resultMessage
|---|---
|0	|**OK** (operace proběhla korektně, transakce založena, stav aktualizován apod.)
|100	|**Missing parameter {name}** (chybějící povinný parametr)
|110	|**Invalid parameter {name}** (chybný formát parametru)
|120	|**Merchant blocked** (obchodník nemá povoleny platby)
|130	| **Session expired** (vypršela platnost požadavku)
|140	| **Payment not found** (platba nenalezena)
|150	| **Payment not in valid state** (nesprávný stav platby, operaci nelze provést)
|160	| **Payment method disabled** (operace není povolena, obchodník si o nastavení musí smluvně zažádat)
|170	| **Payment method unavailable** (nedostupost poskytovatele metody, služba není v tomto čase dosažitelná)
|180	| **Operation not allowed** (nepovolená operace)
|190	| **Payment method error** (chyba ve zpracování u poskytovatele metody)
|230	| **Merchant not onboarded for MasterPass** (obchodník není registrovaný v MasterPass)
|240	| **MasterPass request token already initialized** (MasterPass token byl již inicializován)
|250	| **MasterPass request token does not exist** (nenalezen MasterPass token, nelze dokončit platbu pomocí MasterPass)
|270    | **MasterPass canceled by user** (zákazník nedokončil výběr karty/adresy v MasterPass wallet)
|500    | **EET Rejected** (EET hlášení bylo odmítnuto FS)
|600    | **MALL Pay payment declined in precheck** (operaci `mallpay/init` nelze dokončit z důvodu zamítnutí žádosti v systému MALL Pay)
|700	|**Oneclick template not found** (šablona pro platbu na klik nebyla nalezena)
|710	|**Oneclick template payment expired** (šablona pro platbu nebyla použita více jak 12 měsíců, platba expirovala)
|720	|**Oneclick template card expired** (karta pro šablonu pro platbu na klik expirovala)
|730	|**Oneclick template customer rejected** (šablona pro platbu na klik byla zrušena na pokyn zákazníka)
|740	|**Oneclick template payment reversed** (šablona pro platbu na klik byla reverzována)
|800	|**Customer not found** (zákazník identifikovaný pomocí `customerId` nenalezen)
|810	|**Customer found, no saved card(s)** (zákazník identifikovaný pomocí `customerId` byl nalezen, ale nemá žádné dříve uložené karty na platební bráně)
|820	|**Customer found, found saved card(s)** (zákazník identifikovaný pomocí `customerId` byl nalezen a má uložené karty na platební bráně)
|900	|**Internal error** (interní chyba ve zpracování požadavku)