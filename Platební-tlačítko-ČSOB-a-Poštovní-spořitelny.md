Platební tlačítko umožňuje platbu převodem z účtů ČSOB a Poštovní spořitelny, ke které ale na rozdíl od běžného převodu získává obchodník okamžitou garanci platby (bez ohledu na denní, či noční dobu). Z pohledu zpracování platby e-shopem je tak platba tlačítkem velice podobná platbě kartou. V reálném čase získává obchodník informaci o tom, zda byla/nebyla platba autorizována a vypořádání platby na účet obchodníka probíhá následující bankovní den. 

Oproti pouhému poskytnutí bankovních údajů k platbě objednávky zákazníkovi (typicky čáslo účtu a variabilní symbol) má platební tlačítko ještě jednu nespornou výhodu - inicializace platby probíhá automaticky a zákazník nemá po celou dobu možnost změnit platební údaje (nemůže se tak splést a v platebních údajích udělat chybu). 

Používáte-li již nyní eAPI platební brány ČSOB (i v jakékoli verzi nižší než 1.7), je pro vás použití platebního tlačítka velice jednoduché:

1. Životní cyklus platby je stejný, jako při platbě kartou a tento životní cyklus platby se od verze eAPI 1.0 nezměnil. Veškerá logika e-shopu, odvozená z životního cyklu platby, není přidáním platebního tlačítka jakkoli dotčena. V případě, že jste dosud používali platební tlačítka ČSOB a Poštovní spořitelny prostřednictvím systému PaySec, můžete PaySec API ze svého systému odebrat a platební tlačítka obsluhovat přes eAPI platební brány. 
1. Vypořádání transakcí je stejné jako v případě karet. Transakce platebním tlačítkem dostanete i na stejném výpisu.
1. Nechcete-li přímo implementovat platební tlačítko do svých stránek, nemusíte technicky na e-shopu dělat nic. Stačí si nechat v bance aktivovat platbu platebním tlačítkem a vaši zákazníci budou moci platbu tlačítkem vybrat na platební bráně.
1. Platbu tlačítkem lze zahájit přímo z e-shopu, aniž by zákazník musel jít přes platební bránu. Máte-li již naimplementované eAPI, stačí doplnit implementaci o jedno nové volání (`/payment/button`) dle [API specifikace](eAPI-v1.7#payment-button-operation).

### Jak probíhá transakce platebním tlačítkem - platba na bráně 

Po běžném přesměrování zákazníka z e-shopu na platební bránu si zákazník vybere platební tlačítko jako způsob, kterým chce zaplatit. Po kliku na tlačítko přesměruje platební brána zákazníka do internetového bankovnictví ČSOB nebo Poštovní spořitelny (podle toho, kterou bankovní značku zákazník používá). 

Zákazník se přihlásí do elektronického bankovnictví (pomocí uživatelského jména a hesla, dle pravidel konkrétního systému s potvrzením SMS kódem, nebo aplikací [ČSOB Smart klíč](https://www.csob.cz/portal/lide/produkty/internetove-a-mobilni-bankovnictvi/csob-smart-klic). Po přihlášení se zákazníkovi přímo otevře předvyplněný příkaz, ve kterém může změnit jen nedůležité údaje (např. si může k platbě napsat poznámku). Platbu zákazník podepíše SMS kódem, čipovou kartou, nebo aplikací [ČSOB Smart klíč](https://www.csob.cz/portal/lide/produkty/internetove-a-mobilni-bankovnictvi/csob-smart-klic) a následně je automaticky přesměrován zpět na platební bránu. Po vyhodnocení transakce, které trvá několik vteřin, je zákazník přesměrován zpět do e-shopu. Pokud se platba tlačítkem nepovede, zůstává zákazník na platební bráně, kde může zaplatit i jiným způsobem (platební kartou, nebo peněženkou MasterPass). 

### Jak probíhá transakce platebním tlačítkem - platba přímo v e-shopu

Přímá integrace platebních tlačítek do e-shopu nabízí rychlejší a pohodlnější platbu pro zákazníka. Samotný proces platby v elektronickém bankovnictví je stejný jako v případě platby tlačítkem umístěném na bráně (přesměrování do elektronického bankovnictví, podpis platby a návrat). Samotná platební brána je ale do platebního procesu vstupuje pouze na pozadí a zákazník vstupuje do elektronického bankovnictví přímo z e-shopu. Pro implementaci tlačítek přímo do e-shopu je použita nová API metoda `/payment/button` dle [popisu ve specifikaci API](eAPI-v1.7#payment-button-operation). Samotná platební tlačítka pro umístění do e-shopu naleznete společně s logy ostatních platebních metod [zde](Loga-platebn%C3%ADch-metod,-karetn%C3%ADch-asociac%C3%AD-a-3D-Secure).

### Platba tlačítkem na mobilu a tabletu

Platbu tlačítkem na smartphonu nebo tabletu dokáže zjednodušit aplikace mobilního bankovnictví ČSOB SmartBanking nebo SmartBanking Poštovní spořitelny. Platí-li zákazník na mobilním zařízení, nabídne mu brána dokončení platby v běžném elektronickém bankovnictví, nebo ve SmartBankingu. Platební brána zajistí zpracování platby i přesměrování zákazníka z aplikace SmartBanking na návratovou URL, specifikovanou obchodníkem.

### Vypořádání plateb a výpisy

Transakce platebními tlačítky za jeden den budou na váš účet obchodníka připsány následující bankovní den. Platby tlačítkem jsou součástí stejných výpisů, jako platby karetní. Způsob vypořádání je tedy stejný jako u karet a umožňuje provozovat v e-shopu jen jednu párovací logiku pro všechny platební metody, nabízené ČSOB platební bránou.

### Návraty plateb

Návraty plateb se provádějí na běžný účet klienta, ze kterého bylo placeno. Nemusíte je provádět ručně v bance - stejně jako v případě platebních karet se transakce vrací prostřednictvím platební brány a její funkce `/payment/refund`. Vůči jedné transakci můžete poslat více vratek, nicméně vždy jen do výše původní transakce.
