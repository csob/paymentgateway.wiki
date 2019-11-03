Na stránku košíku ve vašem e-shopu (případně do popisu platebních metod) umístěte loga platebních metod, které příjímáte. U platebních karet jsou to tzv. akceptační loga (acceptance marks) asociací Visa, MasterCard a DinersClub. Peněženky Apple Pay, MasterPass, platební tlačítka ČSOB / Poštovní spořitelny a Mall Pay mají vlastní loga a pravidla. Obecně platí, že žádné logo by nemělo být zobrazeno ve větší velikosti, než ostatní loga. Použijete-li PNG ikony, nezvětšujte je, prosím. Potřebujete-li konkrétní velikost, vyrobte si ji z vektorových formátů, nebo použijte SVG.

# Platební karty (Visa, MasterCard, DinersClub)

Stáhněte si balík webových ikon ve formátu PNG: [zip](img/assets/Acceptance_Marks_PNG.zip)

Stáhněte si balík ikon ve vektorových formátech: [zip](img/assets/Acceptance_Marks_Vector.zip)

Stáhněte si balík vybraných ikon (pouze MasterCard, Maestro, kombinace MasterCard + Visa, loga ověření pomocí 3D Secure - MasterCard Identity Check a Verified by Visa) jako SVG: [zip](img/assets/Acceptance_Marks_SVG.zip)

**POZOR!** MasterPass i platební tlačítka ČSOB a Poštovní spořitelny mají veškerou grafiku (i akční platební tlačítka pro přímé integrace do e-shopu hostovanou. Níže v popisu najdete způsob, jak na ni odkazovat. 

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

Akceptační loga a pravidla pro prezentaci Apple Pay v e-shopu a mobilních aplikacích použijte, prosím, podle aktuálních pravidel Apple:

* [Marketingová pravidla prezentace metody Apple Pay](https://developer.apple.com/apple-pay/marketing/)
* [Vývojářská pravidla pro použití Apple Pay tlačítek (Human Interface Guidelines)](https://developer.apple.com/design/human-interface-guidelines/apple-pay/overview/buttons-and-marks/)

# Mall Pay

Pravidla pro prezentaci platební metody Mall Pay a loga Mall Pay naleznete [jako PDF zde](img/assets/mallpay/20190917_mallpay_checkout_prezentace.pdf). Logo Mall Pay je k dispozici [ve formátu SVG](img/assets/mallpay/mallpay-logos-checkout.zip).

<!--
# GooglePay

GooglePay používá logo, mark ve formátu platební karty a tlačítko pro platbu. Logo se využívá k prezentaci platební metody, mark k prezentaci metody v kontextu loga karetních asociací ve formátu platební karty a tlačítkem klient zahajuje platbu. Samotné platební tlačítko je k dispozici v černé a bílé barvě. 

[[img/assets/google-pay-logo.png | height=60px]]

Pravidla pro použití loga, označení platební metody a tlačítka pro platbu se liší pro web a Android. Aktuální pravidla najdete na stránkách GooglePay ([pro web](https://developers.google.com/pay/api/web/guides/brand-guidelines) a [pro Android aplikace](https://developers.google.com/pay/api/android/guides/brand-guidelines))

Logo a mark jsou [ke stažení](https://developers.google.com/pay/api/download-assets/Google-Pay-Acceptance.zip) na stránkách GooglePay. Grafiku platebního tlačítka pro vás zajistí GooglePay JavaScript metoda, kterou budete integrovat do e-shopu. Jazykové nastavení tlačítka pak odpovídá nastavení browseru uživatele. 

V českém prostředí, prosím, respektujte zejména zákaz skloňování slov "Google" a "Pay", stejně jako zákaz překládání slova "Pay". 
-->

# MasterPass

Na rozdíl od ikon platebních karet, které nabízíme ke stažení, jsou MasterPass loga hostována přímo MasterCardem. Díky tomu nemusíte řešit v e-shopu nasazování změn brandingu MasterPassu, ke kterým občas dochází.

## MasterPass | Akceptační logo

![mpass-logo](https://www.mastercard.com/mc_us/wallet/img/en/CZ/mp_acc_076px_gif.gif)

Základní logo MasterPass je univerzální, pravidla pro zacházení jsou následující:

1. minimální velikost 34 px / 12 mm
1. ochranná zóna je 1/8 výšky loga
1. velikost loga nesmí být menší, než loga ostatních platebních metod, nabízených obchodníkem
1. "MasterPass" se v češtině neskloňuje

Odkazy na velikostní varianty akceptačního loga MasterPass.

https://www.mastercard.com/mc_us/wallet/img/en/CZ/mp_acc_046px_gif.gif https://www.mastercard.com/mc_us/wallet/img/en/CZ/mp_acc_060px_gif.gif https://www.mastercard.com/mc_us/wallet/img/en/CZ/mp_acc_068px_gif.gif https://www.mastercard.com/mc_us/wallet/img/en/CZ/mp_acc_076px_gif.gif https://www.mastercard.com/mc_us/wallet/img/en/CZ/mp_acc_100px_gif.gif https://www.mastercard.com/mc_us/wallet/img/en/CZ/mp_acc_130px_gif.gif https://www.mastercard.com/mc_us/wallet/img/en/CZ/mp_acc_226px_gif.gif

## MasterPass | Přímá integrace do e-shopu (tlačítko)

Rozhodnete-li se pro přímou integraci MasterPass do e-shopu, budete potřebovat kromě běžného MasterPass loga (jak bylo popsáno výše) ještě platební tlačítko. Po jeho stisku se rozběhne celý MasterPass platební proces v lightboxu tak, jak je popsán v API specifikaci.

Každá jazyková mutace obsahuje odkazy na několik rozměrů tlačítka "Nakupuj s MasterPass" a odkaz na speciálně formátovanou stránku s více informacemi o MasterPass. Tato informační stránka je jazykově specifická. Níže uvádíme odkazy v nejběžnějších jazycích platební brány, hledáte-li další jazyky, najdete je [v tomto dokumentu (externí PDF na stránkách MasterCardu).](https://developer.mastercard.com/media/9e/94/40e007314e72914628fc839658f0Masterpass%20Digital%20Assets%20-%20Buttons%20and%20Learn%20More%20Links.pdf) Odkazovaný dokument obsahuje linky na jazykově specifická tlačítka (protože dříve byl v MasterPass tlačítku text). Aktuálně není nutné linkovat jazykově specifická tlačítka (tj. můžete pro všechny jazyky e-shopu použít tlačítko např. v CZ verzi).

![nakup-s-masterpass](https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_290x068px.png)

Pravidla pro zacházení s tlačítkem "Nakupuj s MasterPass":

1. vždy odkazujte na obrázek hostovaný MasterCardem
1. minimální velikost je 57 px / 20 mm
1. ochranná zóna je 1/4 výšky tlačítka
1. logo platební metody se používá na seznamu nabízených platebních metod, tlačítko "Nakupuj s MasterPass" pak na vyvolání platby - nelze je zaměňovat!
1. Odkaz "více informací o MasterPass" umístěte poblíž tlačítka "Nakupuj s MasterPass", ideálně pod něj

## Tlačítko pro platbu (jazykově univerzální)

https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_147x034px.gif https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_160x037px.gif https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_166x038px.gif https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_180x042px.gif https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_290x068px.gif https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_317x074px.gif https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_326x076px.gif https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_360x084px.gif https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_376x088px.gif https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_539x126px.gif https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_147x034px.png https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_160x037px.png https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_166x038px.png https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_180x042px.png https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_290x068px.png https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_317x074px.png https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_326x076px.png https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_360x084px.png https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_376x088px.png https://www.mastercard.com/mc_us/wallet/img/cs/CZ/mcpp_wllt_btn_chk_539x126px.png

### Čeština - více informací o MasterPass

https://www.mastercard.com/mc_us/wallet/learnmore/cs/CZ/

### Slovenština - více informací o MasterPass

Slovenská verze v současné době neexistuje.

### Angličtina - více informací o MasterPass

https://www.mastercard.com/mc_us/wallet/learnmore/en/CZ/

### Němčina - více informací o MasterPass

https://www.mastercard.com/mc_us/wallet/learnmore/de/DE/

# Platební tlačítka ČSOB a Poštovní spořitelny

Logo platebních metod ČSOB a Poštovní spořitelna okamžitá platba jsou taktéž hostovaná, tentokrát však na platební bráně. Logo využijte na informování klientů, že akceptujete platbu platebním tlačítkem ČSOB a/nebo Poštovní spořitelny. Platební tlačítko slouží pro inicializaci transakce s přímým přesměrováním z e-shopu do internetového bankovnictví, resp. na mobilní rozcestník ([viz specifikace eAPI v1.8](Platebn%C3%AD-tla%C4%8D%C3%ADtko-%C4%8CSOB-a-Po%C5%A1tovn%C3%AD-spo%C5%99itelny))

## Logo 

Při vkládání loga do eshopu, prosím, dodržujte tato pravidla:

1. minimální šířka je 34 px
1. ochranná zóna je 1/4 výšky loga

### Česká verze ČSOB

https://platebnibrana.csob.cz/images/brand-pay-csob-cz-73x47.png
https://platebnibrana.csob.cz/images/brand-pay-csob-cz-96x61.png
https://platebnibrana.csob.cz/images/brand-pay-csob-cz-108x70.png
https://platebnibrana.csob.cz/images/brand-pay-csob-cz-121x78.png
https://platebnibrana.csob.cz/images/brand-pay-csob-cz-159x102.png
https://platebnibrana.csob.cz/images/brand-pay-csob-cz-207x133.png
https://platebnibrana.csob.cz/images/brand-pay-csob-cz-360x232.png

### Česká verze Poštovní spořitelna 

https://platebnibrana.csob.cz/images/brand-pay-era-cz-73x47.png
https://platebnibrana.csob.cz/images/brand-pay-era-cz-96x61.png
https://platebnibrana.csob.cz/images/brand-pay-era-cz-108x70.png
https://platebnibrana.csob.cz/images/brand-pay-era-cz-121x78.png
https://platebnibrana.csob.cz/images/brand-pay-era-cz-159x102.png
https://platebnibrana.csob.cz/images/brand-pay-era-cz-207x133.png
https://platebnibrana.csob.cz/images/brand-pay-era-cz-360x232.png

### Anglická verze ČSOB

https://platebnibrana.csob.cz/images/brand-pay-csob-en-73x47.png
https://platebnibrana.csob.cz/images/brand-pay-csob-en-96x61.png
https://platebnibrana.csob.cz/images/brand-pay-csob-en-108x70.png
https://platebnibrana.csob.cz/images/brand-pay-csob-en-121x78.png
https://platebnibrana.csob.cz/images/brand-pay-csob-en-159x102.png
https://platebnibrana.csob.cz/images/brand-pay-csob-en-207x133.png
https://platebnibrana.csob.cz/images/brand-pay-csob-en-360x232.png

### Anglická verze Poštovní spořitelna

https://platebnibrana.csob.cz/images/brand-pay-era-en-73x47.png
https://platebnibrana.csob.cz/images/brand-pay-era-en-96x61.png
https://platebnibrana.csob.cz/images/brand-pay-era-en-108x70.png
https://platebnibrana.csob.cz/images/brand-pay-era-en-121x78.png
https://platebnibrana.csob.cz/images/brand-pay-era-en-159x102.png
https://platebnibrana.csob.cz/images/brand-pay-era-en-207x133.png
https://platebnibrana.csob.cz/images/brand-pay-era-en-360x232.png

## Platební tlačítka

Při vkládání platebních tlačítek do eshopu, prosím, dodržujte tato pravidla:

1. minimální šířka je 60 px
1. ochranná zóna je 1/4 výšky tlačítka

### Česká verze ČSOB

https://platebnibrana.csob.cz/images/pay-csob-cz-147x33.png
https://platebnibrana.csob.cz/images/pay-csob-cz-160x36.png
https://platebnibrana.csob.cz/images/pay-csob-cz-166x37.png
https://platebnibrana.csob.cz/images/pay-csob-cz-180x40.png
https://platebnibrana.csob.cz/images/pay-csob-cz-290x64.png
https://platebnibrana.csob.cz/images/pay-csob-cz-317x70.png
https://platebnibrana.csob.cz/images/pay-csob-cz-326x72.png
https://platebnibrana.csob.cz/images/pay-csob-cz-360x80.png
https://platebnibrana.csob.cz/images/pay-csob-cz-376x83.png
https://platebnibrana.csob.cz/images/pay-csob-cz-539x120.png

### Česká verze Poštovní spořitelna 

https://platebnibrana.csob.cz/images/pay-era-cz-147x33.png
https://platebnibrana.csob.cz/images/pay-era-cz-160x36.png
https://platebnibrana.csob.cz/images/pay-era-cz-166x37.png
https://platebnibrana.csob.cz/images/pay-era-cz-180x40.png
https://platebnibrana.csob.cz/images/pay-era-cz-290x64.png
https://platebnibrana.csob.cz/images/pay-era-cz-317x70.png
https://platebnibrana.csob.cz/images/pay-era-cz-326x72.png
https://platebnibrana.csob.cz/images/pay-era-cz-360x80.png
https://platebnibrana.csob.cz/images/pay-era-cz-376x83.png
https://platebnibrana.csob.cz/images/pay-era-cz-539x120.png

### Anglická verze ČSOB

https://platebnibrana.csob.cz/images/pay-csob-en-147x33.png
https://platebnibrana.csob.cz/images/pay-csob-en-160x36.png
https://platebnibrana.csob.cz/images/pay-csob-en-166x37.png
https://platebnibrana.csob.cz/images/pay-csob-en-180x40.png
https://platebnibrana.csob.cz/images/pay-csob-en-290x64.png
https://platebnibrana.csob.cz/images/pay-csob-en-317x70.png
https://platebnibrana.csob.cz/images/pay-csob-en-326x72.png
https://platebnibrana.csob.cz/images/pay-csob-en-360x80.png
https://platebnibrana.csob.cz/images/pay-csob-en-376x83.png
https://platebnibrana.csob.cz/images/pay-csob-en-539x120.png

### Anglická verze Poštovní spořitelna

https://platebnibrana.csob.cz/images/pay-era-en-147x33.png
https://platebnibrana.csob.cz/images/pay-era-en-160x36.png
https://platebnibrana.csob.cz/images/pay-era-en-166x37.png
https://platebnibrana.csob.cz/images/pay-era-en-180x40.png
https://platebnibrana.csob.cz/images/pay-era-en-290x64.png
https://platebnibrana.csob.cz/images/pay-era-en-317x70.png
https://platebnibrana.csob.cz/images/pay-era-en-326x72.png
https://platebnibrana.csob.cz/images/pay-era-en-360x80.png
https://platebnibrana.csob.cz/images/pay-era-en-376x83.png
https://platebnibrana.csob.cz/images/pay-era-en-539x120.png