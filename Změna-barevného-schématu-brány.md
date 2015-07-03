Na platební bráně můžete změnit barevnost levého sloupce, který obsahuje údaje o vás jako o obchodníkovi (zejména logo a kontakty), košík a celkovou částku. Pro změnu barevnosti budete potřebovat nadefinovat celkem šest barev a dávat pozor na jejich vzájemné souvislosti. 

<a href="https://github.com/csob/paymentgateway/wiki/img/Barevna_schemata_brany.png"><img src="https://github.com/csob/paymentgateway/wiki/img/Barevna_schemata_brany.png" height="428"/></a>
<a href="https://github.com/csob/paymentgateway/wiki/img/mobile-zmena-barvy.png"><img src="https://github.com/csob/paymentgateway/wiki/img/mobile-zmena-barvy.png" height="428"></a>

**Barva #1** = Barva textu kontaktních údajů

**Barva #2** = Barva pozadí sloupce / Barva košíku a kontaktních údajů obchodníka na mobilu

**Barva #3** = Barva linky oddělující položky košíku

**Barva #4** = Barva pozadí celkové částky

**Barva #5** = Barva šipky rozbalující košík v mobilní verzi

**Barva #6** = Barva pozadí tlačítka zrušení transakce

### Dejte si, prosím, pozor na tyto souvislosti:

1. Barevné schéma vždy testujte jak na počítači, tak na smartphonu. Řešení responsivity přebarvuje prvky v obou rozhraních jinak (viz např. následující bod 2)

2. Barvy #4 a #5 nesmí být stejné. V opačném případě nebude vidět tlačítko rozbalení košíku na mobilu. Barvu #5 doporučujeme nastavit stejnout jako barvu #6 (protože pozadí částky je vždy tmavé a barva #6 by měla být ze všech použitých barev nejsvětlejší)

3. Text celkové částky je vždy bílý. Volbou barvy zajistěte čitelnost textu.

4. Barva #6 vyplňuje tlačítko zrušení transakce, jehož text je vždy černý. Volbou barvy zajistěte čitelnost textu.

5. Kombinací barvy textu (#1) a pozadí (#2) zajistěte čitelnost textu.

6. Kombinací barvy pozadí (#2) a tlačítka zrušení transakce (#6) zajistěte zřetelnou viditelnost tlačítka pro zrušení transakce.

## Postup nahrání a aktivace barevného schématu v testovacím prostředí

Doporučujeme vyzkoušet kombinaci barev v testovacím prostředí (volaném na https://iapi.iplatebnibrana.csob.cz) a odladit si jeho vzhled před nasazením do produkčního systému. Schémata na testovacím prostředí nepodléhají schválení bankou, můžete si proto rychle otestovat různé varianty a odladit kombinaci. Znovu připomínáme nutnost otestovat schéma jak na desktopu, tak na smartphonu.

1. Přihlaste se do systému [ČSOB POS Merchant - Testovací prostředí](https://iposman.iplatebnibrana.csob.cz/posmerchant) - sekce platební brány, z ikon akcí platební brány (vpravo) vyberte "barevná schémata"
2. Nastavte všech šest barev schématu a uložte schéma. Systém automaticky schémata pojmenovává verzemi. 
3. V seznamu schémat se zobrazí nově nadefinované schéma, včetně náhledu barev
4. Aktivujte zobrazení schématu 
5. Schéma se začne na platební bráně zobrazovat nejpozději do 5ti minut od aktivace v kroku 4

## Postup nahrání a aktivace barevného schématu v produkčním prostředí

1. Přihlaste se do systému [ČSOB POS Merchant](https://posman.csob.cz) - sekce platební brány, z ikon akcí platební brány (vpravo) vyberte "barevná schémata"
2. Nastavte všech šest barev schématu a uložte schéma. Doporučujeme kopírovat kódy barev z nastavením testovacím prostředí. Systém automaticky schémata pojmenovává verzemi. 
3. V seznamu schémat se zobrazí nově nadefinované schéma, včetně náhledu barev
4. Vyčkejte na schválení barevného schématu bankou
5. Aktivujte zobrazení schématu 
6. Schéma se začne na platební bráně zobrazovat nejpozději do 5ti minut od aktivace v kroku 5

### Schválení barevného schématu

Barevné schéma podléhá schválení banky. Zamítnuta budou zejména ta schémata, které nezajišťují dostatečnou čitelnost textů celkové částky, tlačítka zrušení transakce a kontaktních údajů obchodníka.

## Dočasná (např. sezónní nebo výroční) výměna schématu

Chcete-li na platební bráně zobrazit jiné barevné schéma než vaše standardní (např. na Vánoce), nemažte původní schéma. V systému může být zavedeno a schváleno více než jedno schéma a v systému POS Merchant lze pomocí aktivace a deaktivace schématu vybírat konkrétní schéma k zobrazení na bráně. Následně se můžete kdykoli vrátit k původnímu schématu - jedním klikem v systému POS Merchant, bez schvalování.