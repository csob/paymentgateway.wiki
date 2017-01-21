Tržba, zpracovávaná platební bránou, prochází stejně jako platba svým životním cyklem. Životní cyklus platby a tržby je odlišný, nicméně oba životní cykly jsou provázané. Ve většině případů platí, že změny v životním cyklu platby dávají impulzy ke změnám v životním cyklu tržby. Pouze v jednom případě (když se nepodaří nahlásit tržbu z důvodu chyby v hlášení) ovlivňuje událost v životním cyklu tržby samotnou platbu (je provedena okamžitá vratka transakce a platba zamítnuta).

## Stavy životního cyklu tržby, evidované prostřednictvím platební brány

Tržba ve svém životním cyklu nabývá následujících stavů, které jsou také komunikovány obchodníkovi spolu s výsledkem platby a při volání `payment/status`:

| ID | Stav v životním cyklu | Význam | Poznámka
|:-:|:-:|---|---
|**E1** | Tržba založena | Na platební bráně byla založena platební transakce (voláním `payment/init`) a z údajů v EET extension k ní vznikla i tržba
|**E2** | Odeslán první pokus o nahlášení | Po autorizaci transakce se platební brána pokusila nahlásit tržbu do systému Finanční správy
|**E3** | Tržba nahlášena online | Kýžený výsledek – tržba nahlášena online bez problémů | Výsledek pozitivního průchodu, předpoklad pro většinu transakcí / tržeb
|**E4** | Tržba evidována offline | Do timeoutu nepřišla na bránu odpověd. Platební brána předala obchodníkovi BKP, PKP a bude se snažit tzžbu nahlásit během následujících 48 hodin.
|**E5** | FS odmítla hlášení tržby | Obchodník odeslal špatné EET parametry | Nejtypičtější situace budou nezaregistrované provozovny a pokladny.
|**E6** | Tržba evidována offline a odeslána online během 48 hodin | Opakované hlášení se podařilo a tržba byla přijata serverem Finanční správy
|**E7** | Tržba evidována offline a NEodeslána online během 48 hodin | EET je dlouhodobě nedostupné | Může nastat z důvodu extrémního výpadku systému Finanční správy, síťové infrastruktury apod. Tento stav musí obchodník řešit manuálně.
|**E8** | Odeslán pokus o odhlášení | Obchodník nebo platební brána inicioval(a) částečné nebo úplné odhlášení tržby z EET
|**E9** | Tržba odhlášena online | Kýžený výsledek odhlášení – vše proběhlo bez problémů a online | Výsledek pozitivního průchodu, předpoklad pro většinu vratek / odvolání transakcí / odhlášek tržeb.
|**E10** | FS odmítla odhlášení tržby |
|**E11** | Odhlášení evidováno offline | Do timeoutu nepřišla na bránu odpověd. Platební brána předala obchodníkovi BKP, PKP a bude se snažit tzžbu odhlásit tržbu během následujících 48 hodin.
|**E12** | Odhlášení evidováno offline a odesláno online během 48 hodin | Opakovaný(é) pokus(y) o odhlášení se podařil(y) a odhláška byla přijata serverem Finanční správy.
|**E13** | Odhlášení evidováno offline a NEodesláno online během 48 hodin | EET je dlouhodobě nedostupné | Může nastat z důvodu extrémního výpadku systému Finanční správy, síťové infrastruktury apod. Tento stav musí obchodník řešit manuálně.
|**E14** | Tržba nenahlášena z důvodu opuštění platební transakce | Klient nedokončil transakci, žádné hlášení tržby neproběhlo
|**E15** | Tržba nenahlášena z důvodu zamítnutí platební transakce | Autorizace transakce zamítnuta, žádné hlášení tržby neproběhlo

## Průchod tržby životním cyklem

Průchod životním cyklem tržby lze znázornit na následujícím schématu. Čeveně jsou označeny změny v životním cyklu platební transakce, které iniciují přechody mezi stavy v životním cyklu stavů EET tržby. 

[[img/eet/cz/eet-lc-cz.png | height=1100px]]

## Konkrétní dopady životního cyklu tržby a stavů tržby na implementaci v e-shopu

Pro vaši implementaci jsou důležité zejména následující souvislosti:

1. Nedokonči-li klient platbu, nebo platba není z jakéhokoli důvodu autorizována, platební brána nekontaktuje Finanční správu.
2. Odmítne-li Finanční správa hlášení tržby, platební transakci okamžitě zrušíme (odvoláme, se stejným výsledkem jako kdyby obchodník volal `payment/reverse` - tj. klientovi se uvolní blokace na kartě a transakci nikdy neuvidí na výpisu). Z odpovdědi platební brány se obchodník dozví důvod zamítnutí hlášení tržby. 
Nepodaří-li se tržbu nahlásit z důvodu nemožnosti komunikovat s Finanční správou, předá brána obchodníkovi kódy BKP a PKP, které jsou určeny na účtenku. Následně se brána snaží tržbu nahlásit online. Doporučujeme volat jednou za dvě hodiny `payment/status`, ze kterého se dozvíte nejen stav hlášení tržby, ale i FIK (jakmile se tržbu podaří nahlásit online).
1. Chcete-li odvolat, či vrátit platbu (ať již úplně, nebo částečně), je nutné k volání připojit EET rozšíření a vyplnit všechny povinné parametry pro hlášení tržby. Jediným rozdílem je záporná celková částka. Nebude-li celková částka u volání EET rozšíření s funkcemi `payment/reverse` a `payment/refund` záporná, brána takové volání odmítne.
1. FIK, případně BKP a PKP nedostanete při volání `payment/refund` okamžitě, ale se zpožděním. Toto zpoždění může být až několik dnů, v závislosti na prověřování žádosti o vratku v bance. I v tomto případě je tak třeba volat `payment/status`. Z pohledu EET není toto chování problém, protože voláním `payment/refund` obchodník podává žádost o provedení vratky, která je bankou potvrzena teprve přechodem platební transakce ze stavu 9 (zpracování vrácení) do stavu 10 (platba vrácena). V okamžiku potvrzení bankou a zpracování vratky je provedeno odhlášení tržby a získán FIK.
1. Nepoužíváte-li automatickou uzávěrku transakcí (pomocí parametru `"closePayment": false`, např. proto, že autorizujete na předpokládanou částku nákupu, ve kterém je zboží na váhu a finální částka může být nižší), musíte při uzavření transakce na nižší částku funkcí `payment/close` platební bráně předat i odhlášku části tržby, která tvoří rozdíl mezi původně autorizovanou částkou a částkou, na kterou transakci skutečně uzavíráte. Platební brána si tento rozdíl do odhlášení tržby nemůže dopočítat sama, protože nezná DPH detaily a může se také stát, že rozdíl mezi autorizovanou a uzavíranou částkou nepodléhá hlášení do EET.
1. Nepoužíváte-li automatickou uzávěrku transakcí a transakce zůstane neuzavřená déle než 7 dní, platební brána nejen zruší platební transakci, ale i sama odhlásí celou tržbu. Pro odhlášení brána použije přesně ty údaje, které jste poskytli pro hlášení.
