Mikrostavy transakcí přinášejí e-shopu detailnější informace o průběhu nebo stavu zpracování transakce. Použití mikrostavů je nepovinné, jedná se o dodatečnou funkcionalitu. Pro obsluhu transakcí na platební bráně není nutné s mikrostavy pracovat, jako základ stačí pracovat se [základními stavy životního cyklu transakce](Průběh-platby#Životní-cyklus-transakce-). Platební brána poskytuje mikrostav v odpovědích do e-shopu, které obsahují stav transakce (tj. např. v odpovědi na volání [`payment/status`](Základní-metody#payment-status-operation)).

V eAPI 1.8 jsou mikrostavy dostupné pro platební metodu Mall Pay. V následujících API verzích budou mikrostavy rozšířeny na všechny platební metody.

# Použití mikrostavů

Mikrostavy lze v e-shopu využít pro získání lepšího přehledu o průběhu nebo stavu transakce. Business hodnota významu mikrostavu se odvíjí od hlavního stavu, ve kterém se transakce nachází. 

**Mikrostavy ve stavu 2 (platba probíhá)** jsou informací o tom, co zákazník na platební bráně dělá, resp. v jakém je kroku platebního procesu. Pro platební metody integrované přímo do e-shopu (např. Apple Pay, Platba Na klik atd.) je to pak informace o interakci zákazníka s externím poskytovatelem platební metody - tyto informace bývají ale velice omezené, nejlepší informace o průběhu platby ve stavu 2 má platební brána o platbě kartou, kterou zpracovává sama. 

**Mikrostavy ve stavu 3 (platba zrušena)** jsou informací o způsobu zrušení platby, případně (je-li to možné) dávají e-shopu i informaci o tom, zda zákazník provedl pokus o platbu. 

**Mikrostavy ve stavu 6 (platba zamítnuta)** jsou informací o důvodu zamítnutí, případně expirace platby. 

**Mikrostavy ve stavu 10 (platba vrácena)** umožňují rozlišit mezi úplnou vratkou (další vratky na takovou transakci již není možné zadat) a částečnou vratkou (je možné provést další vratky až do výše původně autorizované částky). 

# Mikrostavy pro platební metody

Mikrostavy pro jednotlivé platební metody se liší podle průběhu platebního procesu, logiky platební metody a situací, do kterých se může zákazník dostat. Mikrostav vždy nese informaci o platební metodě, která právě probíhá nebo kterou byla transakce dokončena. Je-li to možné, mikrostavy dávají e-shopu i informaci o tom, zda zákazník provedl pokus o platbu.

## Mikrostavy platební metody Mall Pay

Platební metoda Mall Pay podporuje mikrostavy pouze ve stavech 3, 6 a 10.

### Mikrostavy Mall Pay | stav 3 "platba zrušena"

Pro transakce zrušené obchodníkem (poté, co zavolal operaci [`mallpay/cancel`](Metody-pro-Mall-Pay#metoda-mallpaycancel-)) rozlišuje platební brána následující mikrostavy:

| statusDetail | popis
|---|---
|`canceled.aborted#mallpay`|zrušeno zákazníkem
|`canceled.other_payment#mallpay`|změna způsobu platby a zánik objednávky
|`canceled.undeliverable#mallpay`|nedoručitelné
|`canceled.unavailable#mallpay`|zboží nedostupné
|`canceled.abandoned#mallpay`|objednávka opuštěna zákazníkem
|`canceled.changed#mallpay`|objednávka byla změněna a zanikla
|`canceled.unprocessed#mallpay`|jinak nezpracovaná objednávka

### Mikrostavy Mall Pay | stav 6 "platba zamítnuta"

Pro zamítnuté transakce rozlišuje platební brána následující mikrostavy:

| statusDetail | popis
|---|---
|`declined.abandoned#mallpay`|opuštěno v žádosti – timeout PayID
|`declined.rejected#mallpay`|obecné zamítnutí – zamítnutí žádosti v MALL Pay
|`declined.shipping_timeout#mallpay`|obchodník nepředal logistický stav v limitu

### Mikrostavy Mall Pay | stav 10 "platba vrácena"

Pro transakce, u nichž došlo k vratce, rozlišuje platební brána následující mikrostavy:

| statusDetail | popis
|---|---
|`refunded.full#mallpay`|provedena plná vratka (jedna nebo více částečných)
|`refunded.partial#mallpay`|provedena částečná vratka (jedna nebo více částečných, přičemž nebyla dosažena suma původní transakce)
