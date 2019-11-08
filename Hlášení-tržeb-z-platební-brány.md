Základní funkcí elektronické evidence tržeb (dále EET) na platební bráně je hlášení tržby ke každé autorizované transakci kartou (resp. všemi platebními metodami, u kterých si obchodník nastaví, že je chce hlásit). Tato základní funkce je doplněna o poměrně složité řešení, jehož úkolem je postihnout v kontextu EET všechny situace, které mohou na platební bráně při zpracování transakcí nastat. Jsou to zejména:
* zrušení autorizace a odvolání platební transakce pokud Finanční správa odmítne hlášení tržby 
* podpora EET při uzavírání transakcí na nižší částku
* podpora odhlašování tržeb při odvolání transakcí a částečných i úplných vratkách plateb
* řešení pro dodatečné hlášení tržby v případě, že dojde k překročení mezní doby odezvy

Vzhledem k přetrvávajícím nejistotám ve výkladu zákona je navíc důležitou vlastností hlášení tržeb přes platební bránu načasování hlášení tržby. To probíhá bezprostředně po úspěšné autorizaci transakce, kód FIK je platební branou získán a následně sdělen obchodníkovi v momentě, kdy banka předává obchodníkovi informaci o úspěšné trasakci kartou a obchodníkovi vzniká tržba.

Platební brána odstiňuje obchodníka od komunikace s Finanční správou. Obchodník tak nemusí implementovat rozhraní, podepisování a generování kódů BKP a PKP - vše je zajištěno platební bránou. EET údaje obchodník do platební brány komunikuje pomocí [rozšíření rozhraní eAPI](koncept-API-rozšíření). Nové EET rozšíření je funkční pro eAPI ve verzích 1.6 a 1.7 (rozšíření nejsou ve verzi 1.0 a 1.5 podporována). Máte-li nyní implementováno eAPI 1.0 nebo 1.5 a chcete používat rozšíření pro EET, přejděte prosím na aktuální verzi eAPI v1.8. Všechny základní funkce jsou zpětně kompatibilní.

Při každém hlášení tržby (nebo odhlašování vratky) musí obchodník poskytnout platební bráně veškeré parametry pro nahlášení tržby (s výjimkou několika statických parametrů, kterými již banka disponuje v profilu obchodníka). Obchodník si proto musí být vědom toho, jaké jeho tržby podléhají EET a jaké údaje pro různé typy transakcí vyplňovat. Tento moment bohužel platební brána zjednodušit nedokáže. 

Výsledky hlášení tržby předává platební brána obchodníkovi společně s potvrzením transakce (v případě zamítnutí hlášení tržby Finanční správou obdrží obchodník informaci o důvodu zamítnutí). Údaje předané do e-shopu (obsahující zejména kódy BKP, FIK, resp. PKP) použije obchodník pro tvorbu účtenky. Způsob tvorby a doručení účtenky platební brána nijak neovlivňuje a tento krok si obchodník může zorganizovat dle svého uvážení. 

Platební brána je pro obchodníka poskytovatelem technické služby (podobně jako dodavatel EET pokladny). Hlášení tržeb přes platební bránu není žádnou formou pověření nebo zastoupení.