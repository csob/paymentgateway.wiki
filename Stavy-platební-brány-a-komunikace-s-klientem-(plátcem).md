### Platební brána 
Základní stav platební brány, ve kterém se nachází po přesměrování klienta od obchodníka. V levé části jsou údaje o obchodníkovi a nákupu, vpravo může klient zadat číslo karty, nebo vybrat platbu MasterCard Mobile. 

[[img/cz/features/brana-cz.png]]

***

### Zapamatované karty
Přijde-li klient s identifikací od obchodníka a již dříve si na bráně nechal zapamatovat kartu(y) pro platby u tohoto obchodníka, nezobrazí se mu základní formulář pro zadání karty, ale dostane na výběr ze zapamatovaných karet. Karty jsou seřazeny sestupně podle frekvence užívání u tohoto obchodníka. Karty, kterým vyprší platnost, se z brány automaticky nemažou, ale budou klientovi zobrazeny šedě s informací, že karta již není platná. Klient má možnost jakoukoli kartu (tj. i prošlou) nahradit nebo smazat (volby vlevo od karty). V případě náhrady si karta zachovává prioritu danou frekvencí používání. 

[[img/cz/features/ulozene-karty-cz.png]]

***

### Rozpoznání vydavatele a značky karty 
Jakmile klient zadá prvních šest číslic z karty, brána zobrazí značku karty (např. MasterCard) a pokud je bráně znám vydavatel karty, pak i jeho logo. Zadá-li klient kartu obchodníkem neakceptovanou (např. když obchodník neakceptuje DinersClub), je klient v tomto kroku upozorněn. 

[[img/cz/features/rozpoznani-vydavatele-cz.png]]

***

### Chyby před autorizací transakce 
Brána upozorní klienta na jakoukoli detekovatelnou chybu ještě před odesláním transakce do autorizace. Typicky se jedná o překlepy v číslu karty. Brána nedovolí zadání historického datumu. CVC kód v tomto kroku bohužel validovatelný není a udělá-li klient chybu, bude transakce odeslána ke zpracování (kde bude odmítnuta).

[[img/cz/features/in-line-chyba-cz.png]]

***

### Druhý pokus 
Odmítnutí platby z důvodu špatného CVC, blokované karty, nedostatku prostředků či bez udání důvodu vydavatelem karty nevede ke konci transakce a návratu do obchodu. Protože klient mohl opravdu jen udělat chybu v CVC, nebo má v ruce další kartu, kterou může použít, brána mu nabídne "druhý pokus". V případě blokované karty nebo nedostatku prostředků brána konkrétně informuje o problému, který nastal (ostatní stavy nejsou z bezpečnostních důvodů konkrétněji indikovány). Obrázek níže ukazuje situaci po pokusu zaplatit blokovanou kartou.  

[[img/cz/features/blokovana-karta-cz.png]]

***

### Info o platbě mimo bezprostřední transakční kontext
Občas se stane, že klient otevře platební stránku znovu - z historie, nebo na mobilu, když se mobilní browser automaticky refreshuje (bez vědomé akce klienta). Pokud transakce právě probíhá (tj. unitř časového rámce životnosti transakce na bráně), je zobrazen aktuální krok ve zpracování. Pokud však byla transakce již jakýmkoli způsobem na bráně zpracována (zaplaceno, odmítnuto nebo zrušeno klientem), pak je brána ještě běhěm několika následujících dní schopna zobrazit klientovi informaci o výsledku transakce. Obrázek ukazuje situaci po otevření již jednou úspěšně zaplacené platby. 

:heavy_exclamation_mark:_**Právě v těchto situacích brána používá kontaktní údaje podpory obchodníka. Věnujte proto, prosím, pozornost jejich přesnosti při předání bance.**_ 

[[img/cz/features/jiz-zpracovana-platba-cz.png]]

***

### Barvy obchodníka
Brána se pro Vás umí přebarvit. Barvy se společně s logem definují v systému ČSOB POS Merchant a více informací o barvách, jejich umístění a kombinacích najdete ve wiki - [Nastavení vlastního barevného schématu](https://github.com/csob/paymentgateway/wiki/Změna-barevného-schématu-brány).

[[img/cz/features/zmena-barevneho-schematu-cz.png]]

Všechny tyto stavy si můžete vyzkoušet na platební bráně naživo. Ihned a bez jakýchkoli závazků vůči bance. Pomocí [testovacích karet](https://github.com/csob/paymentgateway/wiki/Testovac%C3%AD-karty) v kombinaci s CVC kódem můžete z Vašeho testovacího prostředí řídit výsledky transakcí na bráně (tj. např. platbu odmítnout, nechat projít apod.). V naší [API dokumentaci](https://github.com/csob/paymentgateway/wiki/eAPI-v1-CZ) najdete návod jak si vygenerovat testovací bezpečnostní klíče a jak volat testovací bránu.