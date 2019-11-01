Následující přehled obsahuje seznam všech detailních stavů platby (tzv. mikrostav) členěný pro přehlednost podle jednotlivých platebních metod.

### Platební metopda MALL Pay

Pro transakce zrušené obchodníkem (poté, co zavolal operaci `mallpay/cancel`) rozlišuje platební brána následující mikrostavy:

| statusDetail | popis
|---|---
|`canceled.aborted#mallpay`|zrušeno zákazníkem
|`canceled.other_payment#mallpay`|změna způsobu platby a zánik objednávky
|`canceled.undeliverable#mallpay`|nedoručitelné
|`canceled.unavailable#mallpay`|zboží nedostupné
|`canceled.abandoned#mallpay`|opuštěná objednávka zákazníkem
|`canceled.changed#mallpay`|objednávka změněna a zanikla
|`canceled.unprocessed#mallpay`|jinak nezpracovaná objednávka

Pro zamítnuté transakce rozlišuje platební brána následující mikrostavy:

| statusDetail | popis
|---|---
|`declined.abandoned#mallpay`|opuštěno v žádosti – timeout PayID
|`declined.rejected#mallpay`|obecné zamítnutí – zamítnutí žádosti v MALL Pay
|`declined.shipping_timeout#mallpay`|obchodník nepředal logistický stav v limitu

Pro transakce, u nichž došlo k vratce, rozlišuje platební brána následující mikrostavy:

| statusDetail | popis
|---|---
|`refunded.full#mallpay`|provedena plná vratka (jedna, nebo více částečných)
|`refunded.partial#mallpay`|provedena jedna nebo více částečných vratek (nedosažena suma původní transakce)
