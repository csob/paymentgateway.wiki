Jednou z výhod peněženky MasterPass pro klienty, kteří se neradi registrují v e-shopech, je možnost předat údaje z peněženky MasterPass. Odpadá tak ruční zadávání dodacích údajů do e-shopu. 

### Typy dat předávaných z peněženky

MasterPass neobsahuje konkrétní a pevný set údajů. V praxi tedy záleží zejména na tom, které údaje klient ve své peněžence vyplnil. Kompletně vyplněná peneženka dle aktuálních možností MasterPass obsahuje tyto údaje:

1. kontaktní údaje
1. fakturační adresu
1. doručovací adresu (která obsahuje kontakty na příjemce objednávky, které mohou být jiné, než v kontaktních údajích - bod 1)
1. údaje o členství ve věrnostním programu

Struktura předávaných dat je popsána ve specifikaci eAPI v1.7. Věnujte, prosím, pozornost i dalším souvislostem:
* z peněženky může přijít dodací adresa a/nebo fakturační adresa (je proto v e-shopu třeba ošetřit všechny tři situace)
* adresy mohou obsahovat pro ČR netypické prvky adres a kontaktních údajů (např. prostřední jméno, stát v US slova smyslu)

### Použití simulátoru pro testování integrace

Náš simulátor MasterPassu na testovací platební bráně vám umožní tyto situace otestovat. Při testovacích platbách si vyzkoušejte různé kombinace dostupných adres - je možné simulovat vyplnění pouze jednoho typu adresy, nebo naopak obou atd.

### Osobní údaje
Pokud jsou v peněžence vyplněna data, považovaná v EU a ČR za osobní údaje, nejsou tato data do e-shopu předávána (zejména datum narození a číslo občanského průkazu).