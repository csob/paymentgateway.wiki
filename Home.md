##Vítejte ve wiki platební brány ČSOB!

:arrow_right:  _Obsah a jednotlivé články ve wiki najdete v navigačním sloupci po pravé straně_ 

:arrow_down:  _Please scroll down for :gb: English_ 

### Rozdíly v integraci pomocí Legacy API a moderním eAPI

Platební brána má momentálně dvě rozhraní. Legacy API umožňuje přechod z již používané brány GP Webpay pro většinu obchodníků bez vývoje. Legacy API podporuje základní trasakční funkce, nepodporuje však funkce související se zjišťováním stavu transakcí a správou objednávek. Pokud ve Vašem e-shopu používáte SOAP rozhraní původní platební brány GP Webpay pro zjišťování stavů objednávek, implementujte, prosím, rovnou nové eAPI, protože Legacy API tuto funkci nemá. 

Návod na migraci z platební brány ČSOB GP Webpay na novou platební bránu ČSOB najdete [zde](https://github.com/csob/paymentgateway/wiki/Přechod-z-již-použ%C3%ADvané-platebn%C3%AD-brány-GP-Webpay). Legacy API nebude již nadále rozvíjeno a proto doporučujeme v horizontu do léta 2016 vyvinout ve vašem e-shopu podporu eAPI. Jedině tak budete moci využívat všechny chystané funkce nové platební brány.

eAPI je zcela nové, moderní RESTful API pro komunikaci e-shopu s platební bránou a také základ pro rozvoj nových služeb. Kombinuje do jednoho interfacu jak transakční, tak obslužné funkce. 

### Novinky ve verzi platební brány 1.6 (a s ní souvisejícím eAPI 1.6)

**Platba na klik**

Platba na klik je rozšíření a vylepšení opakované platby, která byla dostupná v eAPI 1.5. Zpracování je nyní spolehlivější, odolnější proti rozpadu komunikace mezi e-shopem a platební bránou. Vašim registrovaným klientům, kteří již dříve nakoupili a dali svolení s uložením karty na platební bráně, můžete nabídnout platbu opravdu na jedno kliknutí. 

**Řízení času na zaplacení pro každou transakci**

Do verze 1.5 měl klient na zaplacení vždy 30 minut. Ve verzi 1.6 můžete tento čas měnit ("čas životnosti transakce") na úrovni každé transakce (pomocí nového parametru při inicializaci platby). Tato funkce najde využití při prodeji služeb, které mají omezenou dobu rezervace (např. jízdenky, letenky) a s výchozím časem 30 minut by se mohlo stát, že klient zaplatí po vypršení rezervace. 

**Vlastní generování klíčů**

Nechcete-li použít pro generování šifrovacích klíčů (nutných pro podepisování požadavků na platební bránu) náš online generátor, můžete si klíče vygenerovat sami a bance pouze poskytnout veřejnou část pro validaci podpisu. 

**Podpora multibrandingu**

Prodáváte-li pod více značkami, ale prodejcem je jedna firma (jedno IČO), můžete na úrovni každé transakce nastavit barevné schéma a logo. 

**Koncept API rozšíření (extensions)**

API rozšíření přinášejí nové funkcionality bez vlivu na základní konstrukci API volání a lze je přidávat jednodušším způsobem, protože nemají vliv na výpočet podpisu volání. První rozšíření, zpřístupněné ve verzi 1.6 přidává do odpovědi na autorizaci transakce informaci o datumu zaúčtování. Zjednoduší tak interní účetní procesy obchodníka, který od okamžiku zpracování transakce ví, který den transakce přijde na účet. 

### Využití eAPI

Nové eAPI je současnost a zároveň budoucnost komunikace mezi obchodníkem a platební bránou. Než začnete bránu do vašeho shopu nebo mobilní aplikace eAPI integrovat, podívejte se, prosím, na kompletní dokumentaci k eAPI mezi e-shopem a bránou, návod jak simulovat různé transakční stavy a jaké používat testovací karty.

V současné době jsou podporovány verze 1.0, 1.5 a 1.6. 

| Verze eAPI | Uvedeno | Nedoporučeno | Ukončeno| Nové funkce a změny
|:---:|:--:|:---:|:---:|:---
| 1.0 | 06/2015 | n/a | n/a |Výchozí verze při spuštění nové platební brány do provozu
| 1.5 | 10/2015 | n/a | n/a |Přidává opakovanou platbu (registraci a její následné provedení), umožňuje provedení částečné vratky transakce
| 1.6 | 04/2016 | n/a | n/a |Přidává datum zaúčtování (extension), umožňuje nastavit životnost transakce na bráně a možnost multibrandingu na jednom Merchant ID (více barevných schémat, logotypů)

Při nové implementaci doporučujeme vždy zvolit nejnovější dostupnou verzi API. Ačkoli ukončování podpory starších verzí API není v roce 2015 a 2016 na pořadu dne, starší verze nebudou podporovány navždy. Zejména při výrazných vylepšeních funkcí budou starší verze omezovány, protože nové verze eAPI budou reagovat mimo jiné na změny v povinných pravidlech karetních asociací. 

| Funkce | Volání | eAPI v1.0 | eAPI v1.5 | eAPI v1.6
|:---|:--:|:---:|:---:|:---:
| Založení platby |`payment/init`|:white_check_mark: *|:white_check_mark: *|:white_check_mark:
| Přesměrování na bránu |`payment/process`|:white_check_mark:|:white_check_mark:|:white_check_mark:
| Opakovaná platba |`payment/recurrent`|:x:|:white_check_mark:|:x:
| Platba na klik |`payment/oneclick`|:x:|:x:|:white_check_mark:
| Zjištění stavu platby |`payment/status`|:white_check_mark:|:white_check_mark:|:white_check_mark:
| Odvolání transakce |`payment/reverse`|:white_check_mark:|:white_check_mark:|:white_check_mark:
| Zařazení transakce do zúčtování |`payment/close`|:white_check_mark:**|:white_check_mark:|:white_check_mark:
| Žádost o vrácení transakce |`payment/refund`|:negative_squared_cross_mark: ***|:white_check_mark:|:white_check_mark: 
| Kontrola brány |`echo`|:white_check_mark:|:white_check_mark:|:white_check_mark:
| Kontrola zákazníka |`customer/info`|:white_check_mark:|:white_check_mark:|:white_check_mark:

_*) neumožňuje nastavit životnost transakce (pouze default 30 min), nepodporuje multibranding_

_**) eAPI v1 umožňuje zaúčtování jen v plné výši, eAPI v1.5  a v1.6 pak i zaúčtování na menší částku_

_***) eAPI v1 umožňuje návrat jen v plné výši, eAPI v1.5  a v1.6 pak i částečný refund_


### Chcete si jen zkusit, jak brána funguje?

Pro integraci a otestování napojení eshopu na eAPI platební brány je pro obchodníka k dispozici integrační prostředí (tzv. iBrána) bežící na adrese https://iapi.iplatebnibrana.csob.cz. **iBrána není nic jiného než pískoviště otevřené na hraní - bez smlouvy a komplikací.** Dokumentaci i nástroj pro generování šifrovacích klíčů najdete tady na Gitu a můžete si naši platební bránu vyzkoušet ihned. 

_V tomto prostředí je 3DS autentizace a vlastní autorizace plateb prováděna oproti simulátoru (takže prosím používejte [tyto karty](https://github.com/csob/paymentgateway/wiki/Testovac%C3%AD-karty)), nicméně samotná funkcionalita platební brány včetně eAPI a uživatelského rozhraní je identická s produkčním prostředím. Můžete si tak otestovat nejenom vlastní přechod z eshopu na platební bránu a zpět (předávání parametrů pomocí API) ale i finální vzhled platební brány - zobrazení loga obchodníka a jeho kontaktních údajů, zobrazení košíku a barevného schématu._

##Welcome to the ČSOB payment gateway wiki!

:arrow_right:  _Please use the right sidebar to navigate_

### Differences between the Legacy API and modern new eAPI

The payment gateway features two APIs. The legacy API allows for a simple switch from the GP Webpay system (previously used by ČSOB to process eCommerce transactions). It supports basic transaction functions, but it does not suport the SOAP based backoffice calls. Therefore, if you currently use GP Webpay and you have implemented the transaction management through SOAP, please implment eAPI. 

Necessary steps to be taken during the Legacy API migration are described in a [separate article](https://github.com/csob/paymentgateway/wiki/Migration-from-GP-Webpay). Please remember this Legacy API will not be further developed in any way and all new features will be supported only by the new eAPI.

The eAPI is a completely new, modern, RESTful API for communication between your shop and the payment gateway. It is also a platform for new products and services that we will launch soon. This one API combines transaction as well as backoffice management functions. 

### New features in the Gateway v1.6 (and the eAPI 1.6)

**One click Payment**

One click Payment is an improved versions of the "recurrent payment" available in eAPI 1.5. Processing is now more reliable as we added measures to improve resilience to communication issues between the shop and gateway. This payment methods allows you to process returning customers' payments just with one click. 

**Dynamic transaction time (TTL)**

Customers has a fixed time of 30 minutes to complete the transaction on the gateway in versions 1 and 1.5. Starting with 1.6, you can dynamically set this time for each transaction. This feature will help you e.g. when selling services that rely on external reservation systems (e.g. when settling tickets that you are able to hold in external system for 15 minutes). Limiting the transaction processing time on the gateway will help you to prevent payments from customers received after their ticket hold expired. 

**Ability to generate encryption keys entirely on your own**

We offer all merchant a convenient and secure way of generating keys online (using our own online generator, that stores locally your keys and submits the public key to the bank). If you want to generate key completely on your own now, you can do so. 

**Multibranding support**

Shops selling under multiple brands (the seller being one entity) can use the multibrading feature of the gateway. Both colour scheme and merchant logo can be set for each transaction, using parameters newly introduced in eAPI 1.6. 

**API extension concept**

API extensions bring new functionality without any impact on the core API methods. It is easier to add them, because the extension do not impact calculation of the cryptographic signature. The extension, rolled out with eAPI 1.6, adds settlement date to the transaction response. You can therefore streamline your accounting processes, knowing the settlement date to your merchant account already at the moment of transaction authorisation. 

### Using the eAPI

Please read the documentation (in this wiki) carefuly before starting your implementation. You will also find php and java examples in the repo itself. All information needed for a successfull implementation is listed in the wiki. Should you encounter a problem, feel free to [open an issue](https://github.com/csob/paymentgateway/issues). Please confult the FAQ (both [commercial](https://github.com/csob/paymentgateway/wiki/FAQ:-Features-and-Commercial-Issues) and [technical](https://github.com/csob/paymentgateway/wiki/Technical-FAQ)) and [past (closed) issued](https://github.com/csob/paymentgateway/issues?q=is%3Aissue+is%3Aclosed) before raising a new issue.

We currently support versions 1.0, 1.5 and 1.6.

| eAPI version | Launched | Deprecated | Discontinued | New features and changes
|:---:|:---:|:---:|:---:|:---
| 1.0 | 06/2015 | n/a | n/a | Initial version
| 1.5 | 10/2015 | n/a | n/a | Adds recurring payment, allows for partial refund
| 1.6 | 04/2016 | n/a | n/a | Adds dynamic transaction TTL support, ability to use multiple brands and colour schemes with one Merchant ID

We strongly suggest implementation of the up-to-date API version. While we do not intend to discontinue support of older API versions neither in 2015 nor in 2016, we will deprecate and discontinue older versions in the future. This will happen mainly with large releases of new features, often tied to changes in compulsory rules of Visa and MasterCard.

| Feature | Call | eAPI v1.0 | eAPI v1.5 | eAPI v1.6
|:---|:--:|:---:|:---:|:---:
| Payment initiation |`payment/init`|:white_check_mark: *|:white_check_mark: *|:white_check_mark:
| Redirecting to gateway |`payment/process`|:white_check_mark:|:white_check_mark:|:white_check_mark:
| Recurrent payment |`payment/recurrent`|:x:|:white_check_mark:|:x:
| One click payment |`payment/oneclick`|:x:|:x:|:white_check_mark:
| Payment status detection |`payment/status`|:white_check_mark:|:white_check_mark:|:white_check_mark:
| Transaction reversal |`payment/reverse`|:white_check_mark:|:white_check_mark:|:white_check_mark:
| Putting transaction in the queue for settlement |`payment/close`|:white_check_mark:**|:white_check_mark:|:white_check_mark:
| Refund request |`payment/refund`|:negative_squared_cross_mark: ***|:white_check_mark:|:white_check_mark: 
| Gateway verification |`echo`|:white_check_mark:|:white_check_mark:|:white_check_mark:
| Customer verification |`customer/info`|:white_check_mark:|:white_check_mark:|:white_check_mark:

_*) eAPI v1 and 1.5 does not support multibranding and dynamic transaction TTL (only default value of 30 minutes)_

_**) eAPI v1 allows only closing payment with full amount while the eAPI v1.5 and v1.6 can process also a closing with a smaller amount than initially authorised_

_***) eAPI v1 allows only for a full refunds while the eAPI v1.5 and v1.6 can process also a partial refund_