Mobilní aplikace MasterPass by MasterCard (dříve InCard MasterPass) je v ČR a Střední Evropě nejrozšířenější peněženkou MasterPass. Protože tato peněženka je mobilní aplikací, umožňuje při platbě na smartphonech a tabletech předání platby do aplikace - a to jak z browseru, tak z jiné mobilní aplikace.

Řešíte-li integraci do mobilního webu (např. mobilní verze e-shopu), není třeba nic řešit. Platební brána po přesměrování klienta na bránu vše obstará za vás, resp. přímá integrace do e-shopu bez dalších zásahů řeší i platbu českou aplikací MasterPass by MasterCard.  

Vzhledem k omezením na obou hlavních mobilních operačních systémech ale třeba věnovat větší pozornost implementaci do mobilních aplikací. Doporučujeme otvírat platební bránu, resp. přímou MasterPass integraci v externím browseru. Toto řešení funguje spolehlivě na Androidu i iOS verze 10.

Druhou možností (provozovatelem aplikace MasterPass by MasterCard nedoporučovanou) je použití webview. To ale funguje spolehlivě pouze na iOS do verze 9. Pro funkčnost na iOS 10 a Androidu je třeba implementaci doplnit:

Android - implementovat overrideURLLoading např. dle návodu [zde](http://stackoverflow.com/questions/3583264/support-for-other-protocols-in-android-webview) (externí odkaz).

iOS - od verze 10 je nutné v aplikaci povolit URL schémata, která je povoleno otevřít z webview. Do info.plist vaší aplikace je nutné přidat pro českou aplikaci MasterPass by MasterCard:

```
<key>LSApplicationQueriesSchemes</key>
<array>
 <string>com.wnwallet.mcm</string>
 <string>cz.csob.mcmobile.era</string>
</array>
```

Pokud není webview implementace doplněna o tato opatření, nemůže se MasterPass ve webview korektně. Platba MasterPass je sice zahájena, ale klientovi nebude fungovat přechod do aplikace MasterPass by MasterCard. 