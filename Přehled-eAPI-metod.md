### Iniciální integrace na eAPI, ověření podpisu

Pro napojení e-shopu na eAPI proveďte nejprve provolání operace `echo`. Otestujete si tak podepsání požadavku i ověření podpisu v odpovědi od platební brány. Provolání je možné naimplementovat jak přes `GET`, tak přes `POST` HTTP method. 

|Metoda|Popis
|---|---
|[echo](Základní-metody#echo-operation)|operace pro ověření dostupnosti platební brány, případně pro ověření podpisu zprávy pro snazší integraci

### Základní integrace e-shopu na platební bránu

Pro základní integraci e-shopu na platební bránu slouží operace `payment/init` a `payment/process`:

|Metoda|Popis
|---|---
|[payment/init](Základní-metody#payment-init-operation)|založení platby na platební bráně
|[payment/process](Základní-metody#payment-process-operation)|přesměrování na platební bránu po předchozí inicializaci platby

Dále je nutné naimplementovat volání následujících operací, pomocí kterých je možné řídit životní cyklus platby:

|Metoda|Popis
|---|---
|[payment/status](Základní-metody#payment-status-operation)|Zjištění stavu platby.
|[payment/reverse](Základní-metody#payment-reverse-operation)|Operace reverzuje (zruší před odesláním do uzávěrky) již autorizovanou transakci.
|[payment/close](Základní-metody#payment-close-operation)|Operace zařadí autorizovanou nezaúčtovanou transakci do zúčtování.
|[payment/refund](Základní-metody#payment-refund-operation)|Operace zažádá o plný nebo částečný návrat prostředků nazpět plátci.

### Integrace metod pro platbu Na klik (oneclick@shop)

Pokud obchodník bude využívat *Platbu Na klik*, musí naimplementovat následující operace `oneclick/init` a `oneclick/start`. Pomocí operace `oneclick/echo` si obchodník může ověřit stav šablony platby Na klik, například v případě, kdy uživateli zobrazuje stav jeho "registrovaných karet".

|Metoda| Popis
|---|---
|[oneclick/init](Metody-pro-OneClick#oneclick-init-operation)|založení platby na klik na platební bráně
|[oneclick/start](Metody-pro-OneClick#oneclick-start-operation)|operace nastartuje autorizaci platby Na klik
|[oneclick/echo](Metody-pro-OneClick#oneclick-echo-operation)|ověření stavu šablony pro platby Na klik

### Integrace metod pro Apple Pay platbu (applepay@shop)

Pro platební metodu Apple Pay je potřeba, aby obchodník implementoval následující dvě operace `applepay/init` a `applepay/start`.

|Metoda| Popis
|---|---
|[applepay/init](Metody-pro-Apple-Pay#applepay-init-operation)|založení Apple Pay transakce pro applepay@shop
|[applepay/start](Metody-pro-Apple-Pay#applepay-start-operation)|spuštění autorizace Apple Pay platby

### Integrace metod pro MasterPass platbu (mpass@shop)

Pro platbu pomocí MasterPass peneženky v e-shopu jsou k dispozici dva základní [scénáře (basic a standard checkout)](MasterPass#platba-masterpass-technicky). Obchodník tak naimplementuje operaci `masterpass/init` pro založení transakce a podle zvoleného scénáře příslušnou sadu operací:

|Metoda| Popis
|---|---
|[masterpass/init](Metody-pro-MasterPass#masterpass-init-operation)|založení MasterPass transakce pro mpass@shop
|[masterpass/basic/checkout](Metody-pro-MasterPass#masterpass-basic-checkout-operation)|získání parametrů pro volání MasterPass wallet pro scénář `basic`
|[masterpass/basic/finish](Metody-pro-MasterPass#masterpass-basic-finish-operation)|dokončení checkoutu a spuštění autorizace platby pro scénář `basic`
|[masterpass/standard/checkout](Metody-pro-MasterPass#masterpass-standard-checkout-operation)|získání parametrů pro volání MasterPass wallet pro scénář `standard`
|[masterpass/standard/extract](Metody-pro-MasterPass#masterpass-standard-extract-operation)|dokončení checkoutu, získání potřebných parametrů pro dopočítání ceny pro scénář `standard`
|[masterpass/standard/finish](Metody-pro-MasterPass#masterpass-standard-finish-operation)|spuštění autorizace platby s dopočítanou finální cenou pro scénář `standard`

### Integrace platebního tlačítka ČSOB a Poštovní spořitelny (pt@shop)

Pro integraci platebního tlačítka pro platbu převodem z účtů ČSOB a Poštovní spořitelny je nutné, aby obchodník naimplementoval metodu `button/init`:

|Metoda| Popis
|---|---
|[button/init](Metody-pro-platební-tlačítko#button-init-operation)|založení platby pro platební tlačítko (pt@shop)

### Integrace metod pro MALL Pay platbu (mallpay@shop)

Platební metoda MALL Pay se od předchozích způsobů platby poněkud liší: obchodník sice nejprve založí platbu pomocí `mallpay/init` a zjišťuje její stav pomocí `payment/status`, další průběh zpracování je ale odlišný - obchodník může transakci zrušit (`mallpay/cancel`). Dále poté, co doručil nebo odeslal zboží zákazníkovi, předává na platební bránu logistický stav (`mallpay/logistics`) a odlišně se provádí i vrácení (`mallpay/refund`).

|Metoda| Popis
|---|---
|[mallpay/init](Metody-pro-Mall-Pay#mallpay-init-operation)|Založení Odložené platby na platební bráně pro mallpay@shop.
|[mallpay/logistics](Metody-pro-Mall-Pay#mallpay-logistics-operation)|Pomocí této operace obchodník předá údaje o doručení nebo odeslání zboží zákazníkovi, případně údaje o zrušených položkách objednávky.
|[mallpay/cancel](Metody-pro-Mall-Pay#mallpay-cancel-operation)|Pomocí této operace může obchodník zrušit Odloženou platbu.
|[mallpay/refund](Metody-pro-Mall-Pay#mallpay-refund-operation)|Provedení vratky částky MALL Pay transakce.

### Pomocné metody

Následující operace jsou volitelné: 

|Metoda| Popis
|---|---
|[echo/customer](Základní-metody#echo-customer-operation)|operace pro zjištění informace o uloženém zákazníkovi
