Koncept rozšíření (extension)
===

:arrow_down:  _Please scroll down for :gb: English_ 

Platební brána nově podporuje možnost rozšíření (extensions). Pomocí této funkcionality lze rozšiřovat parametry jednotlivých operací "na míru" vybraným obchodníkům tak, aby bylo možné platební bráně buď poslat nebo od ní obdržet potřebné parametry nezávisle na aktuální verzi veřejného api. jednotlivá *extensions* jsou na sobě nezávislá, obchodník může mít povolené jedno nebo více rozšíření.

Zabezpečení přenášených parametrů u daného rozšíření je řešeno podobně jako u stávajícího API, předává se *signature* přenášených údajů, tzn. poviností protistrany je ověření podpisu. 

URL eAPI pro komunikaci s platební bránou je stále stejné, jednotlivá rozšíření jsou zaintegrována do stávajících operací, díky samostatnému podpisu a "viditelnosti" na úrovni obchodníka je tento koncept transparentní pro ostatní obchodníky používající danou verzi eAPI. 

### Implementovaná rozšíření

[Datum zúčtování transakce](eAPI-v1.6-trx-dates)

Extension concept
===

Payment gateway supports "extensions" in versions 1.6 and higher. Extensions will help you retrieve additional parameters that might be interesting for your use-cases, but would rather bother other merchants. Extensions are independent and you can use multiple extensions at the same moment in time.

Technically speaking, extensions are more flexible than changes to the core API structure, because extensions do not impact the cryptographic signing of core API operations. Each extension has its own signature, i.e. the gateway validates merchants' requests and so should the merchant validate the responses. 

Extensions are not specific API operations. Extensions are integrated into the existing API operation in a transparent way, with their own signatures (as briefly characterised above). Please refer to the specs of individual extensions for more technical information, as well as actual examples. 

### List of currently implemented extensions

[Transaction settlement date information](eAPI-v1.6-trx-dates)
