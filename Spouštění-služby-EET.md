<p align="center">
[[/img/eet/etrzbylogo.jpg | height=200px]]
</p>

Platební brána ČSOB nabízí akceptaci platebních karet, které jsou (bez ohledu na provedení transakce v prostředí platebního terminálu nebo eCommerce) jednou z platebních metod, podléhajících hlášení tržeb do EET. V souvislosti s náběhem druhé vlny EET k 1.3.2017 pracujeme na zprovoznění podpory EET pro platební metody, akceptované platební bránou ČSOB. Služba EET na platební bráně doplní [již existující řešení EET pro platební terminály (POS)](https://www.csob.cz/portal/podnikatele-firmy-a-instituce/produkty/ucty-a-platebni-styk/platebni-karty-a-akceptace-karet/elektronicka-evidence-trzeb), které ČSOB úspěšně provozuje již od spuštění EET v prosinci 2016.

EET řešení na platební bráně zajistí hlášení tržeb uskutečněných platebními metodami, které si sám obchodník zvolí k nahlášení (řešení je tedy univerzální a nevztahuje se jen na platební karty). Součástí zpracování vratky platební transakce na platební bráně bude nově možnost odhlášení části, nebo celé tržby.

EET řešení platební brány ČSOB je plně v souladu se [Zákonem](http://www.etrzby.cz/assets/cs/prilohy/sb0043-2016(12).pdf) o evidenci tržeb, [Metodikou k evidenci tržeb](http://www.etrzby.cz/assets/cs/prilohy/Metodika-k-evidenci-trzeb_v1.0.pdf) i [stanoviskem](http://www.etrzby.cz/cs/novinky_Stanovisko-GFR-k-online-platbam) Generálního finančního ředitelství k online platbám. Více informací najdete v [častých otázkách k EET](Časté-otázky-k-EET#kdy-platebn%C3%AD-brána-hlás%C3%AD-tržbu-finančn%C3%AD-správě).

## Technické řešení a implementace do e-shopu

Technicky je podpora EET řešena pomocí eAPI rozšíření, které staví na [konceptu rozšíření](eAPI-1.6-koncept-rozsireni), představeném v eAPI v1.6. EET rozšíření bude dostupné pro eAPI ve verzích 1.6 a vyšší. Specifikaci eAPI rozšíření zveřejníme během několika následujících dní. Již nyní se můžete podívat na [popis životního cyklu tržby](Životn%C3%AD-cyklus-tržby) na platební bráně a [obecný popis fungování služby](Hlášen%C3%AD-tržeb-z-platebn%C3%AD-brány), jehož součástí je i popis případů užití v konkrétních situacích, se kterými se během hlášení tržeb setkáte (nejen hlášení a vratka, ale i některé situace specifické pro transakce kartami na platební bráně).  

## Harmonogram zprovozňování služby EET na platební bráně

1. ✅ **Vydání technické specifikace EET rozšíření eAPI** do 27.1.2017  
1. ✅ **Zprovoznění integračního prostředí na iBráně** do 3.2.2017
1. ✅ **Spuštění do ostrého povozu** 17.2.2017

## Novinky a průběžné informace o přípravách služby EET

**21.2.2017**: Aktualizována dokumentace - stránky [přechod do produkčního prostředí](Testován%C3%AD-EET-a-přechod-do-produkce) a [technická specifikace rozšíření eAPI pro EET](Specifikace-API-rozš%C3%ADřen%C3%AD-pro-EET).

**17.2.2017**: zprovoznili jsme podporu EET rozšíření na produkčním prostředí. V nejbližších dnech připravujeme doplnění popisu [přechodu do produkčního prostředí](Testován%C3%AD-EET-a-přechod-do-produkce) a doplnění dalších příkladů v [technické specifikaci rozšíření eAPI pro EET](Specifikace-API-rozš%C3%ADřen%C3%AD-pro-EET).

**3.2.2017**: zprovoznili jsme podporu EET rozšíření na testovacím prostředí iBrána. Návod jak testovat různé stavy životního cyklu tržby najdete [zde](Testován%C3%AD-EET-a-přechod-do-produkce).

**1.2.2017**: upravena [technická specifikace rozšíření eAPI pro EET](Specifikace-API-rozš%C3%ADřen%C3%AD-pro-EET) - položky `receiptNumber`, `receiptTime`, `evidenceMode`, `uuid`, `sendTime` v EET rozšíření v `payment/status` změněny na nepovinné

**27.1.2017**
* Zveřejnili jsme [technickou specifikaci rozšíření eAPI pro EET](Specifikace-API-rozš%C3%ADřen%C3%AD-pro-EET)
* Upravili jsme popisy související s hlášením tržeb při zařazení transakce do zúčtování na nižší částku, než bylo autorizováno. Používáte-li v eAPI operaci [payment/init](eAPI-v1.7#-post-httpsapiplatebnibranacsobczapiv17paymentinit-) parametr `closePayment` nastavený na hodnotu `false`, protože v momentu autorizace neznáte konečnou cenu nákupu, bude pro vás používání EET rozšíření jednodušší. Budete moci hlásit tržbu jen jednou, a to konečnou cenu nákupu.

**26.1.2017:** úprava a zpřesnění popisu [využití jednoho bankovního Merchant ID na více doménách](Časté-otázky-k-EET#co-znamená-provozovna-a-pokladna-v-eet-jak-nastavit-při-použit%C3%AD-platebn%C3%AD-brány) jedné společnosti

**25.1.2017:** aktualizace [často kladených otázek](Časté-otázky-k-EET)

**21.1.2017:** zveřejnění základních informací, [často kladených otázek](Časté-otázky-k-EET) a [popisu životního cyklu tržby](Životn%C3%AD-cyklus-tržby) na platební bráně