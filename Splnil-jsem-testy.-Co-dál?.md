Pro přechod do produkčního prostředí při použití eAPI je potřeba udělat následující kroky

### 1. Změna url na kterou posíláte požadavky  
Adresa produkční platební brány je ve tvaru https://api.platebnibrana.csob.cz/

### 2. Vygenerujte si nové klíče a zaveďte je do vašeho systému 

Nejdříve vyměňte veřejný klíč platební brány. Nový si [stáhněte zde z Gitu](https://github.com/csob/paymentgateway/tree/master/). 

Svou vlastní dvojici klíčů si vygenerujte na [https://platebnibrana.csob.cz/keygen/](https://platebnibrana.csob.cz/keygen/). Jako e-mail zadejte technický kontakt, který jste uvedli při podpisu dodatku ke smlouvě. Jako Merchant ID uveďte ID, které vidíte v přehledu platebních bran systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) v prvním sloupci zleva (začíná vždy M1MIPS a následují 4 číslice). Privátní klíč se uloží do souboru na vašem počítači, veřejný klíč se odešle zabezpečeným kanálem na platební bránu. Privátní klíč zaveďte do svého systému (je bez hesla), nový veřejný klíč potvrďte v systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) pomocí jednorázového kódu, který vám přijde na kontaktní e-mail.

### 3. Nastavení veřejného klíče platební brány  
    Z adresy [klíče ke stažení](https://github.com/csob/paymentgateway/tree/master/keys) si uložte klíč mips_platebnibrana.csob.cz.pub a použijte ho ve svém skriptu jako veřejný klíč. Tento klíč je rovněž bez hesla.

### 4. Test spojení  
    Vyzkoušejte zavolat jednoduchou [echo](https://github.com/csob/paymentgateway/wiki/eAPI-1.5#getpost-httpsapiplatebnibranacsobczapiv15echo-) metodu pro ověření správného nastavení vašeho eshopu