Na stránku košíku ve vašem e-shopu (případně do popisu platebních metod) umístěte loga platebních metod, které příjímáte. U platebních karet jsou to tzv. akceptační loga (acceptance marks) asociací Visa, MasterCard a Diners Club. Peněženky Apple Pay, platební tlačítka ČSOB / Poštovní spořitelny a Mall Pay mají vlastní loga a pravidla. Obecně platí, že žádné logo by nemělo být zobrazeno ve větší velikosti než ostatní loga. Použijete-li PNG ikony, nezvětšujte je. Potřebujete-li konkrétní velikost, vyrobte si ji z vektorových formátů nebo použijte SVG.

# Platební karty (Visa, MasterCard, Diners Club)

Stáhněte si balík webových ikon ve formátu PNG: [zip](img/assets/Acceptance_Marks_PNG.zip)

Stáhněte si balík ikon ve vektorových formátech: [zip](img/assets/Acceptance_Marks_Vector.zip)

Stáhněte si balík vybraných ikon (pouze MasterCard, Maestro, kombinace MasterCard + Visa, loga ověření pomocí 3D Secure - MasterCard Identity Check a Verified by Visa) jako SVG: [zip](img/assets/Acceptance_Marks_SVG.zip)

**POZOR!** Platební tlačítka ČSOB a Poštovní spořitelny mají veškerou grafiku (i akční platební tlačítka pro přímé integrace do e-shopu) hostovanou. Níže v popisu najdete způsob, jak na ni odkazovat. 

Balíky ikon obsahují následující loga:
* MasterCard
* Maestro
* Visa
* Visa Electron
* Visa VPay
* Diners Club
* kombinace Visa + MasterCard horizontální a vertikální

Obě asociace používají pro bezpečnostní technologii 3d-Secure odlišné komerční názvy, které mají i logo:
* MasterCard Identity Check
* Verified by Visa

# Apple Pay

Akceptační loga a pravidla pro prezentaci Apple Pay v e-shopu a mobilních aplikacích použijte podle aktuálních pravidel Apple:

* [Marketingová pravidla prezentace metody Apple Pay](https://developer.apple.com/apple-pay/marketing/)
* [Vývojářská pravidla pro použití Apple Pay tlačítek (Human Interface Guidelines)](https://developer.apple.com/design/human-interface-guidelines/apple-pay/overview/buttons-and-marks/)

# Mall Pay

Pravidla pro prezentaci platební metody Mall Pay a loga Mall Pay naleznete [jako PDF zde](img/assets/mallpay/20190917_mallpay_checkout_prezentace.pdf). Logo Mall Pay je k dispozici [ve formátu SVG](img/assets/mallpay/mallpay-logos-checkout.zip).

<!--
# GooglePay

GooglePay používá logo, mark ve formátu platební karty a tlačítko pro platbu. Logo se využívá k prezentaci platební metody, mark k prezentaci metody v kontextu loga karetních asociací ve formátu platební karty a tlačítkem klient zahajuje platbu. Samotné platební tlačítko je k dispozici v černé a bílé barvě. 

[[img/assets/google-pay-logo.png | height=60px]]

Pravidla pro použití loga, označení platební metody a tlačítka pro platbu se liší pro web a Android. Aktuální pravidla najdete na stránkách GooglePay ([pro web](https://developers.google.com/pay/api/web/guides/brand-guidelines) a [pro Android aplikace](https://developers.google.com/pay/api/android/guides/brand-guidelines)).

Logo a mark jsou [ke stažení](https://developers.google.com/pay/api/download-assets/Google-Pay-Acceptance.zip) na stránkách GooglePay. Grafiku platebního tlačítka pro vás zajistí GooglePay JavaScript metoda, kterou budete integrovat do e-shopu. Jazykové nastavení tlačítka pak odpovídá nastavení prohlížeče uživatele. 

V českém prostředí respektujte zejména zákaz skloňování slov "Google" a "Pay" a zákaz překládání slova "Pay". 
-->

# Platební tlačítka ČSOB a Poštovní spořitelny

Logo platebních metod ČSOB a Poštovní spořitelna okamžitá platba jsou taktéž hostovaná, tentokrát však na platební bráně. Logo využijte pro informování klientů o tom, že akceptujete platbu platebním tlačítkem ČSOB a/nebo Poštovní spořitelny. Platební tlačítko slouží pro inicializaci transakce s přímým přesměrováním z e-shopu do internetového bankovnictví, resp. na mobilní rozcestník ([viz specifikace eAPI v1.8](Platebn%C3%AD-tla%C4%8D%C3%ADtko-%C4%8CSOB-a-Po%C5%A1tovn%C3%AD-spo%C5%99itelny))

## Logo 

Při vkládání loga do e-shopu dodržujte tato pravidla:

1. minimální šířka je 34 px
1. ochranná zóna je 1/4 výšky loga

### Česká verze ČSOB

* https://platebnibrana.csob.cz/cz/images/brand-pay-csob-cz-73x47.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-csob-cz-96x61.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-csob-cz-108x70.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-csob-cz-121x78.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-csob-cz-159x102.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-csob-cz-207x133.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-csob-cz-360x232.png

### Česká verze Poštovní spořitelna 

* https://platebnibrana.csob.cz/cz/images/brand-pay-era-cz-73x47.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-era-cz-96x61.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-era-cz-108x70.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-era-cz-121x78.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-era-cz-159x102.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-era-cz-207x133.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-era-cz-360x232.png

### Anglická verze ČSOB

* https://platebnibrana.csob.cz/cz/images/brand-pay-csob-en-73x47.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-csob-en-96x61.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-csob-en-108x70.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-csob-en-121x78.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-csob-en-159x102.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-csob-en-207x133.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-csob-en-360x232.png

### Anglická verze Poštovní spořitelna

* https://platebnibrana.csob.cz/cz/images/brand-pay-era-en-73x47.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-era-en-96x61.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-era-en-108x70.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-era-en-121x78.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-era-en-159x102.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-era-en-207x133.png
* https://platebnibrana.csob.cz/cz/images/brand-pay-era-en-360x232.png

## Platební tlačítka

Při vkládání platebních tlačítek do e-shopu dodržujte tato pravidla:

1. minimální šířka je 60 px
1. ochranná zóna je 1/4 výšky tlačítka

### Česká verze ČSOB

* https://platebnibrana.csob.cz/cz/images/pay-csob-cz-147x33.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-cz-160x36.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-cz-166x37.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-cz-180x40.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-cz-290x64.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-cz-317x70.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-cz-326x72.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-cz-360x80.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-cz-376x83.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-cz-539x120.png

### Česká verze Poštovní spořitelna 

* https://platebnibrana.csob.cz/cz/images/pay-era-cz-147x33.png
* https://platebnibrana.csob.cz/cz/images/pay-era-cz-160x36.png
* https://platebnibrana.csob.cz/cz/images/pay-era-cz-166x37.png
* https://platebnibrana.csob.cz/cz/images/pay-era-cz-180x40.png
* https://platebnibrana.csob.cz/cz/images/pay-era-cz-290x64.png
* https://platebnibrana.csob.cz/cz/images/pay-era-cz-317x70.png
* https://platebnibrana.csob.cz/cz/images/pay-era-cz-326x72.png
* https://platebnibrana.csob.cz/cz/images/pay-era-cz-360x80.png
* https://platebnibrana.csob.cz/cz/images/pay-era-cz-376x83.png
* https://platebnibrana.csob.cz/cz/images/pay-era-cz-539x120.png

### Anglická verze ČSOB

* https://platebnibrana.csob.cz/cz/images/pay-csob-en-147x33.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-en-160x36.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-en-166x37.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-en-180x40.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-en-290x64.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-en-317x70.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-en-326x72.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-en-360x80.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-en-376x83.png
* https://platebnibrana.csob.cz/cz/images/pay-csob-en-539x120.png

### Anglická verze Poštovní spořitelna

* https://platebnibrana.csob.cz/cz/images/pay-era-en-147x33.png
* https://platebnibrana.csob.cz/cz/images/pay-era-en-160x36.png
* https://platebnibrana.csob.cz/cz/images/pay-era-en-166x37.png
* https://platebnibrana.csob.cz/cz/images/pay-era-en-180x40.png
* https://platebnibrana.csob.cz/cz/images/pay-era-en-290x64.png
* https://platebnibrana.csob.cz/cz/images/pay-era-en-317x70.png
* https://platebnibrana.csob.cz/cz/images/pay-era-en-326x72.png
* https://platebnibrana.csob.cz/cz/images/pay-era-en-360x80.png
* https://platebnibrana.csob.cz/cz/images/pay-era-en-376x83.png
* https://platebnibrana.csob.cz/cz/images/pay-era-en-539x120.png