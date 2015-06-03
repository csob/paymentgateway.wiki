Přechod z brány GP Webpay je velice jednoduchý. Stačí následovat tyto tři kroky:

### 1. Vygenerujte si nové klíče a zaveďte je do vašeho systému 

Nejdříve vyměňte veřejný klíč platební brány. Nový si [stáhněte zde z Gitu](https://github.com/csob/paymentgateway/tree/master/eshop-integration/keys). 

Svou vlastní dvojici klíčů si vygenerujte na [https://platebnibrana.csob.cz/keygen/](https://platebnibrana.csob.cz/keygen/). Privátní klíč se uloží do souboru na vašem počítači, veřejný klíč se odešle zabezpečeným kanálem na platební bránu. Privátní klíč zaveďte do svého systému, nový veřejný klíč potvrďte v systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) pomocí jednorázového kódu, který vám přijde na kontaktní e-mail.

### 2. Změňte nastavení volání platební brány (endpoint)

Platební bránu nově volejte na https://platebnibrana.csob.cz/pay/entry/merchant. Pokud je toto nastavení ve vašem systému parametrizovatelné, nebudete muset nic programovat.

### 3. Nahrajte do nové platební brány logo vašeho e-shopu nebo aplikace 

Do systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) nahrajte logo, které se bude na nové platební bráně zobrazovat klientům. Celá platba tak pro ně bude důvěryhodnější a budou si jisti, že po přesměrování na platební bránu "jsou stále s vámi".

Pokod vlastní logo nenahrajete, bude brána při transakcích zobrazovat výchozí logo stylizující nákupní košík.

Požadavky na soubor loga naleznete v kapitole [Logo obchodníka](https://github.com/csob/paymentgateway/wiki/Logo-obchodn%C3%ADka). Logo podléhá schválení bankou.

_A to je vše. Teď si ještě vyzkoušejte platbu a pokud vše funguje, nic vám nebrání v používání naší nové platební brány. Pokud se náhodou něco nezdařilo, podívejte se, prosím, do [technických FAQ](https://github.com/csob/paymentgateway/wiki/Časté-technické-dotazy)._