<p align="center">
[[/img/eet/etrzbylogo.jpg | height=200px]]
</p>

Platební brána ČSOB nabízí akceptaci platebních karet, které jsou (bez ohledu na provedení transakce v prostředí platebního terminálu nebo eCommerce) jednou z platebních metod, podléhajících hlášení tržeb do EET. V souvislosti s náběhem druhé vlny EET k 1.3.2017 jsme na platební bráně aktivovali EET pro platební metody, akceptované platební bránou ČSOB. Služba EET na platební bráně doplní [již existující řešení EET pro platební terminály (POS)](https://www.csob.cz/portal/podnikatele-firmy-a-instituce/produkty/ucty-a-platebni-styk/platebni-karty-a-akceptace-karet/elektronicka-evidence-trzeb), které ČSOB úspěšně provozuje již od spuštění EET v prosinci 2016.

EET řešení na platební bráně zajistí hlášení tržeb uskutečněných platebními metodami, které si sám obchodník zvolí k nahlášení (řešení je tedy univerzální a nevztahuje se jen na platební karty). Součástí zpracování vratky platební transakce na platební bráně je možnost odhlášení části, nebo celé tržby.

EET řešení platební brány ČSOB je plně v souladu se [Zákonem](http://www.etrzby.cz/assets/cs/prilohy/sb0043-2016(12).pdf) o evidenci tržeb, [Metodikou k evidenci tržeb](http://www.etrzby.cz/assets/cs/prilohy/Metodika-k-evidenci-trzeb_v1.0.pdf) i [stanoviskem](http://www.etrzby.cz/cs/novinky_Stanovisko-GFR-k-online-platbam) Generálního finančního ředitelství k online platbám. Více informací najdete v [častých otázkách k EET](Časté-otázky-k-EET#kdy-platebn%C3%AD-brána-hlás%C3%AD-tržbu-finančn%C3%AD-správě).

## Technické řešení a implementace do e-shopu

Technicky je podpora EET řešena pomocí eAPI rozšíření, které staví na [konceptu rozšíření](eAPI-1.6-koncept-rozsireni), představeném v eAPI v1.6. EET rozšíření je dostupné pro eAPI ve verzích 1.6 a vyšší. Před začátkem implementace si, prosím, přečtěte i [popis životního cyklu tržby](Životn%C3%AD-cyklus-tržby) na platební bráně a [obecný popis fungování služby](Hlášen%C3%AD-tržeb-z-platebn%C3%AD-brány), jehož součástí je i popis případů užití v konkrétních situacích, se kterými se během hlášení tržeb setkáte (nejen hlášení a vratka, ale i některé situace specifické pro transakce kartami na platební bráně). Samotnou technickou specifikaci EET rozšíření pak najdete [zde](Specifikace-API-roz%C5%A1%C3%AD%C5%99en%C3%AD-pro-EET).

## Testování 

Testovací prostředí platební brány (_iBrána_) umožňuje samozřejme i otestování vaší EET implementace. Přesný návod najdete [zde](Testov%C3%A1n%C3%AD-EET-a-p%C5%99echod-do-produkce).