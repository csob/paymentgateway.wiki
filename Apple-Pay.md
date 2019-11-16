##  Apple Pay na webu a v mobilních iOS & iPadOS aplikacích

Apple Pay je známá zejména z bezkontaktních plateb na platebních terminálech, kde lze platit telefonem nebo hodinkami Apple Watch. Kartami, které si uživatelé zavedou do iPhonu, iPadu a Apple Watch je možné platit i online. Platební brána ČSOB je nově připravena na zpracování online plateb Apple Pay. Platba se odehrává přímo v e-shopu (na webu nebo v nativní mobilní iOS aplikaci), aniž by zákazník odcházel na platební bránu. Implementace Apple Pay vyžaduje integraci nejen na platební bránu, ale i přímo na Apple Pay. Tak pak funguje opravdu jako peněženka - e-shop si zažádá v Apple Pay o kartu, zákazník tuto žádost potvrdí (biometricky pomocí Touch ID, Face ID nebo na hodinkách) a zašifrované platební údaje jsou od Applu předány do e-shopu. Teprve v tento moment začíná na pozadí komunikace s platební bránou, která přijímá od obchodníka platební údaje (které si obchodník nemohl přečíst, protože komunikace mezi Applem, obchodníkem a platební bránou je až na platební bránu šifrovaná). Platební údaje brána ověří a použije pro autorizaci transakce. Celý proces je tedy velice podobný tomu, kdy obchodník v kamenném obchodě žádá zákazníka o platbu (založení e-shopem v Apple Pay), zákazník vytahuje vybranou kartu z peněženky (biometrické ověření na iPhonu, iPadu nebo Apple Watch), předává ji obchodníkovi (u Apple Pay v podobě šifrovaných platebních údajů) a následně se platba autorizuje.

Apple Pay funguje jak v prohlížeči (pouze Safari - platformy Mac OS, iOS), tak v nativních aplikacích pro iOS. Na iOS zařízeních (jak iPhone, tak iPad) může zákazník zaplatit těmi kartami, které má v iPhonu nebo iPadu zavedené. Při platbě na počítači (v Safari) je platba potvrzována na zařízení, které je poblíž počítače. Tím může být iPhone nebo Apple Watch. Zjišťování blízkých zařízení probíhá přes [continuity](https://support.apple.com/en-us/HT204681) a preferovány jsou hodinky před telefonem. MacBooky s TouchID se obejdou bez potvrzování plateb na telefonu a hodinkách, protože je možné přidat si karty přímo do počítače a potvrzovat platby otiskem prstu.

Pokud má zákazník v Apple Pay více karet, má vždy v průběhu platby možnost si vybrat kartu, kterou chce platit. Interakci mezi zákazníkem a kartami v iOS zařízení (nebo Apple Watch) nemůže ani obchodník, ani platební brána ovlivnit, jedná se o systémové služby iOS a Watch OS. Využívání funkcí, kdy může obchodník při zakládání platby omezit nabídku karet, nedoporučujeme.

### Transakce vzešlé z Apple Pay 

Apple Pay platba je běžnou karetní platbou ze všech hledisek s výjimkou klientské interakce. Autorizace platby, možnost manuálního uzavření transakce, uzavření na nižší částku i vratky probíhají stejně jako u běžných karetních transakcí.  

### Apple Pay a OneClick

Z platby Apple Pay není možné založit OneClick šablonu. Důvodem je bezpečnostní princip Apple Pay a tzv. karetní tokenizace. V iPhonu, nebo v Apple Watch není uloženo číslo karty zákazníka, ale tzv. token. Ten sice "vypadá" jako běžné číslo karty, ale v průběhu autorizace transakce je překládán na původní číslo karty a v ten okamžik je kontrolováno, zda transakce pochází ze zařízení, pro které byl token vytvořen. Proto není možné uložit token na platební bráně a použít pro opakované transakce. 

###  Podmínky použití a poplatky

Při použití Apple Pay v e-shopu, nebo v mobilní aplikaci, je nutné dodržet [podmínky Apple pro Apple Pay](https://developer.apple.com/apple-pay/acceptable-use-guidelines-for-websites/). Kromě omezení přijímání plateb pro ilegální aktivity věnujte, prosím, pozornost zejména omezení vztahujícímu se na prodej cigaret a tabáku a dobíjení elektronických peněženek. Z pohledu UX implementace je nutné dodržet pravidlo nastavení Apple Pay jako výchozí platební metody v případě, že prvním voláním Apple Pay API zjistíte, že uživatel má v Apple Pay aktivní kartu.

Pro obchodníky je Apple Pay zdarma. Apple sice na placení vydělává, ale poplatky si vybírá od vydavatelů karet.

###  Bezpečnost

Platby Apple Pay jsou zabezpečené plně v souladu se směrnicí PSD2 a požadavkem na silné (dvoufaktorové) ověření klienta. Při potvrzení platby pomocí FaceID, Touch ID, nebo na hodinkách Apple Watch probíhá autentizace klienta nahrazující 3D Secure proces. Díky tomu je Apple Pay platba nejen rychlá a pohodlná, ale i bezpečná.

###  Platební data pro Apple a platební bránu

Při zakládání transakce do Apple Pay prosím používejte alespoň popis nákupu, v lepším případě i položkový košík. Apple Pay je hlavním místem interakce zákazníka s platbou, místem, kde dává souhlas s provedením platby. Platební bránu zákazník v průběhu Apple Pay platby neuvidí. Proto není (na rozdíl od běžné karetní platby) posílán na platební bránu nákupní košík.

Pozor! Do Apple Pay a následně na platební bránu je nutné poslat stejnou částku. Důvodem jsou pravidla silné autentizace klienta dle Směrnice PSD2, která vyžaduje autorizaci (tu provádí platební brána) na stejnou (nebo nižší) částku než autentizovanou částku (zde autentizaci provádí Apple Pay). 

##  Implementace  - Registrace obchodníka pro Apple Pay

Kromě samotné integrace s platební bránou je nutné registrovat se jako obchodník u Applu a vytvořit dva certifikáty. První certifikát si vytvoříte sami, pro druhý si vygenerujete žádost (certificate request) v systému ČSOB POS Merchant, předáte ji Applu k vytvoření certifikátu a výsledek nahrajete zpět do systému ČSOB POS Merchant. Tento certifikát bude zabezpečovat platební údaje mezi Apple Pay a platební bránou.


#### Vytvoření Merchant ID

1. Přihlásit se do https://developer.apple.com/
1. Přejít do sekce "Certificates, Identifiers & Profiles"
1. V sekci "Identifiers / Merchant IDs" registrovat nové merchant ID

#### Vytvoření žádosti pro "Apple Pay Payment Processing Certificate" v ČSOB POS Merchant

1. Přihlásit se do ČSOB POS Merchant a přejít do sekce "Platební brány". 
1. Vyhledat přislušnou platební bránu, pro kterou má být provedena registrace do Apple Pay.
1. U vybrané platební brány kliknout na ikonku "Apple Pay certifikáty" a poté na tlačítko "Nový".
1. Ve formuláři pro vytvoření žádosti (certificate request) vyplnit následující informace:
    - Common Name (Název certifikátu) - označení (název), které bude uvedeno ve výsledném certifikátu, doporučujeme zadat hodnotu obsahující Merchant ID
    - E-mail Address - může odpovídat použitému AppleID, pod kterým je obchodník přihlášený do https://developer.apple.com/
    - Country Name (stát) - ve formátu "2 letter code", např. "CZ"
    - Locality Name (sídlo) - zadejte sídlo (město) obchodníka
    - Organization Name (název organizace) - název obchodníka
    - Org. Unit Name (název oddělení) - název oddělení/obchodního místa/název e-shopu
1. Po odeslání formuláře vygeneruje platební brána klíč a dále žádost pro vydání certifikátu, v seznamu certifikátů je zobrazen nový záznam, lze stáhnout soubor s žádostí (s příponou .CSR)

#### Vygenerování "Apple Pay Payment Processing Certificate"

1. Přihlásit se do https://developer.apple.com/
1. Přejít do sekce "Certificates, Identifiers & Profiles"
1. U příslušného merchant ID zvolit v části "Apple Pay Payment Processing Certificate" možnost "Create Certificate" 
1. Provést upload .CSR souboru, který obchodník vytvořil v předchozí části v ČSOB POS Merchant
1. Provést download vygenerovaného certifikátu - jedná se o sobor s příponou .CER

#### Nahrání a aktivace "Apple Pay Payment Processing Certificate" v ČSOB POS Merchant

1. Přihlásit se do ČSOB POS Merchant a přejít do sekce "Platební brány"; 
1. Vyhledat příslušnou platební bránu, pro kterou má být provedeno nahrání "Apple Pay Payment Processing Certificate" do Apple Pay;
1. U vybrané platební brány kliknout na ikonku "Apple Pay certifikáty", vyhledat v seznamu certifikátů příslušný záznam a provést nahrání souboru s příponou .CER z předchozí části;
1. Provést aktivaci vybraného certifikátu v ČSOB POS Merchant (vždy může být aktivní pouze jeden certifikát, aktivní certifikát musí odpovídat platnému "aktivnímu" certifikátu evidovanému v rámci https://developer.apple.com/). 

Výše uvedený postup zaručí bezpečné vygenerování klíče, který bude použit na straně platební brány k dešifrování *payloadu* obsahujícícho údaje pro autorizaci Apple Pay transakce. Pouze platební brána jako vlastník klíče bude moci payload dešifrovat a provést autorizaci.

**Upozornění:** Certifikát má dobu platnosti 25 měsíců, bude jej tedy potřeba před uplynutím doby platnosti nahradit novějším.

#### Ověření domény (integrace Apple Pay na e-shopu obchodníka)

1. U merchant ID vytvořeného v rámci https://developer.apple.com/ zvolit možnost "Add domain" v části "Apple Pay Payment Processing on the Web";
1. Zadat doménu odpovídající e-shopu obchodníka;
1. Provést download souboru `apple-developer-merchantid-domain-association.txt` a umístit jej do odpovídajícího adresáře `.well-known` v rootu webserveru;
1. Provést verifikaci https://developer.apple.com/ (Apple ověří, že na zadané doméně je přístupný `apple-developer-merchantid-domain-association.txt` soubor, a provede ověření jeho konzistence).

**Upozornění:** výše popsané ověření domény, ze které lze platit pomocí Apple Pay, bude nutné periodicky obnovovat, má omezenou platnost.

#### Vytvoření "Apple Pay Merchant Identity Certificate"

Níže uvedený postup zaručí bezpečné vygenerování klíče a vystavení klienstkého certifikátu (Apple Pay Merchant Identity Certificate), který bude použit na straně obchodníka k navázání https spojení na servery Apple pro získání Apple Pay Session.

1. Obchodník si vygeneruje certificate request, např. pomocí příkazu
```
 openssl req -new -newkey rsa:2048 -nodes -keyout merchant_identity.key -out merchant_identity.csr
``` 
2. U merchant ID vytvořeného v předchozí části zvolit možnost "Create Certificate" v části "Apple Pay Merchant Identity Certificate";
1. Provést upload souboru `merchant_identity.csr` vytvořeného v prvním kroku;
1. Provést download vygenerovaného "Apple Pay Merchant Identity Certificate" (soubor s příponou .CER, v dalším popisu je používán název `merchant_identity.cer`);
1. Soubory `merchant_identity.key` a `merchant_identity.cer` nastaví obchodník v konfiguraci e-shopu tak, aby pomocí nich bylo možné provést https spojení pomocí klientského certifikátu na servery Apple pro získání *Apple Pay Session*, viz dále.

**Upozornění:** Certifikát má dobu platnosti 25 měsíců, bude jej tedy potřeba před uplynutím doby platnosti měnit. "Apple Pay Merchant Identity Certificate" je použitý jen na straně obchodníka, platební brána jej pro *applepay@shop* nepotřebuje a nijak s ním nepracuje.

#### Integrace Apple Pay do eshopu obchodníka

Apple umožňuje integrovat Apple Pay do e-shopu obchodníka buď pomocí **Payment Request API** (určeno pro iOS 11.3 a vyšší), nebo pomocí **Apple Pay JS** (pro iOS 10 a vyšší), volba konkrétního frameworku je na obchodníkovi. V případě *Payment Request API* se doporučuje implementovat *Apple Pay JS* jako fallback scénář. Viz [detailní informace](https://developer.apple.com/documentation/apple_pay_on_the_web/choosing_an_api_for_implementing_apple_pay_on_your_website).

Ukázka integrace *Apple Pay JS* je k dispozici na https://applepaydemo.apple.com/ - je zde uveden detailní popis integrace obslužného javascriptu pro Apple Pay platbu. Obchodník musí na straně e-shopu v rámci obslužného js nastavit parametry platby (cena, košík, akceptované karty apod.) a dále musí naimplementovat dva endpointy pro založení Apple Pay Session a pro autorizaci transakce.

#### Implementace endpointu pro založení Apple Pay Session

Obchodník implementuje na straně e-shopu endpoint pro založení *Apple Pay Session*. Provede *https* požadavek na *validationUrl* získanou z requestu (volá se na server Apple, který provede validaci požadavku a vytvoří *Apple Pay Session*), pro ustanovení spojení je vyžadován klientský certifikát (viz "Apple Pay Merchant Identity Certificate"). Viz také [Apple dokumentace](https://developer.apple.com/documentation/apple_pay_on_the_web/apple_pay_js_api/requesting_an_apple_pay_payment_session).

#### Implementace endpointu pro poslání autorizačního požadavku

Obchodník implementuje na straně e-shopu endpoint, přes který provádí zpracování autorizačního požadavku. Přijatá data ve formátu JSON mají následující strukturu (hodnoty jednotlivých atributů jsou pro přehlednost zkráceny):

```JSON
{
  "paymentData": {
    "version":"EC_v1",
    "data":"zDwclQ1....",
    "signature":"MIAGCSqGSI...",
    "header": {
      "ephemeralPublicKey":"MFkwEwY...",
      "publicKeyHash":"bHAaZK2k0SM...",
      "transactionId":"5324b499fab7..."
    }
  },
  "paymentMethod": {
    "displayName":"MasterCard 1234",
    "network":"MasterCard",
    "type":"debit"
  },
  "transactionIdentifier":"5324B499F..."
}
```

Obchodník vezme obsah parametru `paymentData` ...

```JSON
{"version":"EC_v1","data":"zDwclQ1....","signature":"MIAGCSqGSI...","header": {"ephemeralPublicKey":"MFkwEwY...","publicKeyHash":"bHAaZK2k0SM...","transactionId":"5324b499fab7..."}
```
zakóduje jej do Base64 a přepošle na platební bránu ČSOB. Volá přitom nejprve metodu `applepay/init` (založení transakce), poté metodu `applepay/start` (kde v parametru `payload` předává `paymentData` zakódované do Base64), viz [specifikace Apple Pay eAPI metod](Metody-pro-Apple-Pay).