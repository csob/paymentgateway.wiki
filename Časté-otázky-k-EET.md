# Tématické bloky

1. [Obecně k EET v e-shopech](Časté-otázky-k-EET#obecně-k-eet-v-e-shopech)
1. [Obecně k řešení na platební bráně ČSOB](Časté-otázky-k-EET#obecně-k-řešen%C3%AD-na-platebn%C3%AD-bráně-Čsob)
1. [Dostupnost služby a termíny](Časté-otázky-k-EET#dostupnost-služby-a-term%C3%ADny)
1. [Transakční scénáře](Časté-otázky-k-EET#transakčn%C3%AD-scénáře)
1. [Nastavení služby a specifické situace v EET](Časté-otázky-k-EET#nastaven%C3%AD-služby-a-specifické-situace-v-eet)

# Obecně k EET v e-shopech 

## Proč je nutné evidovat platby v e-shopech?

EET se netýká jen hotovostních tržeb, ale i bezhotovostních plateb, které splňují definici “bezhotovostního převodu peněžních prostředků, k němuž dává příkaz plátce prostřednictvím příjemce”. V českém prostředí je takovou platbou zejména platba kartou (jakéhokoli typu - debetní, kreditní, předplacenou). 

## Které platby online musí být hlášeny do EET?

Z platebních metod nabízených platební branou ČSOB podléhají hlášení do EET běžná platba kartou, one-click platba kartou, MasterCard Mobile a MasterPass. EET nepodléhají platby platebními tlačítky ČSOB a ERA.

## Kdy platební brána hlásí tržbu Finanční správě?

K hlášení tržby dochází bezprostředně před zařazením transakce do zúčtování. Podmínkou pro nahlášení tržby je úspěšná autorizace transakce a žádost obchodníka o zařazení transakce do zúčtování podaná během sedmi dnů od autorizace. Pokud obchodník nepodá žádost o zařazení transakce do zúčtování během sedmi dnů, platební transakce zaniká a nelze ji zúčtovat (toto pravidlo platí na bráně obecně a je dáno lhůtami karetních asociací, EET na něj nemá vliv).

Při zakládání transakce na platební bráně (operace `payment/init`) si může obchodník zvolit mezi automatickým a "manuálním" zařazením do zúčtování. Při automatickém zařazení transakce do zúčtování proběhe autorizace, nahlášení tržby do EET a zařazení transakce do zúčtování jako 3 akce bezprostředně za sebou, v rámci volání operace `payment/process`. 
Pokud obchodník zvolí "manuální" zařazení transakce do zúčtování, může během sedmi dnů ovlivnit jak okamžik podání žádosti o zařazení transakce do zúčtování, tak její částku (tyto možnosti vystihnují princip "převodu peněžních prostředků, k němuž dává příkaz plátce prostřednictvím příjemce"). Při expedici zboží, nebo po dopočtení konečné ceny nákupu může obchodník zažádat o zařazení transakce do zúčtování na autorizovanou, nebo nižší částku (technická realizace voláním operace payment/close). V ten moment provede platební brána hlášení tržby a je-li toto hlášení úspěšné, zařadí transakci do zúčtování.

Tento postup zajistí hlášení tržby vždy dříve, než je limit stanovený [Stanoviskem](http://www.etrzby.cz/cs/novinky_Stanovisko-GFR-k-online-platbam) Generálního Finančního ředitelství jako "nejpozději v okamžiku, kdy se (poplatník) dozví o tom, že došlo k odepsání platby z účtu plátce (zákazníka) a jejímu odeslání poplatníkovi".

## Co se stane, když EET vypadne, nebo se nepodaří komunikovat s EET?

V takovém případě za vás brána vygeneruje kódy BKP a FIK, které vám vrátí. Zákazníkovi pak předáte účtenku s těmito kódy. Následně se brána bude pokoušet po dobu dalších 48 hodin tržbu nahlásit. O tyto opakované pokusy se váš e-shop nemusí nijak starat. Jakmile se hlášení povede, brána získá a uloží FIK. Aktuální stav můžete kdykoli zjistit voláním `payment/status`. Zavoláte-li status po úspěšném nahlášení online, vrátí se vám i FIK. Další účtenku již vystavovat podle metodiky nemusíte, FIK v této situaci slouží pouze pro vaši evidenci.

Jen pozor na to, že výpadek komunikace nebo EET je něco jiného, než zamítnuté hlášení tržby. Zamítne-li Finanční správa hlášení tržby, pak vám platbu zamítneme.

# Obecně k řešení na platební bráně ČSOB

Jaké jsou hlavní výhody řešení EET přes platební bránu ČSOB?
* EET nijak neomezuje existující platební funkce brány
* není nutné z e-shopu komunikovat přímo s Finanční správou 
* flexibilní řešení, které umožní předávat do systému Finanční správy všechny aktuálně platné parametry v EET hlášení
* připravenost na postupný náběh EET v různých segmentech maloobchodu a velkoobchodu - částka hlášené tržby není vázána na částku transakce, tj. je možné provádět platby, ze kterých pouze část podléhá hlášení do EET
* platební brána vyřeší všechny situace, které mohou v EET nastat, včetně generování kódů na účtenky při výpadku komunikace nebo systému EET, následného nahlášení během lhůty 48 hodin atd. 
* při vracení plateb přes platební bránu (např. z důvodu neodebrání, nebo vratky zboží) zajistí brána i odhlášení celé tržby, nebo její části
* v obchodnickém portálu má obchodník přehled o hlášeních EET, včetně možnosti vyexportovat si přehled v několika běžných datových formátech

## Jak probíhá hlášení tržby skrze platební bránu?

Při žádosti o zpracování platby obchodník připojí data pro hlášení tržby. Je to zejména rozpad tržby do daňových sazeb, protože touto informací brána dnes standardně nedisponuje. Platební brána ohlásí tržbu ihned po schválení platby, například vydavatelem karty. Obchodník tedy od banky dostane FIK jako součást potvrzení o schválení platby. 

## Kdo doručí klientovi účtenku při platbě v e-shopu?

Účtenku vytvoří a klientovi “předá” obchodník. Platební brána mu pro to poskytne všechny potřebné údaje. Účtenka může být jak papírová, tak elektronická a zákon způsob jejího předání neupravuje. Pokud tedy klient platí např. film v online video půjčovně, obchodník mu účtenku zašle nejspíše e-mailem (nebo jiným způsobem, v závislosti na tom, jak obchodník a klient komunikují). Je-li placena klasická objednávka zboží v e-shopu, obchodník může účtenku zaslat klasicky jako fakturu v krabici se zbožím. 

## Prodávám v cízí měně a na bráně používám službu multicurrency. Jak nahlásím tržbu?

Do EET se musí vše hlásit v korunách. Bez ohledu na měnu platební transakce tedy vyplňte do eAPI rozšíření pro EET částku tržby v Kč. Volba kurzu je v tomto případě zcela na vás, brána do konverze nijak nevstupuje. V praxi bude obchodník typicky volit svůj účetní kurz daného dne.

## Co EET na platební bráně neumí?

EET na platební bráně není univerzální EET kanál, ale slouží pouze pro hlášení tržeb souvisejících s platebními transakcemi, procesovanými platební branou. Hotovostní tržbu na prodejně tedy přes bránu nenahlásíte. Platební brána také hlásí všechny platby v bežném režimu, nepodporuje hlášení ve zjednodušeném režimu. 

## Mohu si EET na platební bráně nějak vyzkoušet?

Ano, eAPI rozšíření pro EET je dostupné i na iBráně. V odpovědi dostanete smyšlená data, protože naše iBrána není propojena s Finanční správou a stejně jako u testování plateb na iBráně vše končí na simulátoru. Jakmile budeme mít na straně e-shopu technicky funkční implementaci, můžete si EET vyzkoušet v produkčním prostředí (tj. již s použitím vašich autentizačních údajů pro EET, označení provozovny, pokladny atd.). V ověřovacích transakcích na produkčním prostředí nezapomeňte vyplnit "Příznak ověřovacího módu odesílání".

EET extension není zpřístupněna pro anonymní merchant id. Pro otestování extension je potřeba mít uzavřenou smlouvu s bankou a přidělené Merchant ID ve tvaru M1xxxxxxxx.

# Dostupnost služby a termíny

## Kdy bude služba dostupná?

Již nyní je zde na GitHubu ČSOB (Spouštění-služby-EET) dostupný popis služby a základních principů jejího fungování. Do 27.1.2017 zveřejníme kompletní technickou specifikaci nových funkcí rozhraní platební brány. 3. února bude EET dostupné v integračním prostředí brány, které slouží obchodníkům pro vývoj a testování spojení s platební bránou. 17.2. pak spustíme ostrý provoz vůči serverům finanční správy. 

## Dodržíte slibované termíny? 

ČSOB již nyní provozuje [EET na platebních terminálech](https://www.csob.cz/portal/podnikatele-firmy-a-instituce/produkty/ucty-a-platebni-styk/platebni-karty-a-akceptace-karet/elektronicka-evidence-trzeb), disponujeme tedy již kompletním a funkčním propojením s Finanční správou, řešením pro správu EET certifikátů obchodníků atd. Platební brána se bude k tomuto existujícímu řešení připojovat a proto jsme schopni EET spustit ve slibovaných termínech. 

## Co musí obchodník udělat pro používání služby EET na platební bráně?

V první řadě se musí obchodník registrovat na Finanční správě a získat tzv. autentizační údaje. Pokud již obchodník používá služby platební brány ČSOB, pak stačí jen naimplementovat do e-shopu rozšíření komunikačního rozhraní pro EET. 

# Transakční scénáře

## Co za mě EET na platební bráně vyřeší?

Platební brána řeší technickou integraci s Finanční správou, nahlášení všech autorizovaných platebních transakcí do EET a odhlašování tržeb v případě vratek plateb. V případě výpadku spojení zajistí generování kódů BKP, PKP a dodatečné nahlášení tržby online. Klíčovou vlastností systému je, že při standardním online hlášení tržby obdrží obchodník kód FIK společně s informací o autorizaci platební transakce.

## Co naopak musím udělat sám?

Prvotně se musíte zaregistrovat k EET, získat autentizační údaje. U Finanční správy si musíte v nastavení EET vytvořit provozovnu(y) a pokladnu(y). V běžném provozu musíte zejména vědět co všechno ve vašem podnikání podléhá EET a jak vyplnit hlášení. Platební brána poskytuje na svém API všechna pole, která je možné odeslat do systému Finanční správy, ale validuje jen vyplnění povinných polí. Do rozdělení DPH a dalších dat, k jejichž vyplnění je nutná znalost přesného kontextu transakce, platební brána nevidí. Musíte tedy vědět, jak a co do hlášení tržby vyplnit. Totéž samozřejmě platí i pro odhlašování transakcí, zejména při vracení plateb.

## Jak probíhá hlášení tržby skrze platební bránu?

Při žádosti o zpracování platby obchodník připojí data pro hlášení tržby. Je to zejména rozpad tržby do daňových sazeb, protože touto informací brána dnes standardně nedisponuje. Platební brána ohlásí tržbu ihned po schválení platby, například vydavatelem karty. Obchodník tedy od banky dostane FIK jako součást potvrzení o schválení platby. 

## Kdo doručí klientovi účtenku při platbě v e-shopu?

Účtenku vytvoří a klientovi “předá” obchodník. Platební brána mu pro to poskytne všechny potřebné údaje. Účtenka může být jak papírová, tak elektronická a zákon způsob jejího předání neupravuje. Pokud tedy klient platí např. film v online video půjčovně, obchodník mu účtenku zašle nejspíše e-mailem (nebo jiným způsobem, v závislosti na tom, jak obchodník a klient komunikují). Je-li placena klasická objednávka zboží v e-shopu, obchodník může účtenku zaslat klasicky jako fakturu v krabici se zbožím. 

## Co když zákazník zboží neodebere, nebo vrátí?

V takovém případě platební brána pro obchodníka zpracuje jak vratku samotné finanční transakce, tak odhlášení tržby z EET. Brána i při vratkách samozřejmě řeší i situaci, ve které se různě kombinují částky podléhající a nepodléhající EET. Více informací najdete v [popisu životního cyklu tržby](Životní-cyklus-tržby).

## Přijal jsem platbu kartou, zákazník vrátil zboží a dostal vratku hotově, nebo na účet. Jak platbu odhlásím? 

V takovém případě musíte platbu odhlásit jinak. Platební brána vám umožní odhlásit tržbu pouze při použití API funkce `payment/reverse` nebo `payment/refund`, případně ručně v aplikaci POS Merchant. Vratkou jinak než na kartu jste porušili obchodní podmínky akceptace platebních karet, které vyžadují vratku výhradně na kartu, ze které bylo placeno. Zbytečně se vystavujete reklamačním rizikům karetních transakcí a příště použijte pro vracení funkci `payment/refund`, nebo zadejte vratku ručně v systému POS Merchant.

## Co se děje když obchodník nahlásí tržbu špatně?

Pokud Finanční správa odmítne hlášení tržby (například proto, že obchodník uvede špatné identifikační údaje provozovny), platební brána okamžitě platbu stornuje a obchodník se dozví o důvodech zamítnutí hlášení tržby. Protože platba byla až do tohoto momentu zpracovávána v mezibankovních systémech a obchodníkovi nebyla bankou platba garantována, z pohledu obchodníka tržba neexistuje a obchodník není vystaven rizikům spojeným s realizací tržby bez nahlášení. 

# Nastavení služby a specifické situace v EET

## Co znamená provozovna a pokladna v EET? Jak nastavit při použití platební brány? 

Pro EET je principiálně nutné mít alespoň jednu provozovnu a jednu pokladnu. Číslo provozovny přiděluje Finanční správa, označení pokladny je na obchodníkovi. Řešení na platební bráně je z tohoto pohledu flexibilní. V každé transakci obchodník říká, pro jakou provozovnu a pokladnu chce tržbu nahlásit. Není tedy nutné bance žádné tyto údaje sdělovat a nechat nastavovat předem. Provozovnou ve významu pro Zákon o evidenci tržeb je URL e-shopu. Provozujete-li s jedním bankovním Merchant ID platební bránu pro více e-shopů (např. cz, sk a eu domény pro stejnou firmu, stejné IČO a stejné Merchant ID), můžete posílat s každou transakcí na platební bránu jiné ID provozovny.

## Jak nastavím provozovnu a pokladnu? 

Provozovnu a pokladnu můžete nastavovat pro každou transakci přes eAPI. Transakce na platební bráně tak nemusí být přiřazovány jen jedné provozovně, nebo jedné pokladně. Tuto funkci využijete např. v situaci, kdy jeden centrální systém inicializuje transakce, které jsou ve skutečnosti realizovány např. mobilními pokladnami. Jen si dejte pozor, že všechny provozovny mají platné ID, přidělené Finanční správou.

## Jaké brána používá číslo účtenky? Nevidím možnost jej nastavit přes API. 

Pořadové číslo účtenky přiděluje platební brána. Jedná se o sekvenční ID, které je jedinečné pro konkrétní ID obchodníka (Merchant ID), bez rozlišení číselných řad pro provozovny a pokladny. Pro přehlednost a následnou lidskou srozumitelnost se číslo účtenky sestává z roku, měsíce, příznaku zda je o hlášení nebo odhlášení a samotného sekvenčního ID.

## Co je při platbě kartou datum a čas přijetí tržby?

Datum a čas přijetí tržby vstupuje do výpočtu PKP, tedy kódu, který se uvádí na účtenku v případě, že se bráně nepodaří tržbu nahlásit v online režimu. V případě platby kartou je datum a čas přijetí tržby čas autorizace transakce, tedy datum a čas, ve kterém ČSOB obdržela od karetní asociace informaci o schválení transakce vydavatelem karty.

## Podporuje platební brána režimy zastoupení?

Ano, velice flexibilně a na úrovni transakce. Přímo v transakčním volání na API specifikujete DIČ pro vámi zvolený režim zastoupení, není tedy problém realizovat platby na bráně v zastoupení více subjektů. Stejně jako u provozoven a pokladen platí, že není třeba nic nastavovat v bance, vše se dynamicky nastavuje přes API na úrovni volání transakce.  