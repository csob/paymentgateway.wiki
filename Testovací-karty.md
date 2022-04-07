**POZOR: Tyto karty jsou určeny pouze pro použití na integračním prostředí platební brány (autorizace oproti simulátoru). V případě, že se použije číslo karty, které není v seznamu testovacích karet, je autorizace zamítnuta.**

Hledáte-li způsob, jak provést testovací transakce vyžadované bankou po uzavření smlouvy pro aktivaci plateb ve vašem e-shopu, použijte prosím [tento postup testovacího scénáře](Přechod-do-produkčního-prostředí) a pro něj vyhrazené karty.  

***

V rámci integračního prostředí provádí platební brána u testovacích karet ověření oproti simulátoru VISA/Mastercard directory serveru - detekuje, zda je zadaná testovací karta 3DS. Pro 3DS karty se provádí následná simulace autentizace oproti serveru vydavatelské banky (simulace zadání SMS kódu nebo zadání hesla). Pokud se použije karta, která není 3DS anebo 3DS servery neběží, provádí se pouze autorizace platby. 

Výsledek 3DS autentizace závisí na zvoleném čísle testovací karty, pokud 3DS autentizace proběhne úspěšně, je následná autorizace platby závislá pouze na zadaném CVC/CVV kódu.

## Testovací VISA karty (3DS1)

| Číslo karty | Popis
|:-:|---
|**4125010001000208**|3DS VISA karta. Simulace **úspěšné** autentizace uživatele. Pokračuje se do autorizace (odpověnost za případný fraud je na straně vydavatelské banky).
|4140920001000209|3DS VISA karta. Simulace **neúspěšné** autentizace uživatele. Uživatel má možnost zadat jinou kartu nebo zaplatit jiným způsobem.
|4154610001000225|3DS VISA karta. Simulace **neúplné** autentizace uživatele. Pokračuje se do autorizace (odpověnost za případný fraud je na straně platební brány).
|4154610001000217|3DS VISA karta. Simulace chyby na straně 3DS serveru vydavatelské banky. Uživatel má možnost zadat jinou kartu nebo zaplatit jiným způsobem.
|**4154610001000209**|VISA karta **bez 3DS oveření**. Nepokračuje se do autorizace. Původně sloužila tato karta pro otestování autorizace bez provedené autentizace, nyní tato možnost není povolena.
|4154610001000308|VISA karta. Simulace nefunkčnosti VISA Directory serveru. Pokračuje se do autorizace.
|4154610001000407|VISA karta. Simulace chybné odpovědi VISA Directory serveru. Pokračuje se do autorizace.

## Testovací MasterCard karty (3DS1)

| Číslo karty | Popis
|:-:|---
|**5168440001000202**|3DS MC karta. Simulace **úspěšné** autentizace uživatele. Pokračuje se do autorizace (odpověnost za případný fraud je na straně vydavatelské banky).
|5402980001000211|3DS MC karta. Simulace **neúspěšné** autentizace uživatele. Uživatel má možnost zadat jinou kartu nebo zaplatit jiným způsobem.
|5542860001000232|3DS MC karta. Simulace **neúplné** autentizace uživatele. Pokračuje se do autorizace (odpovědnost za případný fraud je na straně platební brány).
|5542860001000216|3DS MC karta. Simulace chyby na straně 3DS serveru vydavatelské banky. Uživatel má možnost zadat jinou kartu nebo zaplatit jiným způsobem.
|**5542860001000224**|MC karta **bez 3DS oveření**. Nepokračuje se do autorizace. Původně sloužila tato karta pro otestování autorizace bez provedené autentizace, nyní tato možnost není povolena.
|5542860001000323|MC karta. Simulace nefunkčnosti MC Directory serveru. Pokračuje se do autorizace.
|5542860001000422|MC karta. Simulace chybné odpovědi MC Directory serveru. Pokračuje se do autorizace.

## Testovací DINERS karty

| Číslo karty | Popis
|:-:|---
|30569309025904|DINERS karta (bez 3DS ověření)
|38520000023237|DINERS karta (bez 3DS ověření)

## Testovací karty pro platbu na klik

| Číslo karty | Popis
|:-:|---
|**5332290001000202**|Určeno pro test zamítnutí platby (z jakéhokoli důvodu, např. nedostatek prostředků) při volání `payment/recurrent` (eAPI v1 a v1.5) nebo `payment/oneclick/start` (eAPI v1.6, v1.7). Test proveďte tak, že nejprve kartu zaregistrujete pro příslušného klienta e-shopu pro prvotní platbu (tato transakce bude autorizována). Následně použijte kartu pro platbu na klik a ověřte, že e-shop korektně zpracuje zamítavou odpověď z brány.

## Testovací karty dle regionů a vydavatelů

| Číslo karty | Popis
|:-:|---
|**4407520211155310**|Určeno pro test restrikce akceptace na ČSOB karty. Tuto kartu použijí při testování jen ti obchodníci, kteří chtějí akceptovat pouze karty ČSOB. Většiny obchodníků se proto tento test netýká. 
|**4550550001000207**|Určeno pro test restrikce karty vydané v České republice a na Slovensku. Tuto kartu použijí při testování pouze obchodníci, kteří chtějí akceptovat pouze karty vydané v ČR a SR. Karta simuluje kartu vydanou v jiné evropské zemi. 
|**4543320001000205**|Určeno pro test restrikce karty vydané mimo Evropu. Karta simuluje kartu vydanou v USA.


## Pravidla pro autorizace transakcí 

### Hodnota CVC/CVV

| CVC/CVV | Popis
|:-:|---
| 200|obecné zamítnutí
| 300|nedostatek prostředků
| 400|blokovaná karta
| 500|simulace technické chyby autorizace (zobrazení výsledku až po uplynutí timeoutu cca 30 sekund)
| xxx|jakákoli hodnota mimo výše uvedené znamená **úspěšnou autorizaci** v případě použití testovacích karet uvedených výše

### Hodnota expirace karty

Lze zadat jakoukoli platnou, neexpirovanou kombinaci MM/RR. Hodnota nemá vliv na autorizaci.