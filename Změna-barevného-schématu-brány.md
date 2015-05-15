Na platební bráně můžete změnit barevnost levého sloupce, který obsahuje údaje o vás jako o obchodníkovi (zejména logo a kontakty), košík a celkovou částku. Pro změnu barevnosti budete potřebovat nadefinovat celkem šest barev a dávat pozor na jejich vzájemné souvislosti. 

<a href="https://github.com/csob/paymentgateway/wiki/img/Barevna_schemata_brany.png"><img src="https://github.com/csob/paymentgateway/wiki/img/Barevna_schemata_brany.png" height="428"/></a>
<a href="https://github.com/csob/paymentgateway/wiki/img/mobile-zmena-barvy.png"><img src="https://github.com/csob/paymentgateway/wiki/img/mobile-zmena-barvy.png" height="428"></a>

**Barva #1** = Barva textu kontaktních údajů

**Barva #2** = Barva pozadí sloupce / Barva košíku a kontaktních údajů obchodníka na mobilu

**Barva #3** = Barva linky oddělující položky košíku

**Barva #4** = Barva pozadí celkové částky

**Barva #5** = Barva šipky rozbalující košík v mobilní verzi

**Barva #6** = Barva pozadí tlačítka zrušení transakce

Nastavení barev proveďte v administrační sekci systému [ČSOB POS Merchant](https://posman.csob.cz/).

### Dejte si, prosím, pozor na tyto souvislosti:

1. Barevné schéma vždy testujte jak na počítači, tak na smartphonu. Řešení responsivity přebarvuje prvky v obou rozhraních jinak (viz např. následující bod 2)

2. Barvy #4 a #5 nesmí být stejné. V opačném případě nebude vidět tlačítko rozbalení košíku na mobilu. Barvu #5 doporučujeme nastavit stejnout jako barvu #6 (protože pozadí částky je vždy tmavé a barva #6 by měla být ze všech použitých barev nejsvětlejší)

3. Text celkové částky je vždy bílý. Volbou barvy zajistěte čitelnost textu.

4. Barva vyplňuje tlačítko zrušení transakce, jehož text je vždy černý. Volbou barvy zajistěte čitelnost textu.

5. Kombinací barvy textu (#1) a pozadí (#2) zajistěte čitelnost textu.

6. Kombinací barvy pozadí (#2) a tlačítka zrušení transakce (#6) zajistěte zřetelnou viditelnost tlačítka pro zrušení transakce.

### Schválení barevného schématu

Barevné schéma podléhá schválení banky. Zamítnuta budou zejména ta schémata, které nezajišťují dostatečnou čitelnost textů celkové částky, tlačítka zrušení transakce a kontaktních údajů obchodníka.