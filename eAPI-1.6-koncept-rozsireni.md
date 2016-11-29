Koncept rozšíření (_extensions_)
===

Platební brána nově podporuje možnost rozšíření (extensions). Pomocí této funkcionality lze rozšiřovat parametry jednotlivých operací "na míru" vybraným obchodníkům tak, aby bylo možné platební bráně buď poslat nebo od ní obdržet potřebné parametry nezávisle na aktuální verzi veřejného api. Jednotlivá *extensions* jsou na sobě nezávislá, obchodník může mít povolené jedno nebo více rozšíření. O povolení jednotlivých rozšíření si musí obchodník požádat banku.

Zabezpečení přenášených parametrů u daného rozšíření je řešeno podobně jako u stávajícího API, předává se *signature* přenášených údajů, tzn. poviností protistrany je ověření podpisu. 

URL eAPI pro komunikaci s platební bránou je stále stejné, jednotlivá rozšíření jsou zaintegrována do stávajících operací, díky samostatnému podpisu a "viditelnosti" na úrovni obchodníka je tento koncept transparentní pro ostatní obchodníky používající danou verzi eAPI. 

### Implementovaná rozšíření

[Datum zúčtování transakce](eAPI-v1.6-datum-transakce)

[Maskované číslo karty + expirace pro prvotní trx platby na klik](eAPI-1.6-maskovane-cislo-karty)
