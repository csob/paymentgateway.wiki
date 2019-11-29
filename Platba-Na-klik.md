## Jak probíhá platba Na klik a na co je vlastně dobrá

Platba Na klik umožňuje stálým zákazníkům platit výrazně pohodlněji a rychleji. Při první (registrační) transakci dává klient svolení s prováděním následných transakcí a provádí platbu standardním způsobem (přesměrování na bránu, zadání čísla karty, platnosti, CVC, 3D Secure proces). Při každé následující transakci již klient jen řekne, že chce použít kartu z předchozího nákupu. Komunikace s platební bránou se provede na pozadí, bez nutnosti zadávat znovu číslo karty, které je uloženo na platební bráně.

**Funkce Platby na klik není přístupná univerzálně, musí být ze strany ČSOB pro konkrétního obchodníka povolena. V nastavení se rozlišuje následná platba (1) do výše první (registrační) transakce, nebo (2) v libovolné výši. Výchozí nastavení omezuje následné platby částkou první transakce. Při aktivaci služby si prosím vyžádejte nastavení, které odpovídá způsobu použití platby Na klik ve vašem e-shopu.**

## Založení platby Na klik (vznik platební šablony)

První (registrační) transakce probíhá velice podobně jako běžná platba kartou na platební bráně. Jen s tím rozdílem, že v e-shopu si klient vybere uložení karty pro příští platby. Tento souhlas je bezpodmínečně nutné získat, není povolené souhlas skrývat a souhlas musí proběhnout aktivní volbou klienta (nejsou povolené "defaultně zaškrtnuté checkboxy"). Po získání souhlasu indikujete bráně při založení transakce, že chcete založit šablonu pro platbu Na klik (viz níže v technickém postupu). 

Registrační transakci pro Platbu na klik bohužel také není možné provést peněženkou MasterPass, ani pomocí Apple Pay. Zákazník musí kartu zadat na bráně a transakce musí být autorizována.

## Následné transakce Na klik (již bez zadávání čísla karty)

Následné transakce, které jsou již z pohledu klienta "Na klik" (nemusí zadávat karetní údaje, případně se platba děje bez jeho přítomnosti v e-shopu), jsou prováděny na pozadí, aniž by klient odcházel z e-shopu na platební bránu. Klient po celou dobu vidí pouze "točící se kolečko" v e-shopu. Transakce je potvrzena (zaplacena) nebo zamítnuta a tím končí. Výsledek platby se klient dozví v e-shopu.

## Doporučení pro řešení platby Na klik

1. **Vždy získejte souhlas klienta s prováděním plateb Na klik před platbou, nikoli po ní.** Souhlas klienta se založením šablony pro platbu Na klik potřebujete pro správné volání brány. Navíc máte před platbou větší šanci, že klient se bude Vaší žádosti věnovat (než po platbě, kdy je všechno hotovo a již na bráně se klient dozvídá, jak platba dopadla). 

2. **Vysvětlete klientovi, na co mu bude platba Na klik dobrá** a zdůrazněte, že data ukládá banka, nikoli e-shop. Vysvětlení vždy ušijte na míru kontextu Vašeho obchodu. Hodnota platby Na klik je jiná při objednávání rychlého rozvozu než při nákupu lednice. 

3. **Používejte platbu Na klik aktivně na mobilních webech a v mobilních aplikacích.** Hodnota funkce platby Na klik je na mobilním kanálu ještě vyšší než na desktopu. Tato pohodlná a rychlá platba je na mobilu nejpohodlnější platební metodou a odstraňuje jednu z největších bariér m-commerce z pohledu zákazníka - nepohodlnou platbu. 

4. **Pokud zpracování platby Na klik neprojde, vysvětlete klientovi, co se děje, a naveďte ho k alternativě.** Podle návratového kódu řekněte klientovi, zda byla jeho transakce odmítnuta (a důvod), nebo informujte klienta, že dříve uložená karta již není dostupná ([důvody viz níže](Platba-Na-klik#kdy-platba-na-klik-konč%C3%AD-nebo-je-zrušena)). Pokud není dostupná karta pro platbu Na klik, nabídněte klientovi založení nové a snažte se klienta udržet aktivního v rámci schématu opakované platby. 

## Kdy platba Na klik končí nebo je zrušena? 

Zákazník sice nemá možnost zrušit souhlas s prováděním plateb Na klik prostřednictvím vydavatele své karty, nicméně i přesto nastává několik situací, ve kterých již není platba Na klik možná:

1. Registrační transakce nebyla dokončena - pokud není registrační transakce dokončena a neprojde kompletním clearingem, nemůže být považována za registrační transakci k opakované platbě. 

1. Od poslední transakce Na klik, provedené kartou u obchodníka, uplynulo více než 12 měsíců.

1. Platnost karty zaregistrované pro platbu Na klik uplynula.

1. Registrační transakce (případně jakákoli transakce z řady) byla zpochybněna klientem nebo jeho vydavatelskou bankou (reklamačním procesem, tzv. chargeback)

1. Klient si u svého vydavatele nechal kartu zrušit nebo převydat.

## Platba na klik technicky

### První (registrační) transakce

- obchodník pošle při založení platby v rámci operace `payment/init` v parametru `payOperation` hodnotu `oneclickPayment` (platba je na bráně označena jako *šablona pro platby*);
- platba dále probíhá klasickým způsobem, tzn. plátce je z e-shopu obchodníka přesměrován na platební bránu pomocí operace `payment/process`, na platební bráně zadá potřebné údaje pro vlastní platbu (číslo karty, expiraci a CVC kód), po dokončení autorizace je plátce přesměrován z platební brány zpět na e-shop;
- vzniklá šablona pro platbu Na klik je připravena k použití.

### Následné platby Na klik

- obchodník volá na eAPI nejprve operaci `oneclick/init`. V parametrech odkazuje na dříve provedenou platbu, která byla označena jako *šablona pro platby*, tato platba musí být úspěšně autorizována;
- v rámci operace `oneclick/init` se nejprve ověří vstupní parametry, transakci se přidělí unikátní `payId`, které se vrátí v odpovědi zpět obchodníkovi;
- pro spuštění vlastní autorizace volá obchodník na eAPI operaci `oneclick/start`. Jako jeden ze vstupních parametrů předává payId platby Na klik přidělené v předchozím kroku. Platební brána provede načtení potřebných údajů z dříve provedené platby včetně čísla karty a expirace a požadavek se posílá do autorizace;
- výsledek autorizace obchodník ověří pomocí volání `payment/status`.

### Ověření stavu šablony pro platbu

Kromě výše uvedených operací může obchodník pomocí operace `oneclick/echo` ověřit, v jakém stavu se nachází *šablona pro platbu*. Pomocí této operace se můžete ještě před nabídnutím platby Na klik ujistit, že šablonu je možné použít. Pokud není šablona použitelná, platbu Na klik nenabízejte. Vysvětlete zákazníkovi, že platba dříve uloženou kartou již není možná a nabídněte uložení karty nové. Zabráníte tak zbytečnému odmítnutí platby a zvyšujete pravděpodobnost, že si zákazník uloží novou kartu.

Druhým příkladem použití je zjištění stavu šablony při zobrazování uložených karet v zákaznickém účtu. Podle výsledku volání `oneclick/echo` můžete v zobrazení graficky odlišovat aktivní a neaktivní šablony. U neaktivních lze případně nabízet výměnu za jinou kartu pomocí korunové registrační transakce.