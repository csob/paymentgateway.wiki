**3D Secure** - standard asociací Visa a MasterCard, vystupující pod komerčními názvy MasterCard SecureCode a Verified by Visa. Zajištuje vyšší bezpečnost online plateb kartami. 

**3D Secure na straně vydavatele karty** - ověření platby u vydavatele karty, probíhá po přesměrování z platební brány na webové stránky vydavatele karty. Samotné ověření probíhá v prostředí České republiky nejčastěji formou zadání SMS kódu, zaslaného na kontaktní telefon držitele karty. Může nicméně probíhat i jinými způsoby. Ne všechny karty podporují 3D Secure na straně vydavatele - rozdíly nicméně obchodníkovi plně řeší platební brána a zpracování platby je z pohledu obchodníka shodné. 

**3D Secure na straně platební brány** - zabezpečení platby v podobě zadávání citlivých platebních údajů držitelem karty nikoli obchodníkovi, ale přímo do webové stránky banky obchodníka. Tímto způsobem zadávání údajů zabraňuje 3D Secure standard zneužití citlivých platebních údajů obchodníkem.

**API** - rozhraní mezi platební bránou a e-shopem, specifikované touto dokumentací

**Banka** - Československá obchodní banka, a.s., provozovatel služeb platební brány na https://platebnibrana.csob.cz

**Banka obchodníka** - viz banka

**Banka plátce** - viz vydavatel karty

**Držitel karty** - viz plátce 

**e-shop** - elektronický obchod provozovaný prostřednictvím WWW stránek nebo mobilní aplikace

**Karta** - platební nástroj používaný plátcem,  souhrnné označení pro kreditní, debetní, předplacené a charge karty 

**Košík** - všechny položky nákupu, kde součet cen položek včetně aplikovatelné DPH odpovídá hodnotě transakce 

**MasterPass** - peněženkové řešení asociace MasterCard, umožňující platby kartou (resp. více kartami), zaregistrovanou do peněženky MasterPass, bez zadávání údajů o kartě

**Obchodník** - provozovatel e-shopu, příjemce plateb od plátců

**Objednávka** - objednávka a její interní označení v e-shopu, skládající se z položek košíku. Objednávka vzniká potvrzením košíku ze strany plátce. Jednou z možností, jak může být objednávka plátcem uhrazena, je transakcí na platební bráně. Objednávka je plně řízena e-shopem, stejně jako přiřazení transakce objednávce. Řízením objednávky na straně e-shopu se rozumí i změny stavu objednávky dle stavů transakce na platební bráně.  

**PCI DSS** - Payment Card Industry Data Security Standard (více na www.pcistandard.cz)

**Platba** - viz transakce 

**Plátce** - uživatel, který provedl nákup na e-shopu, uzavřel objednávku a chce ji zaplatit kartou

**POS Merchant** - systém banky pro správu transakcí personálem obchodníka

**Stav transakce** - jednoznačný status transakce v rámci jejího životního cyklu, definovaný platební bránou a v každý okamžik zjistitelný pro obchodníka pomocí API

**Transakce** - při výběru zaplacení objednávky kartou vzniká přesměrováním plátce na platební bránu. Transakce je jednoznačně identifikována a řízena platební bránou v rámci definovaných stavů. 

**Transakce platební brány** - viz transakce.

**Vydavatel karty** - banka nebo jiná finanční instituce, která vede účet držitele karty, zajištuje zúčtování transakcí a během transakce provádí ověření držitele karty v rámci 3D Secure na straně vydavatele 

**Zákazník e-shopu** - viz plátce