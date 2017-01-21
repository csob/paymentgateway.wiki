MasterPass je online peněženka, kterou provozuje společně asociace MasterCard a poskytovatelé peněženek, kterými jsou většinou banky. V České republice je dostupná peněženka [MasterPass by MasterCard (dříve InCard MasterPass)](http://www.mastercardmobile.cz/digitalni-penezenky). Protože samotná platební technologie je stejná (peněženky se odlišují pouze zpracováním a dodatečnými funkcionalitami), je možné všechny peneženky MasterPass používat u všech obchodníků, kteří platební metodu MasterPass nabízejí. 

Do peněženky MasterPass je možné zaregistrovat i jiné karty - např. Visa. Hlavní výhodou peneženky MasterPass je platba bez zadávání čísla karty. Ve středoevropském regionu jsou navíc transakce do 250 Euro prováděny bez 3D-Secure ověření, což dále zjednodušuje a zejména zrychluje platbu.

## Co všechno platba MasterPass umí? 

MasterPass je obdoba fyzické peněženky. Proto základní funkcí MasterPass je možnost při platbě rychle "vytáhnout kartu". Klient pak nemusí zadávat karetní údaje (číslo, platnost, CVC). Do peněženky je ale možné zadat i doručovací adresu a různé loajalitní karty. Vždy záleží na řešení konkrétní MasterPass peněženky a jejích funkcích.

## Co musím udělat pro akceptaci MasterPassu v mém e-shopu?

V základní variantě nabízí platební brána MasterPass všem obchodníkům - bez nutnosti cokoli měnit, nebo implementovat. Po přesměrování na platební bránu je klientovi jako jedna z možností platby nabídnuta právě peneženka MasterPass.

Chcete-li nabídnout Vašim klientům platbu MasterPassem přímo v e-shopu, bez přesměrování na bránu, budete muset implementovat novou API funkci pro obsluhu MasterPassu. Implementace tohoto způsobu platby není složitá - veškerá komunikace mezi e-shopem a platební bránou nadále probíhá přes eAPI (MasterPass je podporován od verze 1.7), jako obchodník nemusíte nijak komunikovat s MasterPassem. Platební brána veškerou komunikaci zajistí, po provedení transakce Vám oznámí její výsledek a Váš e-shop dokončí obsluhu klienta. Samotné zúčtování transakcí probíhá stejným způsobem, jako u platebních karet.

## Jaké jsou výhody implementace MasterPass přímo do e-shopu?

Nabídnete-li Vašim klientům přímo v e-shopu tlačítko MasterPass, bude platba ještě rychlejší. Neproběhne totiž přesměrování na bránu, ale přímo nad oknem Vašeho shopu se otevře okno (lightbox), ve kterém proběhne MasterPass platba.

## Jak mohu využít doručovací adresu klienta z peněženky MasterPass?

Máte-li naimplementován MasterPass přímo ve vašem e-shopu, můžete během platby získat i adresu klienta a "otočit" tak proces dokončování objednávky - klient pak nemusí zadávat ani platební, ani doručovací údaje. 

Na platební bráně ČSOB jsou aktuálně podporovány dva způsoby MasterPass platby:

1. **MasterPass Basic:** klient projde běžným procesem dokončení objednávky v e-shopu (zadání adresy, výběr dopravy, kalkulace finální ceny, platba MasterPass), z peněženky MasterPass platební brána použije pouze platební údaje karty.
1. **MasterPass Standard:** během dokončení objednávky je adresa klienta získána z peněženky MasterPass. Obchodník tuto adresu použije, dopočítá celkovou částku (která může být závislá na dopravě, tj. na adrese) a následně proběhne platba. Na rozdíl od MasterPass Basic je peněženka otevřena na začátku procesu dokončení objednávky v e-shopu, nikoli až na konci. Klient peněženku otevírá pouze jednou, dokončení transakce se děje pouze mezi e-shopem a platební bránou.

S ohledem na technické a procesní rozdíly mezi těmito dvěma způsoby obsluhy klienta používáme pro scénáře MasterPass Basic a MasterPass Standard dvě rozdílné API funkce. Dle vašeho rozhodnutí o preferovaném platebním scénáři použijte pro MasterPass [nové API funkce](eAPI-v1.7#payment-masterpass-desc).

Mějte, prosím, na paměti, že použití scénáře MasterPass Standard vyžaduje změnu procesu dokončování objednávky v e-shopu. Bude-li MasterPass umístěn až za krokem zadávání adresy (jako ostatní platební metody), žádná klientská přidaná hodnota oproti scénáři MasterPass Basic nemůže vzniknout.
 
Další dva způsoby odbavení klienta - MasterPass Connected Checkout a MasterPass Express Checkout momentálně platební brána nepodporuje. 

## Kolik MasterPass stojí?

MasterPass je nyní součástí platební brány ČSOB a jeho používání ve Vašem e-shopu není spojeno s žádnými dodatečnými náklady. Transakční poplatky jsou ve stejné výši jako pro platební karty. 

## Chci umístit do mého e-shopu tlačítko na MasterPass platbu - kde jej vezmu?

Tlačítka pro platbu MasterPass hostuje přímo MasterCard a obchodníci je pouze odkazují. Více informací najdete [na stránce a aktuálními odkazy a pravidly použití](Loga-platebn%C3%ADch-metod,-karetn%C3%ADch-asociac%C3%AD-a-3D-Secure). 

## Jak získám peněženku? 

Stáhněte si do mobilu peněženku [MasterPass by MasterCard](http://www.mastercardmobile.cz/digitalni-penezenky) (Apple iOS, Android). Aplikace je zcela zdarma. Přidejte si jednu, či více platebních karet a můžete používat MasterPass nejen na platební bráně ČSOB, ale i kdekoli ve světě.

## Potřebuji peněženku na zprovoznění MasterPass implementace v mém obchodě?

Při implementaci proti testovacímu prostředí iBrána peněženku nepotřebujete. iBrána umí MasterPass simulovat. Budete-li si chtít vyzkoušet skutečnosu MasterPass platbu na ostré bráně, pak už peněženku se zadanou platnou kartou potřebovat budete (například [MasterPass by MasterCard](http://www.mastercardmobile.cz/digitalni-penezenky)). 