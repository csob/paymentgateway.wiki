## Při odeslání požadavku na native API se vrací http status 400, bad request

Pravděpodobně se jedná o špatný podpis požadavku. Nejčastější chyby a opomenutí jsou následující:

- řetězec pro výpočet podpisu je chybný nebo je použit špatný algoritmus pro podpis požadavku, více viz [specifikace v rámci eAPI](Podpis-požadavku-a-ověření-podpisu-odpovědi)
- používá se špatný privátní klíč obchodníka pro podpis požadavku (jedná se např. o záměnu privátního klíče pro integrační a produkční prostředí)
- v případě parametru closePayment u operace `payment/init` se do řetězce pro podpis nevkládá povolená hodnota `true` nebo `false`, ale (v případě použití php) hodnota 1 nebo 0

## Jaký algoritmus nastavit při vytváření a ověřování podpisu?

Pro podepisování je potřeba použít algoritmus založený na SHA-1 (pro eAPI v1.7 a nižší), nebo SHA-256 (pro eAPI v1.8 a vyšší). Například v Javě je potřeba použít při inicializaci třídy `java.security.Signature` algoritmus "SHA256withRSA", v PHP je potřeba použít pro volání funkcí `openssl_sign()` a `openssl_verify()` algoritmus "OPENSSL_ALGO_SHA256".

[Příklad podepisování v Javě](https://github.com/csob/paymentgateway/blob/master/Integration%20Examples/eAPI%20v1.8/java/eAPI-v18-connector/src/main/java/cz/monetplus/mips/eapi/v18/service/CryptoServiceImpl.java)

[Příklad podepisování v .NET](https://github.com/csob/paymentgateway/blob/master/Integration%20Examples/eAPI%20v1.8/dotNET/CsobGatewayExampleSnippet.cs)

## Kolik může košík obsahovat položek?

Ve verzi v1.0, v1.5, v1.6, v1.7 a v1.8 musí být v košíku nejméně jedna (například "dobití kreditu"), nejvýše dvě položky (například "nákup na mujobchod" a "poštovné"). 

## Při odesílání payment/init se vrací chybový kód 900

Pozor na správné zformátování položek košíku, platební brána očekává pro parametr `cart` seznam prvků, tzn. položky musí být uzavřeny v `[` a `]`, a to i v případě, že košík obsahuje jen jednu položku.

správně: 
```
"cart":[ { "name":"Rezervace", "quantity":1, "amount":10000 } ]
```

špatně: 
```
"cart": { "name":"Rezervace", "quantity":1, "amount":10000 }
```

Pozor na formátování parametru extensions pro EET, je třeba jej formátovat také jako pole, ne jako objekt. 
```
"extensions":[ { "extension": "eetV3", "dttm": "20170125131559", "data": { "premiseId": 181, "cashRegisterId": "00/2535/CN58", "totalPrice": 17896.00 }, "signature": "base64-encoded-extension-signature" } ]
```

## Jak načíst veřejný klíč ve formátu PEM?

Veřejný klíč platební brány potřebný na straně obchodníka k ověření podpisu odpovědi je distribuován v textovém PEM formátu. Níže jsou uvedeny příklady jeho inicializace před vlastním použitím v programovacích jazycích Java, PHP a pro platformu .NET.

### JAVA

```
String publicKeyFileName = "test.pub";
String content = FileUtils.readFileToString(new File(publicKeyFileName));
content = StringUtils.remove(content, "-----BEGIN PUBLIC KEY-----");
content = StringUtils.remove(content, "-----END PUBLIC KEY-----");
X509EncodedKeySpec keySpec = new X509EncodedKeySpec(Base64.decodeBase64(content));
KeyFactory keyFactory = KeyFactory.getInstance("RSA");
PublicKey publicKey = keyFactory.generatePublic(keySpec);
```

### PHP

```
$publicKeyFileName = "test.pub";
$fp = fopen ($publicKeyFileName, "r" );
if (! $fp) {
    throw new Exception ( "Public key " . $publicKeyFileName . " not found" );
}
$content = fread ($fp, filesize ( $publicKeyFileName ) );
fclose ( $fp );
$publicKey = openssl_get_publickey ( $content );
```

### .NET

Ukázka načítání klíče pro podepisování a ověřování podpisu je [v samostatném snippetu]
(https://github.com/csob/paymentgateway/blob/master/Integration%20Examples/eAPI%20v1.6/dotNET/CsobGatewayExampleSnippet.cs).

## Při odeslání payment/process se vrací http status 404, not found

Operace [`payment/process`](https://github.com/csob/paymentgateway/wiki/eAPI-v1-CZ#get--httpsapiplatebnibranacsobczapiv1paymentprocess-) se volá pomocí http metody `GET`. Zkontrolujte, zda je poslední část url - parametr `signature` - "URL encoded". Vzhledem k tomu, že podpis požadavku je přenášen v kódování Base64, obsahuje pravděpodobně i znak `/`. Platební brána takto nesprávně formátovaný požadavek nepřijme (nemůže načíst správně parametr `signature`).

## Legacy API (migrace z GP Webpay) a ověření stavu platby
Legacy API neumožňuje ověření stavu platby. Operace [`payment/status`] je podporovaná v [eAPI](https://github.com/csob/paymentgateway/wiki/eApi-v1-CZ#payment-status-operation).

## Jaké časové pásmo použít pro vyplnění hodnoty parametru dttm?
Pro parametr `dttm` posílaný v požadavcích na platební bránu doporučujeme vyplnit hodnotu pro časové pásmo `Europe/Prague`. Stejné časové pásmo je použito pro vyplnění parametru `dttm` v odpovědích z platební brány. Přínosem pro obchodníka bude snazší orientace při dohledávání případných problémů v odesílaných požadavcích, platební brána nicméně nijak nekontroluje nastavené časové pásmo. Tento parametr je primárně použit pro výpočet podpisu. 

## Jaké kódování použít pro české znaky v JSON datech?
Texty předávané v JSON požadavcích je potřeba kódovat v UTF-8.

## Založení platby proběhne neúspěšně z důvodu chybové SSL hlášky?
Je možné, že používáte nepodporovanou/starou verzi openssl, případně kryptografické protokoly SSL v2/v3/tls1.0 nebo tls1.1. Doporučujeme tedy aktualizovat verzi OpenSSL s podporou nejméně TLS v1.2 v případě výskytu níže uvedené hlášky.
```
reason: error:14077410:SSL routines:SSL23 _GET_SERVER_HELLO:sslv3 alert handshake failure
```
Integrace - TLS v1.2 vyžadováno od 12/2017

Produkce - TLS v1.2 vyžadováno od 07/2018

## Založení platby proběhne neúspěšně z důvodu nedůvěryhodného certifikátu při komunikaci s eAPI

Server obchodníka, na kterém běží jeho e-shop, komunikuje s eAPI pomocí adresy https://api.platebnibrana.csob.cz zabezpečené pomocí https protokolu. Obchodník na straně e-shopu v rámci integrace nastavuje nejenom adresu serveru platební brány, ale podle typu použité technologie (např. Java) musí/může provést i dodatečnou konfiguraci spočívající v přidání jednoho nebo více certifikátů, které jsou vystaveny pro https://api.platebnibrana.csob.cz do tzv. *truststore* souboru. Tímto způsobem je na straně e-shopu nastaveno, že při navazování bezpečného spojení s https://api.platebnibrana.csob.cz má e-shop tomuto serveru důvěřovat. Implementace důvěry certifikátů je na rozhodnutí programátora třetí aplikace. Doporučujeme tuto integraci z bezpečnostních důvodů používat.

Certifikát pro https://api.platebnibrana.csob.cz je vydáván na omezenou dobu. Aktuální platnost a výměna je popsána v sekci [Výměna certifikátu](%C4%8Cast%C3%A9-technick%C3%A9-dotazy#v%C3%BDm%C4%9Bna-certifik%C3%A1tu-httpsapiplatebnibranacsobcz).

V případě problémů s navázáním spojení s https://api.platebnibrana.csob.cz je potřeba stáhnout nový certifikát z https://api.platebnibrana.csob.cz včetně všech CA certifikátů, kterými je tento nový certifikát podepsán. Tento nový certifikát včetně souvisejících CA certifikátů je pak potřeba přidat do truststore souboru (např. Java).

To, zda je nutné provést výše popsané přidání jednoho nebo více certifikátů do truststore souboru, závisí na konkrétním nastavení daného systému, na němž běží e-shop obchodníka. Je možné, že systém obchodníka, na kterém běží e-shop, používá v případě Java technologie defaultní *cacerts* soubor, ve kterém jsou uloženy kořenové certifikáty dodávané v rámci instalačního balíku Javy. V takovém případě s největší pravděpodobností nebude nutné provádět žádné úpravy (nový certifikát pro https://api.platebnibrana.csob.cz je podepsán pomocí certifikátu certifikační autority, který je podepsán kořenovým certifikátem uloženým v tomto *cacerts* souboru, kořenový certifikát je pro původní i nový certifikát pro https://api.platebnibrana.csob.cz stejný). Je potřeba mít také updatovaný JAVA balíček, ve kterém jsou aktuální CA certifikáty.

### Výměna certifikátu [https://api.platebnibrana.csob.cz](https://api.platebnibrana.csob.cz/api)

To se týká zákazníků, kteří mají implementováno ověření důvěry certifikátů na [https://api.platebnibrana.csob.cz](https://api.platebnibrana.csob.cz/api).

Konec platnosti serverového certifikátu je v pondělí 27. září ‎2021. Měsíc předem zde bude zveřejněn termín výměny serverového certifikátu za nový. Pozor s novým certifikátem se mění i všechny nadřazené CA certifikáty.

Aktuální certifikát je možné nalézt na [https://api.platebnibrana.csob.cz](https://api.platebnibrana.csob.cz/api).

### Transakce platebním tlačítkem ČSOB / Poštovní spořitelny je klientem z účtu zaplacena, v POS Merchantu ji vidím jako autorizovanou, ale v mém e-shopu je transakce zamítnuta

Transakce platebním tlačítkem má jedno specifikum v životním cyklu - autorizovaná transakce se okamžitě dostane do stavu 8. Je možné, že váš e-shop vyhodnocuje jako "zaplaceno" pouze stavy 4 a 7. Je tedy nutné provést drobný zásah do integrace v e-shopu.

## Vygenerovaný klíč nelze automaticky stáhnout v Safari prohlížeči
Místo stažení se vygenerovaný klíč v [keygen aplikaci](https://platebnibrana.csob.cz/keygen/) ve starších verzích prohlížeče Safari pouze zobrazí na stránce. Pokud nemůžete aktualizovat na novější verzi Safari, doporučujeme manuálně uložit pomocí ⌘+S.