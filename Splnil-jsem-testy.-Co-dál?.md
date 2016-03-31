Pro přechod do produkčního prostředí při použití eAPI je potřeba udělat následující kroky

## 1. Změna url na kterou posíláte požadavky  
Adresa produkční platební brány je ve tvaru https://api.platebnibrana.csob.cz/

## 2. Vygenerování produkčního páru klíčů obchodníka  
    Na adrese [https://platebnibrana.csob.cz/keygen/](https://platebnibrana.csob.cz/keygen/) zadejte následující údaje:  
    Do pole merchant id vyplňte to své (bude ve M1MIPSxxxx nebo M1E3CBxxxx)  
    Do pole email vyplňte technický kontakt, který jste zadali při podpisu smlouvy  

    Privátní klíč (neobsahuje heslo) si uložte a použijte ho ve svém skriptu.  
    Veřejný klíč je nutné odeslat do systému platební brány, stiskem tlačítka "odeslat do banky".  

    V tento okamžik Vám přijde email s jednorázovým heslem. Nalogujte se do aplikace [Posmerchant](https://posman.csob.cz/posmerchant). Ve svém uživatelském profilu, v sekci klíče uvidíte právě vygenerovaný veřejný klíč, který potvrďte jednorázovým heslem z emailu. 

## 3. Nastavení veřejného klíče platební brány  
    Z adresy [klíče ke stažení](https://github.com/csob/paymentgateway/tree/master/keys) si uložte klíč mips_platebnibrana.csob.cz.pub a použijte ho ve svém skriptu jako veřejný klíč. Tento klíč je rovněž bez hesla.

## 4. Test spojení  
    Vyzkoušejte zavolat jednoduchou [echo](https://github.com/csob/paymentgateway/wiki/eAPI-1.5#getpost-httpsapiplatebnibranacsobczapiv15echo-) metodu pro ověření správného nastavení vašeho eshopu