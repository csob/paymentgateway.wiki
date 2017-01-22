### Novinky ve verzi platební brány 1.6 (a s ní souvisejícím eAPI 1.6)

[Dokumentace eAPI v1.6](https://github.com/csob/paymentgateway/wiki/eAPI-1.6)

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

### eAPI 1.5

[Dokumentace eAPI v1.5](https://github.com/csob/paymentgateway/wiki/eAPI-1.5)

### eAPI 1.0

[Dokumentace eAPI v1](https://github.com/csob/paymentgateway/wiki/eAPI-v1-CZ)