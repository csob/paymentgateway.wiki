## Co za mě EET na platební bráně vyřeší?

Platební brána řeší technickou integraci s Finanční správou, nahlášení všech autorizovaných platebních transakcí do EET a odhlašování tržeb v případě vratek plateb. V případě výpadku spojení zajistí generování kódů BKP, PKP a dodatečné nahlášení tržby online. Klíčovou vlastností systému je, že při standardním online hlášení tržby obdrží obchodník kód FIK společně s informací o autorizaci platební transakce.

## Co naopak musím udělat sám?

Prvotně se musíte zaregistrovat k EET, získat autentizační údaje. U Finanční správy si musíte v nastavení EET vytvořit provozovnu(y) a pokladnu(y). V běžném provozu musíte zejména vědět co všechno ve vašem podnikání podléhá EET a jak vyplnit hlášení. Platební brána poskytuje na svém API všechna pole, která je možné odeslat do systému Finanční správy, ale validuje jen vyplnění povinných polí. Do rozdělení DPH a dalších dat, k jejichž vyplnění je nutná znalost přesného kontextu transakce, platební brána nevidí. Musíte tedy vědět, jak a co do hlášení tržby vyplnit. Totéž samozřejmě platí i pro odhlašování transakcí, zejména při vracení plateb.

## Co EET na platební bráně neumí?

EET na platební bráně není univerzální EET kanál, ale slouží pouze pro hlášení tržeb souvisejících s platebními transakcemi, procesovanými platební branou. Hotovostní tržbu na prodejně tedy přes bránu nenahlásíte. Platební brána také hlásí všechny platby v bežném režimu, nepodporuje hlášení ve zjenodušeném režimu. 

## Které platby online musí být hlášeny do EET?

Z platebních metod nabízených platební branou ČSOB podléhají hlášení do EET běžná platba kartou, one-click platba kartou, MasterCard Mobile a MasterPass. EET nepodléhají platby platebními tlačítky ČSOB a ERA.

## Mohu si EET na platební bráně nějak vyzkoušet?

Ano, eAPI rozšíření pro EET je dostupné i na iBráně. V odpovědi dostanete smyšlená data, protože naše iBrána není propojena s Finanční správou a stejně jako u testování plateb na iBráně vše končí na simulátoru. Jakmile budee mít na straně e-shopu technicky funkční implementaci, můžete si EET vyzkoušet v produkčním prostředí (tj. již s použitím vašich autentizačních údajů pro EET, označení provozovny, pokladny atd.). V ověřovacích transakcích na produkčním prostředí nezapomeňte vyplnit "Příznak ověřovacího módu odesílání".

## Jak nastavím provozovnu a pokladnu? 

Provozovnu a pokladnu můžete nastavovat pro každou transakci přes eAPI. Transakce na platební bráně tak nemusí být přiřazovány jen jedné provozovně, nebo jedné pokladně. Tuto funkci využijete např. v situaci, kdy jeden centrální systém inicializuje transakce, které jsou ve skutečnosti realizovány např. mobilními pokladnami. Jen si dejte pozor, že všechny provozovny mají platné ID, přidělené Finanční správou.

## Jaké brána používá číslo účtenky? Nevidím možnost jej nastavit přes API. 

Pořadové číslo účtenky přiděluje platební brána. Jedná se o sekvenční ID, které je jedinečné pro konkrétní ID obchodníka (Merchant ID), bez rozlišení číselných řad pro provozovny a pokladny. 

## Co je při platbě kartou datum a čas přijetí tržby?

Datum a čas přijetí tržby vstupuje do výpočtu PKP, tedy kódu, který se uvádí na účtenku v případě, že se bráně nepodaří tržbu nahlásit v online režimu. V případě platby kartou je datum a čas přijetí tržby čas autorizace transakce, tedy datum a čas, ve kterém ČSOB obdržela od karetní asociace informaci o schválení transakce vydavatelem karty.

## Přijal jsem platbu kartou, zákazník vrátil zboží a dostal vratku hotově, nebo na účet. Jak platbu odhlásím? 

V takovém případě musíte platbu odhlásit jinak. Platební brána vám umožní odhlásit tržbu pouze při použití API funkce `payment/reverse` nebo `payment/refund`, případně ručně v aplikaci POS Merchant. Vratkou jinak než na kartu jste porušili obchodní podmínky akceptace platebních karet, které vyžadují vratku výhradně na kartu, ze které bylo placeno. Zbytečně se vystavujete reklamačním rizikům karetních transakcí a příště použijte pro vracení funkci `payment/refund`, nebo zadejte vratku ručně v systému POS Merchant.