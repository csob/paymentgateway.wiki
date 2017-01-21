### Novinky ve verzi platební brány 1.7 (a s ní souvisejícím eAPI 1.7)

**MasterPass**

Platební brána nově podporuje platbu peněženkami dle globálního standardu MasterPass. Nová platební metoda bude dostupná pro všechny obchodníky přímo na platební bráně (tj. klient si může MasterPass jako preferovanou platbu vybrat po přesměrování na bránu). Chcete-li nabídnout zákazníkům komfortnější platbu MasterPass, můžete využít nových API funkcí (`payment/masterpass`) a vyvolávat platbu MasterPass přímo z e-shopu, bez potřeby přesměrování na platební bránu. Během takto implementované platby můžete z digitální peněženky MasterPass přijmout i adresu a další údaje klienta, které pak klient nemusí u vás v e-shopu vyplňovat.

Spuštění podpory MasterPass předpokládáme v první polovině února 2017. Implementovat a testovat prosti prostředí iBrána můžete již nyní dle specifikace eAPI 1.7.

**Platební tlačítka ČSOB a ERA**

V souvislosti s uzavíráním platebního systému PaySec přebírá platební brána zpracování transakcí platebními tlačítky ČSOB a ERA. Podobně jako u MasterPass je platba tlačítkem dostupná na bráně (bez nutnosti implementace v e-shopu), nebo jako přímá integrace do e-shopu pomocí nových API funkcí `payment/button`.

Spuštění podpory MasterPass předpokládáme v dubnu 2017. Implementovat a testovat prosti prostředí iBrána můžete již nyní dle specifikace eAPI 1.7.

### Novinky ve verzi platební brány 1.6 (a s ní souvisejícím eAPI 1.6)

**Platba na klik**

Platba na klik je rozšíření a vylepšení opakované platby, která byla dostupná v eAPI 1.5. Zpracování je nyní spolehlivější, odolnější proti rozpadu komunikace mezi e-shopem a platební bránou. Vašim registrovaným klientům, kteří již dříve nakoupili a dali svolení s uložením karty na platební bráně, můžete nabídnout platbu opravdu na jedno kliknutí. 

**Řízení času na zaplacení pro každou transakci**

Do verze 1.5 měl klient na zaplacení vždy 30 minut. Ve verzi 1.6 můžete tento čas měnit ("čas životnosti transakce") na úrovni každé transakce (pomocí nového parametru při inicializaci platby). Tato funkce najde využití při prodeji služeb, které mají omezenou dobu rezervace (např. jízdenky, letenky) a s výchozím časem 30 minut by se mohlo stát, že klient zaplatí po vypršení rezervace. 

**Vlastní generování klíčů**

Nechcete-li použít pro generování šifrovacích klíčů (nutných pro podepisování požadavků na platební bránu) náš online generátor, můžete si klíče vygenerovat sami a bance pouze poskytnout veřejnou část pro validaci podpisu. 

**Podpora multibrandingu**

Prodáváte-li pod více značkami, ale prodejcem je jedna firma (jedno IČO), můžete na úrovni každé transakce nastavit barevné schéma a logo. 

**Koncept API rozšíření (extensions)**

API rozšíření přinášejí nové funkcionality bez vlivu na základní konstrukci API volání a lze je přidávat jednodušším způsobem, protože nemají vliv na výpočet podpisu volání. První rozšíření, zpřístupněné ve verzi 1.6 přidává do odpovědi na autorizaci transakce informaci o datumu zaúčtování. Zjednoduší tak interní účetní procesy obchodníka, který od okamžiku zpracování transakce ví, který den transakce přijde na účet.