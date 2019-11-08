Koncept rozšíření (_API extensions_)
===

Platební brána nově podporuje možnost rozšíření (extensions). Pomocí této funkcionality lze rozšiřovat parametry jednotlivých operací "na míru" vybraným obchodníkům tak, aby bylo možné buď platební bráně poslat, nebo od ní naopak obdržet potřebné parametry nezávisle na aktuální verzi veřejného API. Jednotlivá *extensions* jsou na sobě nezávislá, obchodník může mít povolené jedno nebo více rozšíření. O povolení jednotlivých rozšíření si musí obchodník požádat banku.

Zabezpečení přenášených parametrů u daného rozšíření je řešeno podobně jako u stávajícího API, předává se *signature* přenášených údajů, tzn. povinností protistrany je ověření podpisu. 

URL eAPI pro komunikaci s platební bránou je stále stejné, jednotlivá rozšíření jsou zaintegrována do stávajících operací, díky samostatnému podpisu a "viditelnosti" na úrovni obchodníka je tento koncept transparentní pro ostatní obchodníky používající danou verzi eAPI. 

### Dostupná rozšíření

[Detailní datum/čas zpracování a vypořádání transakce](API-extension-datum-transakce)

[Maskované číslo karty + expirace pro prvotní trx platby na klik](API-extension-detail-karty-pro-platbu-na-klik)

[Hlášení tržeb z platební brány - EET](Specifikace-API-rozšíření-pro-EET)
