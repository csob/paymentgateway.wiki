Tržba, zpracovávaná platební bránou, prochází stejně jako platba svým životním cyklem. Životní cyklus platby a tržby je odlišný, nicméně oba životní cykly jsou provázané. Ve většině případů platí, že změny v životním cyklu platby dávají impulzy ke změnám v životním cyklu tržby. Pouze v jednom případě (když se nepodaří nahlásit tržbu z důvodu chyby v hlášení) ovlivňuje událost v životním cyklu tržby samotnou platbu (je provedena okamžitá vratka transakce a platba zamítnuta).

## Stavy životního cyklu tržby, evidované prostřednictvím platební brány

Tržba ve svém životním cyklu nabývá následujících stavů, které jsou také komunikovány obchodníkovi spolu s výsledkem platby a při volání `payment/status`:

| ID | Stav v životním cyklu | Význam
|:-:|:-:|---
|**E1** | Tržba založena | Na platební bráně byla založena platební transakce (voláním `payment/init`) a z údajů v EET extension k ní vznikla i tržba.
|**E2** | Odeslán první pokus o nahlášení | Po autorizaci transakce se platební brána pokusila nahlásit tržbu do systému Finanční správy.
|**E3** | Tržba nahlášena online | Kýžený výsledek – tržba nahlášena online bez problémů.
|**E4** | Tržba evidována offline | Do timeoutu nepřišla na bránu odpověď. Platební brána předala obchodníkovi BKP, PKP a bude se snažit tržbu nahlásit během následujících 48 hodin.
|**E5** | Finanční správa odmítla hlášení tržby | Obchodník odeslal špatné EET parametry.
|**E6** | Tržba evidována offline a odeslána online během 48 hodin | Opakované hlášení se podařilo a tržba byla přijata serverem Finanční správy.
|**E7** | Tržba evidována offline a NEodeslána online během 48 hodin | EET je dlouhodobě nedostupné.
|**E8** | Odeslán pokus o odhlášení | Obchodník nebo platební brána inicioval(a) částečné nebo úplné odhlášení tržby z EET.
|**E9** | Tržba odhlášena online | Kýžený výsledek odhlášení – vše proběhlo bez problémů a online | Výsledek pozitivního průchodu, předpoklad pro většinu vratek / odvolání transakcí / odhlášek tržeb.
|**E10** | Finanční správa odmítla odhlášení tržby | Obchodník odeslal špatné EET parametry.
|**E11** | Odhlášení evidováno offline | Do timeoutu nepřišla na bránu odpověď. Platební brána předala obchodníkovi BKP, PKP a bude se snažit tržbu odhlásit během následujících 48 hodin.
|**E12** | Odhlášení evidováno offline a odesláno online během 48 hodin | Opakovaný(é) pokus(y) o odhlášení se podařil(y) a odhláška byla přijata serverem Finanční správy.
|**E13** | Odhlášení evidováno offline a NEodesláno online během 48 hodin | EET je dlouhodobě nedostupné.
|**E14** | Tržba nevznikla | Platební transakce skončila před zařazením do zúčtování, např. z důvodu opuštění platby zákazníkem, návratem do e-shopu nebo vypršením sedmidenní lhůty pro zařazení transakce do zúčtování.

## Průchod tržby životním cyklem

Průchod životním cyklem tržby lze znázornit na následujícím schématu. Červeně jsou označeny [změny v životním cyklu platební transakce](Průběh-platby#trx-life-cycle), které iniciují přechody mezi stavy v životním cyklu stavů EET tržby. 

<p align="center">
[[img/eet/cz/eet-lc-cz.png | height=850px]]
</p>

## Konkrétní dopady životního cyklu tržby a stavů tržby na implementaci v e-shopu

Pro vaši implementaci jsou důležité zejména následující souvislosti:

1. Nedokončí-li zákazník platbu, platba není z jakéhokoli důvodu autorizována nebo platbu nezařadíte do zúčtování, pak platební brána nekontaktuje Finanční správu (v těchto případech nedojde k podání příkazu plátcem prostřednictvím příjemce).

1. Odmítne-li Finanční správa hlášení tržby, platební transakci okamžitě zrušíme (odvoláme, se stejným výsledkem jako kdyby obchodník volal `payment/reverse` - tj. zákazníkovi se uvolní blokace na kartě a transakci nikdy neuvidí na výpisu). Z odpovědi platební brány se obchodník dozví důvod zamítnutí hlášení tržby. Protože nedošlo k zařazení platby do zúčtování (tj. nedošlo k podání příkazu plátcem prostřednictvím příjemce), obchodník se nevystavuje rizikům plynoucím z nenahlášení tržby řádně a včas.

1. Nevrátí-li se zákazník během doby životnosti transakce z brány do e-shopu, zavolejte si `payment/status`, kterým zjistíte stav platby. Pokud došlo u zákazníka např. k problémům s připojením a nepodařilo se mu po úspěšné transakci vrátit do e-shopu, platební brána i přesto nahlásila tržbu a vytvořila účtenku ve formě datové věty. Voláním výše uvedeného statusu si účtenku stáhnete, spustíte aktivity související s dokončením objednávky v e-shopu a předáte u vás obvyklým způsobem účtenku zákazníkovi.

1. Nepodaří-li se tržbu nahlásit z důvodu nemožnosti komunikovat s Finanční správou, předá brána obchodníkovi kódy BKP a PKP, které jsou určeny na účtenku. Následně se brána snaží tržbu nahlásit online. Doporučujeme volat jednou za dvě hodiny `payment/status`, ze kterého se dozvíte nejen stav hlášení tržby, ale i FIK (jakmile se tržbu podaří nahlásit online).

1. Chcete-li vrátit platbu (ať již úplně, nebo částečně - např. z důvodu vrácení zboží), je nutné k volání `payment/refund` připojit EET rozšíření a vyplnit všechny povinné parametry pro hlášení tržby. Jediným rozdílem je záporná celková částka. Nebude-li celková částka u volání EET rozšíření u `payment/refund` záporná, brána takové volání odmítne.

1. FIK, BKP a případně PKP nedostanete při volání `payment/refund` okamžitě, ale se zpožděním. Toto zpoždění může být až několik dnů, v závislosti na prověřování žádosti o vratku v bance. I v tomto případě je tak třeba volat `payment/status` a zjišťovat si stav zpracování vratky. Z pohledu EET není toto chování problém, protože voláním `payment/refund` obchodník podává žádost o provedení vratky, která je bankou potvrzena teprve po zařazení vratky do zúčtování. V okamžiku potvrzení bankou (tj. při přechodu platební transakce ze stavu 9 (zpracování vrácení) je provedeno odhlášení tržby a je získán FIK. Teprve následně je vratka zařazena do zúčtování (přechází do stavu 10 - platba vrácena). Dojde-li k odmítnutí hlášení Finanční správou, platební brána vratku nezpracuje.

1. Nepoužíváte-li automatické zařazení transakcí do zúčtování (pomocí parametru `"closePayment": false`, např. proto, že autorizujete na předpokládanou částku nákupu, ve kterém je zboží na váhu, a finální částka může být nižší), musíte při zakládání transakce na bráně (operace `payment/init`) poskytnout bráně údaje pro hlášení tržby ve stejné podobě jako při automatickém zařazování do zúčtování. Následně při uzavření transakce na nižší částku operací `payment/close` platební bráně předat údaje pro nahlášení tržby, které odpovídají konečné ceně nákupu. Budete-li zařazovat do zúčtování transakci na stejnou částku jako je částka autorizace v `payment/init`, pak nemusíte data EET rozšíření posílat. Brána použije data z volání `payment/init`. Pokud přesto EET data pošlete, použije brána pro hlášení tržby data z volání `payment/close` a na původní EET data z volání `payment/init` nebude brát ohled.

1. Nepoužíváte-li automatické zařazování transakcí do zúčtování a transakce zůstane nepotvrzená déle než 7 dní, platební brána zruší platební transakci. K hlášení tržby nedojde.

1. Nepodaří-li se bráně nahlásit tržbu ani během 48 hodin od vygenerování offline kódů BKP a PKP, musí situaci řešit obchodník sám. Tato situace může nastat z důvodu extrémního výpadku systému Finanční správy (dále jen FS), síťové infrastruktury apod. 