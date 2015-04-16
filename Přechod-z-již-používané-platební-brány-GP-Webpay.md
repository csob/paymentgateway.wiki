Přechod z brány GP Webpay je velice jednoduchý. Stačí následovat tyto tři kroky:

### :one: Nahrajte do nové platební brány logo vašeho e-shopu nebo aplikace 

Do systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) (přístupy zjistíte ve vaší smlouvě s bankou) nahrajte logo, které se bude na nové platební bráně zobrazovat klientům. Celá platba tak pro ně bude důvěryhodnější a budou si jisti, že po přesměrování na platební bránu "jsou stále s vámi"

**Logo musí splňovat následující požadavky:**

* _**Formát:**_ PNG
* _**Podporované rozměry:**_ šířka 240px, výška 100px nebo šířka 480px, výška 200px
* _**Doporučená barva pozadí:**_ průhledná nebo bílá
* _**Maximální velikost:**_ 500kB

### :two: Vygenerujte si nové certifikáty a zaveďte je do vašeho systému 

Nejdříve vyměňte veřejný klíč platební brány. Nový si [stáhněte zde z Gitu](https://github.com/csob/paymentgateway/master/eshop-integration/keys). Svůj vlastní certifikát si vygenerujte na [https://platebnibrana.csob.cz/keygen/](https://platebnibrana.csob.cz/keygen/). Privátní klíč se do souboru na vašem počítači, veřejný klíč odešle zabezpečeným kanálem na platební bránu. Privátní klíč zaveďte do svého systému, nový veřejný klíč potvrďte v systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) (přístupy zjistíte ve vaší smlouvě s bankou).

### :three: Změňte nastavení volání platební brány (endopoint)

Platební bránu, prosím, volejte na https://platebnibrana.csob.cz/pay/entry/merchant. Pokud je toto nastavení ve vašem systému parametrizovatelné, nebudete muset nic programovat.

A to je vše. Teď si ještě vyzkoušejte platbu a pokud věe funguje, nic vám nebrání v používání naší nové platební bránu. Pokud se náhodou něco nezdařilo, podívejte se, prosím, do [technických FAQ](https://github.com/csob/paymentgateway/wiki/Časté-technické-dotazy).

