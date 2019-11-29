MasterPass je online peněženka, kterou provozuje společně asociace MasterCard a poskytovatelé peněženek, kterými jsou většinou banky. V České republice je dostupná peněženka [MasterPass by MasterCard (dříve InCard MasterPass)](https://masterpass.com/cs-cz/login.html). Protože samotná platební technologie je stejná (peněženky se odlišují pouze zpracováním a dodatečnými funkcionalitami), je možné všechny peneženky MasterPass používat u všech obchodníků, kteří platební metodu MasterPass nabízejí. 

Do peněženky MasterPass je možné zaregistrovat i jiné karty - např. Visa. Hlavní výhodou peneženky MasterPass je platba bez zadávání čísla karty. Ve středoevropském regionu jsou navíc transakce do 250 Euro prováděny bez 3D-Secure ověření, což dále zjednodušuje a především zrychluje platbu.

## Co všechno platba MasterPass umí? 

MasterPass je obdoba fyzické peněženky. Proto základní funkcí MasterPass je možnost při platbě rychle "vytáhnout kartu". Klient pak nemusí zadávat karetní údaje (číslo, platnost, CVC). Do peněženky je možné zadat i doručovací adresu a různé loajalitní karty. Vždy záleží na řešení konkrétní MasterPass peněženky a jejích funkcích.

## Co musím udělat pro akceptaci MasterPassu v mém e-shopu?

V základní variantě se platební brána MasterPass nabízí všem obchodníkům - bez nutnosti cokoli měnit nebo implementovat. Po přesměrování na platební bránu je klientovi jako jedna z možností platby nabídnuta právě peneženka MasterPass.

Chcete-li nabídnout vašim klientům platbu MasterPassem přímo v e-shopu bez přesměrování na bránu, budete muset implementovat novou API funkci pro obsluhu MasterPassu. Implementace tohoto způsobu platby není složitá - veškerá komunikace mezi e-shopem a platební bránou nadále probíhá přes eAPI (MasterPass je podporován od verze 1.7). Jako obchodník nemusíte s MasterPassem nijak komunikovat. Platební brána veškerou komunikaci zajistí, po provedení transakce vám oznámí její výsledek a váš e-shop dokončí obsluhu klienta. Samotné zúčtování transakcí probíhá stejným způsobem jako u platebních karet.

## Jaké jsou výhody implementace MasterPass přímo do e-shopu?

Nabídnete-li vašim klientům přímo v e-shopu tlačítko MasterPass, bude platba ještě rychlejší. Neproběhne totiž přesměrování na bránu, ale přímo nad oknem vašeho e-shopu se otevře okno (lightbox), ve kterém proběhne MasterPass platba.

## Jak mohu využít doručovací adresu klienta z peněženky MasterPass?

Máte-li naimplementován MasterPass přímo ve vašem e-shopu, můžete během platby získat i adresu klienta, a "otočit" tak proces dokončování objednávky - klient pak nemusí zadávat ani platební, ani doručovací údaje. 

Na platební bráně ČSOB jsou aktuálně podporovány dva způsoby MasterPass platby:

1. **MasterPass Basic:** klient projde běžným procesem dokončení objednávky v e-shopu (zadání adresy, výběr dopravy, kalkulace finální ceny, platba MasterPass), z peněženky MasterPass platební brána použije pouze platební údaje karty.
1. **MasterPass Standard:** během dokončení objednávky je adresa klienta získána z peněženky MasterPass. Obchodník tuto adresu použije, dopočítá celkovou částku (která může být závislá na dopravě, tj. na adrese) a následně proběhne platba. Na rozdíl od MasterPass Basic je peněženka otevřena na začátku, ne až na konci procesu dokončení objednávky v e-shopu. Klient peněženku otevírá pouze jednou, dokončení transakce se děje pouze mezi e-shopem a platební bránou.

S ohledem na technické a procesní rozdíly mezi těmito dvěma způsoby obsluhy klienta používáme pro scénáře MasterPass Basic a MasterPass Standard dvě rozdílné API funkce. Dle vašeho rozhodnutí o preferovaném platebním scénáři použijte pro MasterPass [nové API funkce](Metody-pro-MasterPass).

Mějte prosím na paměti, že použití scénáře MasterPass Standard vyžaduje změnu procesu dokončování objednávky v e-shopu. Bude-li MasterPass umístěn až za krokem zadávání adresy (jako ostatní platební metody), žádná klientská přidaná hodnota oproti scénáři MasterPass Basic nemůže vzniknout.
 
Další dva způsoby odbavení klienta - MasterPass Connected Checkout a MasterPass Express Checkout momentálně platební brána nepodporuje. 

## Kolik MasterPass stojí?

MasterPass je nyní součástí platební brány ČSOB a jeho používání ve vašem e-shopu není spojeno s žádnými dodatečnými náklady. Transakční poplatky jsou ve stejné výši jako pro platební karty. 

## Chci umístit do svého e-shopu tlačítko na MasterPass platbu - kde jej vezmu?

Tlačítka pro platbu MasterPass hostuje přímo MasterCard a obchodníci na ně pouze odkazují. Více informací najdete [na stránce s aktuálními odkazy a pravidly použití](Loga-platebních-metod,-karetních-asociací-a-3D-Secure). 

## Co musím udělat při integraci platební brány do mobilní aplikace?

Mobilní aplikace MasterPass by MasterCard (dříve InCard MasterPass) je v ČR a střední Evropě nejrozšířenější peněženkou MasterPass. Protože tato peněženka je mobilní aplikací, umožňuje při platbě na smartphonech a tabletech předání platby do aplikace, a to jak z prohlížeče, tak z jiné mobilní aplikace.

Řešíte-li integraci do mobilního webu (např. mobilní verze e-shopu), není třeba nic řešit. Platební brána po přesměrování klienta na bránu vše obstará za vás, resp. přímá integrace do e-shopu bez dalších zásahů řeší i platbu českou aplikací MasterPass by MasterCard.  

Vzhledem k omezením na obou hlavních mobilních operačních systémech je ale potřeba věnovat větší pozornost implementaci do mobilních aplikací. Doporučujeme otvírat platební bránu, resp. přímou MasterPass integraci v externím prohlížeči. Toto řešení funguje spolehlivě na Androidu i iOS verze 10.

Druhou možností (provozovatelem aplikace MasterPass by MasterCard nedoporučovanou) je použití webview. To ale funguje spolehlivě pouze na iOS do verze 9. Pro funkčnost na iOS 10 a Androidu je třeba implementaci doplnit:

Android - implementovat overrideURLLoading např. dle návodu [zde](http://stackoverflow.com/questions/3583264/support-for-other-protocols-in-android-webview) (externí odkaz).

iOS - od verze 10 je nutné v aplikaci povolit URL schémata, která je povoleno otevřít z webview. Do info.plist vaší aplikace je nutné přidat pro českou aplikaci MasterPass by MasterCard:

```
<key>LSApplicationQueriesSchemes</key>
<array>
 <string>com.wnwallet.mcm</string>
 <string>cz.csob.mcmobile.era</string>
</array>
```

:warning: Pozor! Pokud není webview implementace doplněna o tato opatření, nemůže se MasterPass ve webview korektně rozvinout. Platba MasterPass je sice zahájena, ale klientovi nebude fungovat přechod do aplikace MasterPass by MasterCard. 

## Jak získám peněženku? 

Stáhněte si do mobilu peněženku [MasterPass by MasterCard](https://masterpass.com/cs-cz/login.html) (Apple iOS, Android). Aplikace je zcela zdarma. Přidejte si jednu či více platebních karet a můžete používat MasterPass nejen na platební bráně ČSOB, ale i kdekoli ve světě.

## Potřebuji peněženku na zprovoznění MasterPass implementace v mém obchodě?

Při implementaci proti testovacímu prostředí iBrána peněženku nepotřebujete. iBrána umí MasterPass simulovat. Budete-li si chtít vyzkoušet skutečnou MasterPass platbu na ostré bráně, pak už peněženku se zadanou platnou kartou potřebovat budete (například [MasterPass by MasterCard](https://masterpass.com/cs-cz/login.html)). 

## Platba MasterPass technicky 

Volání platby MasterPass bez přesměrování na bránu označujeme dále jako `mpass@shop`. Obchodník může použít pro integraci dva scénáře - *basic* a *standard*. 

Pomocí scénáře *basic* lze realizovat jednoduchou platbu. Po kliknutí na platební tlačítko je zákazníkovi zobrazena MasterPass peněženka. Zákazník provede přihlášení a výběr karty. 

Potřebné údaje pro autorizaci se po zavření MasterPass peněženky předají na platební bránu a spustí se vlastní autorizace. Pro autorizaci se použije částka nastavená obchodníkem
při založení transakce v rámci volání `payment/init`.

[[img/cz/masterpass/mpass-shop-basic-cz.png]]

Pomocí scénáře *standard* lze realizovat z pohledu obchodníka o něco málo složitější průběh transakce, a to předání údajů klienta, dopočítání finální ceny a následnou platbu.  
Po kliknutí na platební tlačítko je zákazníkovi zobrazena nejprve MasterPass peněženka. Zákazník provede přihlášení a kromě karty vybírá doručovací adresu, případně věrnostní program pro uplatnění slevy u obchodníka. 

Potřebné údaje pro autorizaci, adresa a údaje o věrnostním programu se po zavření MasterPass peněženky předají na platební bránu, obchodník dostává maskované číslo karty a expiraci, vybranou doručovací adresu a věrnostní program. Na základě těchto údajů přepočítá finální cenu objednávky a zobrazí v e-shopu tuto informaci zákazníkovi. Po odsouhlasení zákazníkem předá obchodník platební bráně finální cenu a dává pokyn ke spuštění autorizace.

[[img/cz/masterpass/mpass-shop-standard-cz.png]]

Pro obsloužení scénářů *basic* a *standard* pro mpass@shop jsou doplněny do eAPI v1.8 následující operace:

|Operace| Popis
|---|---
|[`masterpass/basic/checkout`](Metody-pro-MasterPass#masterpass-basic-checkout-operation)|získání parametrů pro volání MasterPass wallet pro scénář `basic`
|[`masterpass/basic/finish`](Metody-pro-MasterPass#masterpass-basic-finish-operation)|dokončení checkoutu a spuštění autorizace platby pro scénář `basic`
|[`masterpass/standard/checkout`](Metody-pro-MasterPass#masterpass-standard-checkout-operation)|získání parametrů pro volání MasterPass wallet pro scénář `standard`
|[`masterpass/standard/extract`](Metody-pro-MasterPass#masterpass-standard-extract-operation)|dokončení checkoutu, získání potřebných parametrů pro dopočítání ceny pro scénář `standard`
|[`masterpass/standard/finish`](Metody-pro-MasterPass#masterpass-standard-finish-operation)|spuštění autorizace platby s dopočítanou finální cenou pro scénář `standard`

### Integrace javascript volání do e-shopu

Jednotlivé kroky potřebné pro integraci MasterPass platby do e-shopu:

#### Vložení odkazu na externí MasterPass.client.js

Pro zprovoznění `mpass@shop` je nutné nejprve na stránku e-shopu, která bude obsahovat platební tlačítko, vložit odkaz na javascript hostovaný na serverech MasterPass. Skript vložte do hlavičky html stránky (element `<header>`).

```
<script type="text/javascript" src="https://masterpass.com/lightbox/Switch/integration/MasterPass.client.js"></script>
```

Výše uvedený odkaz je určen pro produkční prostředí, pro testy na integračním prostředí použijte následující kód:

```
<script type="text/javascript" src="https://impass.iplatebnibrana.csob.cz/MasterPass.client.js"></script>
```

#### Vložení js funkce pro obsloužení MasterPass tlačítka

Dále je potřeba vložit do hlavičky html stránky javascript funkci obsluhující událost kliknutím na MasterPass tlačítko. V této funkci se pomocí AJAX volání na server e-shopu (v příkladu `/my-eshop/mpass-checkout-handler`) získají parametry pro vlastní obsloužení MasterPass tlačítka pomocí funkce `MasterPass.client.checkout`. Po návratu z MasterPass se volá buď `callbackUrl` (v případě, že je wallet otevřený ve fullscreen módu), nebo je řízení předáno pomocí volání callback funkce (podle výsledku zpracování se volá `successCallback`, `cancelCallback` nebo `failureCallback`). V příkladu níže je obsluha navázaná na jednotný `mpassCallback`, který provede redirect na callbackUrl včetně předání příslušných parametrů.

```
<script>
function handleBuyWithMasterPass() {
    console.log("handleBuyWithMasterPass started ...");
    Ajax.get("/my-eshop/mpass-checkout-handler").then(function (data) {

	    var mpassCallback = function(response) {
	        console.log(response);
	        Ajax.redirect(data.callbackUrl, 'get', response);
	    };

        MasterPass.client.checkout({
             "requestToken": data.requestToken,
             "callbackUrl": data.callbackUrl,
             "failureCallback": mpassCallback,
             "cancelCallback": mpassCallback,
             "successCallback": mpassCallback,
             "merchantCheckoutId":data.merchantCheckoutId,
             "allowedCardTypes":data.allowedCardTypes,
             "suppressShippingAddressEnable": data.suppressShippingAddressEnable,
             "loyaltyEnabled" : data.loyaltyEnabled,
             "version":data.version,
             "shippingLocationProfile":data.shippingLocationProfile
        });
    });
}
</script>
```

Vložení MasterPass tlačítka
--- 

Dále je potřeba vložit do příslušné části html stránky vlastní MasterPass tlačítko. Níže uvedený příklad odkazuje na verzi tlačítka o rozměrech 147 x 34 px. 

```
<a href="#" onClick="handleBuyWithMasterPass()">
  <img src="https://www.mastercard.com/mc_us/wallet/img/en/CZ/mcpp_wllt_btn_chk_147x034px.gif" alt="Buy with MasterPass">
</a>
```

#### Endpoint pro AJAX volání

Jako další krok je potřeba v e-shopu implementovat obsloužení AJAX volání, ve výše uvedeném příkladu je to endpoint pro `GET /my-eshop/mpass-checkout-handler`.

Handler podle zvoleného scénáře zavolá operaci `masterpass/basic/checkout` anebo `masterpass/standard/checkout`. Dále je odpovědný za seskládání potřebných parametrů, podpis požadavku a poslání požadavku na platební bránu, následné přijetí odpovědi, ověření podpisu a vrácení návratových parametrů ve formátu JSON.

#### Endpoint pro callbackUrl

Jako poslední krok je potřeba v e-shopu implementovat obsloužení návratu z MasterPass peněženky, jedná se o `GET` endpoint definovaný pomocí parametru `callbackUrl`, který obchodník nastavuje v rámci `masterpass/*/checkout` operace.
Obchodník na tomto endpointu přijme GET parametry `mpstatus` a nepovinné `oauth_token`, `checkout_resource_url` a `oauth_verifier` a předá je platební bráně podle zvoleného scénáře pomocí `masterpass/basic/finish` anebo `masterpass/standard/extract`. 
Dále pokračuje ve volání dalších operací (v případě *basic* volá `payment/status` a zjišťuje stav autorizace požadavku, v případě *standard* dopočítá finální cenu objednávky, po potvrzení zákazníkem volá `masterpass/standard/finish` a následně volá `payment/status`).

#### Nastavení otevření MasterPass lightboxu bez přesměrování na MasterPass v top location 

Hlavní výhodou integrace mpass@shop je otevření MasterPass platby v lightboxu "nad e-shopem", tj. klient platí s dojmem neopuštění e-shopu. Při aktivaci metody mpass@shop od vás proto banka bude potřebovat URL e-shopu, ze které bude MasterPass platební okno otevíráno. Bez registrace této URL ve službě MasterPass nebude otevření v lightboxu funkční a platba bude přesměrovávána na platební stránku v top location browseru. Pozorujete-li na své produkční implementaci toto chování, kontaktujte nás a ověřte si prosím nastavení `originUrl` pro mpass@shop.

## Přijímání údajů zákazníků z peněženky MasterPass

Jednou z výhod peněženky MasterPass pro klienty, kteří se neradi registrují v e-shopech, je možnost předat údaje z peněženky MasterPass. Odpadá tak ruční zadávání dodacích údajů do e-shopu. 

### Typy dat předávaných z peněženky

MasterPass neobsahuje konkrétní a pevný set údajů. V praxi tedy záleží zejména na tom, které údaje klient ve své peněžence vyplnil. Kompletně vyplněná peneženka dle aktuálních možností MasterPass obsahuje tyto údaje:

1. kontaktní údaje
1. fakturační adresu
1. doručovací adresu (která obsahuje kontakty na příjemce objednávky, které mohou být jiné než v kontaktních údajích - bod 1)
1. údaje o členství ve věrnostním programu

Struktura předávaných dat je popsána ve [specifikaci eAPI](Metody-pro-MasterPass). Věnujte prosím pozornost i dalším souvislostem:
* z peněženky může přijít dodací adresa a/nebo fakturační adresa (je proto v e-shopu třeba ošetřit všechny tři situace)
* adresy mohou obsahovat pro ČR netypické prvky adres a kontaktních údajů (např. prostřední jméno, stát v US slova smyslu)

### Použití simulátoru pro testování integrace

Náš simulátor MasterPassu na testovací platební bráně vám umožní tyto situace otestovat. Při testovacích platbách si vyzkoušejte různé kombinace dostupných adres - je možné simulovat vyplnění pouze jednoho typu adresy nebo naopak obou atd.

### Osobní údaje
Pokud jsou v peněžence vyplněna data považovaná v EU a ČR za osobní údaje nejsou tato data do e-shopu předávána (zejména datum narození a číslo občanského průkazu).