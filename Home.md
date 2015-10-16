##Vítejte ve wiki platební brány ČSOB!

:arrow_right:  _Obsah a jednotlivé články ve wiki najdete v navigačním sloupci po pravé straně_ 

:arrow_down:  _Please scroll down for :gb: English_ 

### Rozdíly v integraci pomocí Legacy API a moderním eAPI

Platební brána má momentálně dvě rozhraní. Legacy API umožňuje přechod z již používané brány GP Webpay pro většinu obchodníků bez vývoje. Legacy API podporuje základní trasakční funkce, nepodporuje však funkce související se zjišťováním stavu transakcí a správou objednávek. Pokud ve Vašem e-shopu používáte SOAP rozhraní původní platební brány GP Webpay pro zjišťování stavů objednávek, implementujte, prosím, rovnou nové eAPI, protože Legacy API tuto funkci nemá. 

Návod na migraci z platební brány ČSOB GP Webpay na novou platební bránu ČSOB najdete [zde](https://github.com/csob/paymentgateway/wiki/Přechod-z-již-použ%C3%ADvané-platebn%C3%AD-brány-GP-Webpay). Legacy API nebude již nadále rozvíjeno a proto doporučujeme v horizontu do léta 2016 vyvinout ve vašem e-shopu podporu eAPI. Jedině tak budete moci využívat všechny chystané funkce nové platební brány.

eAPI je zcela nové, moderní RESTful API pro komunikaci e-shopu s platební bránou a také základ pro rozvoj nových služeb. Kombinuje do jednoho interfacu jak transakční, tak obslužné funkce. 

### Využití nového eAPI

Nové eAPI je současnost a zároveň budoucnost komunikace mezi obchodníkem a platební bránou. Než začnete bránu do vašeho shopu nebo mobilní aplikace eAPI integrovat, podívejte se, prosím, na kompletní dokumentaci k eAPI mezi e-shopem a bránou, návod jak simulovat různé transakční stavy a jaké používat testovací karty.

V současné době jsou podporovány verze 1.0 a 1.5. 

| Verze eAPI | Uvedeno | Nedoporučeno | Ukončeno| Nové funkce a změny
|:---:|:--:|:---:|:---:|:---
| 1.0 | 6/2015 | n/a | n/a |Výchozí verze při spuštění nové platební brány do provozu
| 1.5 | 10/2015 | n/a | n/a |Přidává opakovanou platbu (registraci a její následné provedení), umožňuje provedení částečné vratky transakce

Při nové implmentaci doporučujeme vždy zvolit nejnovější dostupnou verzi API. Ačkoli ukončování podpory starších verzí API není v roce 2015 a 2016 na pořadu dne, starší verze nebudou podporovány navždy. Zejména při výrazných vylepšeních funkcí budou starší verze omezovány, protože nové verze eAPI budou reagovat mimo jiné na změny v povinných pravidlech karetních asociací. 

| Funkce | Volání | eAPI v1.0 | eAPI v1.5
|:---|:--:|:---:|:---:
| Založení platby |`payment/init`|:white_check_mark:|:white_check_mark:
| Přesměrování na bránu |`payment/process`|:white_check_mark:|:white_check_mark:
| Opakovaná platba |`payment/recurrent`|:x:|:white_check_mark:
| Zjištění stavu platby |`payment/status`|:white_check_mark:|:white_check_mark:
| Odvolání transakce |`payment/reverse`|:white_check_mark:|:white_check_mark:
| Zařazení transakce do zúčtování |`payment/close`|:white_check_mark:|:white_check_mark:
| Žádost o vrácení transakce |`payment/refund`|:negative_squared_cross_mark: *|:white_check_mark: 
| Kontrola brány |`echo`|:white_check_mark:|:white_check_mark:
| Kontrola zákazníka |`customer/info`|:white_check_mark:|:white_check_mark:

*) eAPI v1 umožňuje návrat jen v plné výši, eAPI v1.5 pak i částečný refund 

### Chcete si jen zkusit, jak brána funguje?

Pro integraci a otestování napojení eshopu na eAPI platební brány je pro obchodníka k dispozici integrační prostředí (tzv. iBrána) bežící na adrese https://iapi.iplatebnibrana.csob.cz. **iBrána není nic jiného než pískoviště otevřené na hraní - bez smlouvy a komplikací.** Dokumentaci i nástroj pro generování šifrovacích klíčů najdete tady na Gitu a můžete si naši platební bránu vyzkoušet ihned. 

_V tomto prostředí je 3DS autentizace a vlastní autorizace plateb prováděna oproti simulátoru (takže prosím používejte [tyto karty](https://github.com/csob/paymentgateway/wiki/Testovac%C3%AD-karty)), nicméně samotná funkcionalita platební brány včetně eAPI a uživatelského rozhraní je identická s produkčním prostředím. Můžete si tak otestovat nejenom vlastní přechod z eshopu na platební bránu a zpět (předávání parametrů pomocí API) ale i finální vzhled platební brány - zobrazení loga obchodníka a jeho kontaktních údajů, zobrazení košíku a barevného schématu._


##Welcome to the ČSOB payment gateway wiki!

:arrow_right:  _Please use the right sidebar to navigate_

### Differences between the Legacy API and modern new eAPI

The payment gateway features two APIs. The legacy API allows for a simple switch from the GP Webpay system (previously used by ČSOB to process eCommerce transactions). It supports basic transaction functions, but it does not suport the SOAP based backoffice calls. Therefore, if you currently use GP Webpay and you have implemented the transaction management through SOAP, please implment eAPI. 

Necessary steps to be taken during the Legacy API migration are described in a [separate article](https://github.com/csob/paymentgateway/wiki/Migration-from-GP-Webpay). Please remember this Legacy API will not be further developed in any way and all new features will be supported only by the new eAPI.

The eAPI is a completely new, modern, RESTful API for communication between your shop and the payment gateway. It is also a platform for new products and services that we will launch soon. This one API combines transaction as well as backoffice management functions. 

### Using the new eAPI

Please read the documentation (in this wiki) carefuly before starting your implementation. You will also find php and java examples in the repo itself. All information needed for a successfull implementation is listed in the wiki. Should you encounter a problem, feel free to [open an issue](https://github.com/csob/paymentgateway/issues). Please confult the FAQ (both [commercial](https://github.com/csob/paymentgateway/wiki/FAQ:-Features-and-Commercial-Issues) and [technical](https://github.com/csob/paymentgateway/wiki/Technical-FAQ)) and [past (closed) issued](https://github.com/csob/paymentgateway/issues?q=is%3Aissue+is%3Aclosed) before raising a new issue.

We currently support versions 1.0 and 1.5.

| eAPI version | Launched | Deprecated | Discontinued | New features and changes
|:---:|:---:|:---:|:---:|:---
| 1.0 | 6/2015 | n/a | n/a | Initial version
| 1.5 | 10/2015 | n/a | n/a | Adds recurring payment, allows for partial refund

We strongly suggest implementation of the up-to-date API version. While we do not intend to discontinue support of older API versions neither in 2015 nor in 2016, we will deprecate and discontinue older versions in the future. This will happen mainly with large releases of new features, often tied to changes in compulsory rules of Visa and MasterCard.

| Feature | Call | eAPI v1.0 | eAPI v1.5
|:---|:--:|:---:|:---:
| Payment initiation |`payment/init`|:white_check_mark:|:white_check_mark:
| Redirecting to gateway |`payment/process`|:white_check_mark:|:white_check_mark:
| Recurrent payment |`payment/recurrent`|:x:|:white_check_mark:
| Payment status detection |`payment/status`|:white_check_mark:|:white_check_mark:
| Transaction reversal |`payment/reverse`|:white_check_mark:|:white_check_mark:
| Putting transaction in the queue for settlement |`payment/close`|:white_check_mark:|:white_check_mark:
| Refund request |`payment/refund`|:negative_squared_cross_mark: *|:white_check_mark: 
| Gateway verification |`echo`|:white_check_mark:|:white_check_mark:
| Customer verification |`customer/info`|:white_check_mark:|:white_check_mark:

*) eAPI v1 allows only for a full refunds while the eAPI v1.5 can process also a partial refund