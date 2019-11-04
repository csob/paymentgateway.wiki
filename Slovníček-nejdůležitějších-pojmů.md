### 3D Secure
standard asociací Visa a MasterCard, vystupující pod komerčními názvy MasterCard SecureCode a Verified by Visa. Zajištuje vyšší bezpečnost online plateb kartami. 

### 3D Secure na straně vydavatele karty
Ověření platby u vydavatele karty, probíhá po přesměrování z platební brány na webové stránky vydavatele karty. Samotné ověření probíhá v prostředí České republiky nejčastěji formou zadání SMS kódu, zaslaného na kontaktní telefon držitele karty. Může ale probíhat i jinými způsoby. Ne všechny karty podporují 3D Secure na straně vydavatele - nicméně rozdíly ve zpracování transakcí pro obchodníka plně řeší platební brána a zpracování platby je z pohledu obchodníka shodné. 

### 3D Secure
Zabezpečení transakce pomocí dvoufaktorového ověření, kdy zákazník na platební bráně zadává číslo karty a vydavatel karty následně ověřuje transakci, např. zasláním SMS na mobilní telefon zákazníka nebo biometricky pomocí mobilní aplikace.

### API
Rozhraní mezi platební bránou a e-shopem, specifikované touto dokumentací.

### Banka
Československá obchodní banka, a.s., provozovatel služeb platební brány na [https://platebnibrana.csob.cz](https://platebnibrana.csob.cz).

### Banka obchodníka
viz banka

### Banka plátce
viz vydavatel karty

### Držitel karty
viz plátce 

### e-shop
Elektronický obchod provozovaný prostřednictvím WWW stránek nebo mobilní aplikace.

### Karta
Platební prostředek používaný plátcem, souhrnné označení pro kreditní, debetní, předplacené a charge karty.

### Košík
Všechny položky nákupu, kde součet cen položek včetně aplikovatelné DPH odpovídá hodnotě transakce 

### MasterPass
Peněženkové řešení asociace MasterCard umožňující platby kartou (resp. více kartami) zaregistrovanou do peněženky MasterPass bez zadávání údajů o kartě.

### Obchodník
Provozovatel e-shopu nebo mobilní aplikace, příjemce plateb od plátců.

### Objednávka
Objednávka a její interní označení v e-shopu, skládající se z položek košíku. Objednávka vzniká potvrzením košíku ze strany plátce. Jednou z možností, jak může být objednávka plátcem uhrazena, je transakce na platební bráně. Objednávka je plně řízena e-shopem, stejně jako přiřazení transakce k objednávce. Řízením objednávky na straně e-shopu se rozumí i změny stavu objednávky dle stavů transakce na platební bráně.  

### PCI DSS
Payment Card Industry Data Security Standard (více na www.pcistandard.cz).

### Platba
viz transakce 

### Plátce
Uživatel, který provedl nákup na e-shopu, uzavřel objednávku a chce ji zaplatit kartou.

### POS Merchant
Systém banky pro správu transakcí personálem obchodníka.

### Stav transakce
Jednoznačný status transakce v rámci jejího životního cyklu, definovaný platební bránou a v každý okamžik zjistitelný pro obchodníka pomocí API.

### Transakce
Při výběru zaplacení objednávky kartou vzniká přesměrováním plátce na platební bránu. Transakce je jednoznačně identifikována a řízena platební bránou v rámci definovaných stavů. 

### Transakce platební brány
viz transakce

### Vydavatel karty
Banka nebo jiná finanční instituce, která vede účet držitele karty, zajištuje zúčtování transakcí a během transakce provádí ověření držitele karty v rámci 3D Secure na straně vydavatele.

### Zákazník e-shopu
viz plátce