## Při odeslání požadavku na native API se vrací http status 400, bad request

Pravděpodobně se jedná o špatný podpis požadavku. Nejčastější chyby a opomenutí jsou následující:

- řetězec pro výpočet podpisu je chybný nebo je použit špatný algoritmus pro podpis požadavku, více viz [specifikace v rámci native API](https://github.com/csob/paymentgateway/wiki/eAPI-v1-CZ#sestaven%C3%AD-podpisu-vol%C3%A1n%C3%AD)
- používá se špatný privátní klíč obchodníka pro podpis požadavku (jedná se např. o záměnu privátního klíče pro integrační a produkční prostředí)
- v případě parametru closePayment u operace `payment/init` se do řetězce pro podpis nevkládá povolená hodnota `true` nebo `false` ale (v případě použití php) hodnota 1 nebo 0

## Jaký algoritmus nastavit při vytváření a ověřování podpisu?

Pro podepisování je potřeba použít algoritmus založený na SHA-1. Například v Javě je potřeba použít při inicializaci třídy `java.security.Signature` algoritmus "SHA1withRSA", v PHP je potřeba použít "OPENSSL_ALGO_SHA1", což je defaultní algoritmus pro funkce `openssl_sign()` a `openssl_verify()`.

[Příklad podepisování v Javě](https://github.com/csob/paymentgateway/blob/master/Integration%20Examples/eAPI%20v1.6/java/eAPI-v16-connector/src/main/java/cz/monetplus/mips/eapi/v16/service/CryptoServiceImpl.java)

[Příklad podepisování v .NET](https://github.com/csob/paymentgateway/blob/master/Integration%20Examples/eAPI%20v1.6/dotNET/CsobGatewayExampleSnippet.cs)

## Kolik může košík obsahovat položek?

Ve verzi v1, v1.5, v1.6 musí být v košíku nejméně jedna (například "dobití kreditu"), nejvýše dvě položky (například "nákup na mujobchod" a "poštovné"). Omezení je dáno grafickou úpravou platební brány a v další verzi bude limit položek výrazně posunut.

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

Pozor na formátování parametru extensions pro EET, je třeba jej formátovat také jako pole a ne jako objekt. 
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
(https://github.com/csob/paymentgateway/blob/master/Integration%20Examples/eAPI%20v1.6/dotNET/CsobGatewayExampleSnippet.cs)

## Při odeslání payment/process se vrací http status 404, not found

Operace [`payment/process`](https://github.com/csob/paymentgateway/wiki/eAPI-v1-CZ#get--httpsapiplatebnibranacsobczapiv1paymentprocess-) se volá pomocí http metody `GET`. Zkontrolujte prosím, zda je poslední část url - parametr `signature` - "URL encoded". Vzhledem k tomu, že podpis požadavku je přenášen v kódování Base64, obsahuje pravděpodobně i znak `/`. Platební brána takto nesprávně formátovaný požadavek nepřijme (nemůže načíst správně parametr `signature`).

## Legacy API (migrace z GP Webpay) a ověření stavu platby
Legacy API neumožňuje ověření stavu platby. Operace [`payment/status`] je podporovaná v [eAPI](https://github.com/csob/paymentgateway/wiki/eApi-v1-CZ#payment-status-operation)

## Jaké časové pásmo použít pro vyplnění hodnoty parametru dttm?
Pro parametr `dttm` posílaný v požadavcích na platební bránu doporučujeme vyplnit hodnotu pro časové pásmo `Europe/Prague`. Stejné časové pásmo je použito pro vyplnění parametru `dttm` v odpovědích z platební brány. Přínosem pro obchodníka bude snažší orientace při dohledávání případných problémů v odesílaných požadavcích, platební brána nicméně nijak nekontroluje nastavené časové pásmo, tento parametr je primárně použit pro výpočet podpisu. 

## Jaké kódování použít pro české znaky v JSON datech?
Texty předávané v JSON požadavcích je potřeba kódovat v UTF-8.

## Založení platby proběhne neúspěšně z důvodu chybové SSL hlášky?
Je možné, že používáte nepodporovanou/starou verzi openssl, případně krytografické protokoly SSL v2/v3/tls1.0 nebo tls1.1. Doporučujeme tedy aktualizovat verzi OpenSSL s podporou nejméně TLS v1.2, v případě výskytu níže uvedené hlášky.
```
reason: error:14077410:SSL routines:SSL23 _GET_SERVER_HELLO:sslv3 alert handshake failure
```
Integrace - TLS v1.2 vyžadováno od 12/2017

Produkce - TLS v1.2 vyžadováno od 07/2018

## Založení platby proběhne neúspěšně z důvodu nedůvěryhodného certifikátu při komunikaci s eAPI

Server obchodníka, na kterém běží jeho e-shop, komunikuje s eAPI pomocí adresy https://api.platebnibrana.csob.cz zabezpečené pomocí https protokolu. Obchodník na straně e-shopu v rámci integrace nastavuje nejenom adresu serveru platební brány, ale podle typu použité technologie (např. Java) musí/může provést i dodatečnou konfiguraci spočívající v přidání jednoho nebo více certifikátů, které jsou vystaveny pro https://api.platebnibrana.csob.cz do tzv. *truststore* souboru. Tímto způsobem je na straně eshopu nastaveno, že při navazování bezpečného spojení s https://api.platebnibrana.csob.cz má eshop tomuto serveru důvěřovat. Implementace důvěry certifikátů je na rozhodnutí programátora třetí aplikace. Doporučujeme tuto integraci z bezpečnostních důvodů používat.

Certifikát pro https://api.platebnibrana.csob.cz je vydáván na omezenou dobu. Aktuální platnost a výměna je popsána v sekci [Výměna certifikátu](https://github.com/csob/paymentgateway/wiki/%C4%8Cast%C3%A9-technick%C3%A9-dotazy#v%C3%BDm%C4%9Bna-certifik%C3%A1tu-httpsapiplatebnibranacsobcz)

V případě problémů s navázáním spojení s https://api.platebnibrana.csob.cz je potřeba stáhnout nový certifikát z https://api.platebnibrana.csob.cz včetně všech CA certifikátů, kterým je tento nový certifikát podepsán. Je potřeba tento nový certifikát včetně souvisejících CA certifikátů přidat do truststore souboru (např. Java).

To, zda je nutné provést výše popsané přidání jednoho nebo více certifikátů do truststore souboru závisí na konkrétním nastavení daného systému, na kterém běží e-shop obchodníka. Je možné, že systém obchodníka na kterém běží e-shop používá v případě Java technologie defaultní *cacerts* soubor, ve kterém jsou uloženy kořenové certifikáty dodávané v rámci instalačního balíku Javy. V takovém případě s největší pravděpodobností nebude nutné provádět žádné úpravy (nový certifikát pro https://api.platebnibrana.csob.cz je podepsán pomocí certifikátu certifikační autority, který je podepsán kořenovým certifikátem uloženým v tomto *cacerts* souboru. Kořenový certifikát je pro původní i nový certifikát pro https://api.platebnibrana.csob.cz stejný). Je potřeba mít také updatovaný JAVA balíček, ve kterém jsou aktuální CA certifikáty.

### Výměna certifikátu https://api.platebnibrana.csob.cz


Týká se to zákazníků, kteří mají implementováno ověření důvěry certifikátů na https://api.platebnibrana.csob.cz.

Konec platnosti serverového certifikátu je v pátek 18. ‎října ‎2019. Měsíc předem bude zde zveřejněn termín výměny serverového certifikátu za nový. Pozor s novým certifikátem se mění i všechny nadřazené CA certifikáty.

Aktuální certifikát je možné nalést zde https://api.platebnibrana.csob.cz

**K výměně certifikátu dojde dne 25.9.2019 v 6:00.** Prosíme o stáhnutí certifikátu a uložení do svých aplikací, 
pokud podporujete validaci certifikátu ze strany serveru.
Aktuální certifikáty po 25.9.2019 ke stáhnutí zde:

Serverový certifikát pro api.platebnibranu.csob.cz:

```
-----BEGIN CERTIFICATE-----
MIIH1DCCBrygAwIBAgIQBjJMjUb2zX2sKLlAeunMqTANBgkqhkiG9w0BAQsFADB1
MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3
d3cuZGlnaWNlcnQuY29tMTQwMgYDVQQDEytEaWdpQ2VydCBTSEEyIEV4dGVuZGVk
IFZhbGlkYXRpb24gU2VydmVyIENBMB4XDTE5MDgyNzAwMDAwMFoXDTIxMDgzMTEy
MDAwMFowgdQxHTAbBgNVBA8MFFByaXZhdGUgT3JnYW5pemF0aW9uMRMwEQYLKwYB
BAGCNzwCAQMTAkNaMREwDwYDVQQFEwgwMDAwMTM1MDELMAkGA1UEBhMCQ1oxDzAN
BgNVBAgTBlByYWd1ZTEQMA4GA1UEBxMHUHJhaGEgNTEtMCsGA1UEChMkQ2Vza29z
bG92ZW5za2Egb2JjaG9kbmkgYmFua2EsIGEuIHMuMQwwCgYDVQQLEwNJQ1QxHjAc
BgNVBAMTFXBsYXRlYm5pYnJhbmEuY3NvYi5jejCCASIwDQYJKoZIhvcNAQEBBQAD
ggEPADCCAQoCggEBALmjJd1lQIkaqK89W/wAEXk5/QQj92E3WghA6FjPD8N9dik8
1IyzO1eZKLY3jbBKhOYTxLyKF8YRiEPMj1sSOvjbNwL3upzDlDb9ms5AIgLIwbuN
j9ZNpRDXzdmVQg+7uHVv3czYQtbaSvaic4IX5oKfT3zeGx9Y7L8sqR1Wyfwh+uJF
yk5dxPc/p/4GcsZXiz8DMJbeIWFvrWkfXuVLBFi0wXDfh3lskyZzSv5cq0Cyod61
v8YZl5GLPeH1zPdFVc+UB6No/yGOw4nCa8L1m0DabFSa5nIYukbJntmpqNjROb2I
luM2WhTeXpSeytiUrET/g0FI9JAfdPEkZ4ZrYCMCAwEAAaOCA/4wggP6MB8GA1Ud
IwQYMBaAFD3TUKXWoK3u80pgCmXTIdT4+NYPMB0GA1UdDgQWBBTBjhP9Ex1ntpLV
NegaxEV4DZUqrzCBqQYDVR0RBIGhMIGeghlhcGkucGxhdGVibmlicmFuYS5jc29i
LmN6ghh3cy5wbGF0ZWJuaWJyYW5hLmNzb2IuY3qCGm9wZXIucGxhdGVibmlicmFu
YS5jc29iLmN6ghl2YXMucGxhdGVibmlicmFuYS5jc29iLmN6ghl3d3cucGxhdGVi
bmlicmFuYS5jc29iLmN6ghVwbGF0ZWJuaWJyYW5hLmNzb2IuY3owDgYDVR0PAQH/
BAQDAgWgMB0GA1UdJQQWMBQGCCsGAQUFBwMBBggrBgEFBQcDAjB1BgNVHR8EbjBs
MDSgMqAwhi5odHRwOi8vY3JsMy5kaWdpY2VydC5jb20vc2hhMi1ldi1zZXJ2ZXIt
ZzIuY3JsMDSgMqAwhi5odHRwOi8vY3JsNC5kaWdpY2VydC5jb20vc2hhMi1ldi1z
ZXJ2ZXItZzIuY3JsMEsGA1UdIAREMEIwNwYJYIZIAYb9bAIBMCowKAYIKwYBBQUH
AgEWHGh0dHBzOi8vd3d3LmRpZ2ljZXJ0LmNvbS9DUFMwBwYFZ4EMAQEwgYgGCCsG
AQUFBwEBBHwwejAkBggrBgEFBQcwAYYYaHR0cDovL29jc3AuZGlnaWNlcnQuY29t
MFIGCCsGAQUFBzAChkZodHRwOi8vY2FjZXJ0cy5kaWdpY2VydC5jb20vRGlnaUNl
cnRTSEEyRXh0ZW5kZWRWYWxpZGF0aW9uU2VydmVyQ0EuY3J0MAwGA1UdEwEB/wQC
MAAwggF+BgorBgEEAdZ5AgQCBIIBbgSCAWoBaAB3ALvZ37wfinG1k5Qjl6qSe0c4
V5UKq1LoGpCWZDaOHtGFAAABbNT9P2oAAAQDAEgwRgIhAI0mF0HlMb3zxSqwZxiS
KIkZ5k4+PZtX5HH1EPV3OzDiAiEA4zL96vhYSxQ5up5rrcXuSzaGVLbhmSfdN+L5
+oUIWRcAdQBWFAaaL9fC7NP14b1Esj7HRna5vJkRXMDvlJhV1onQ3QAAAWzU/T/W
AAAEAwBGMEQCIGjMOVa4G+4kdel54CQ0I4w8wjlWykbY/Tbh9cCMCzdfAiABICnJ
Tx+rOWVZ6NGRxYwPgGfV8QB8mgf8k/FXXr95bAB2AId1v+dZfPiMQ5lfvfNu/1aN
R1Y2/0q1YMG06v9eoIMPAAABbNT9QS0AAAQDAEcwRQIhAOviMNJhxDFP69Z0gfTP
mmy4v8YwkE6UgL97ZcLHEiPmAiA8gj/EXUmdrE0UGv3+whxt9u3YJgnKjwr6qFZl
7HII2TANBgkqhkiG9w0BAQsFAAOCAQEAUBiIIqTTNYy/Em2fZdaRLqmXrQrTJM+U
N7kN1+mPZHfPpUftAHwS6oJxxGtNA0lkHLdMI30YOTeDzd5VCXHP/Xu0eqGB/4P/
trqfsFfjoeZ8KW9FCeuqRBkIfCSqide2f6c1xOaDd+dEiDHF3Fo6XGtifrAmd7wl
LOYngievQ94ujyeoL+Ac2/npYx1KIcn1gLi1xsXuHA3XB6EsG3pRDTb9C5RJRfQk
ZseI9bLhpZ83k3gNTnAO+0aT5Hw4X2So+36U6d56E0ZzEB3mhQHBsp93PhtPr5rO
DovseSQB9eaFNeE68GfDD2VwVwd4r5RgvdLzncjFBluX/gAMmq6h5A==
-----END CERTIFICATE-----
```

Kořenové CA certifikáty:

```
-----BEGIN CERTIFICATE-----
MIIDxTCCAq2gAwIBAgIQAqxcJmoLQJuPC3nyrkYldzANBgkqhkiG9w0BAQUFADBs
MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3
d3cuZGlnaWNlcnQuY29tMSswKQYDVQQDEyJEaWdpQ2VydCBIaWdoIEFzc3VyYW5j
ZSBFViBSb290IENBMB4XDTA2MTExMDAwMDAwMFoXDTMxMTExMDAwMDAwMFowbDEL
MAkGA1UEBhMCVVMxFTATBgNVBAoTDERpZ2lDZXJ0IEluYzEZMBcGA1UECxMQd3d3
LmRpZ2ljZXJ0LmNvbTErMCkGA1UEAxMiRGlnaUNlcnQgSGlnaCBBc3N1cmFuY2Ug
RVYgUm9vdCBDQTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMbM5XPm
+9S75S0tMqbf5YE/yc0lSbZxKsPVlDRnogocsF9ppkCxxLeyj9CYpKlBWTrT3JTW
PNt0OKRKzE0lgvdKpVMSOO7zSW1xkX5jtqumX8OkhPhPYlG++MXs2ziS4wblCJEM
xChBVfvLWokVfnHoNb9Ncgk9vjo4UFt3MRuNs8ckRZqnrG0AFFoEt7oT61EKmEFB
Ik5lYYeBQVCmeVyJ3hlKV9Uu5l0cUyx+mM0aBhakaHPQNAQTXKFx01p8VdteZOE3
hzBWBOURtCmAEvF5OYiiAhF8J2a3iLd48soKqDirCmTCv2ZdlYTBoSUeh10aUAsg
EsxBu24LUTi4S8sCAwEAAaNjMGEwDgYDVR0PAQH/BAQDAgGGMA8GA1UdEwEB/wQF
MAMBAf8wHQYDVR0OBBYEFLE+w2kD+L9HAdSYJhoIAu9jZCvDMB8GA1UdIwQYMBaA
FLE+w2kD+L9HAdSYJhoIAu9jZCvDMA0GCSqGSIb3DQEBBQUAA4IBAQAcGgaX3Nec
nzyIZgYIVyHbIUf4KmeqvxgydkAQV8GK83rZEWWONfqe/EW1ntlMMUu4kehDLI6z
eM7b41N5cdblIZQB2lWHmiRk9opmzN6cN82oNLFpmyPInngiK3BD41VHMWEZ71jF
hS9OMPagMRYjyOfiZRYzy78aG6A9+MpeizGLYAiJLQwGXFK3xPkKmNEVX58Svnw2
Yzi9RKR/5CYrCsSXaQ3pjOLAEFe4yHYSkVXySGnYvCoCWw9E1CAx2/S6cCZdkGCe
vEsXCS+0yx5DaMkHJ8HSXPfqIbloEpw8nL+e/IBcm2PN7EeqJSdnoDfzAIJ9VNep
+OkuE6N36B9K
-----END CERTIFICATE-----
```

```
-----BEGIN CERTIFICATE-----
MIIEtjCCA56gAwIBAgIQDHmpRLCMEZUgkmFf4msdgzANBgkqhkiG9w0BAQsFADBs
MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3
d3cuZGlnaWNlcnQuY29tMSswKQYDVQQDEyJEaWdpQ2VydCBIaWdoIEFzc3VyYW5j
ZSBFViBSb290IENBMB4XDTEzMTAyMjEyMDAwMFoXDTI4MTAyMjEyMDAwMFowdTEL
MAkGA1UEBhMCVVMxFTATBgNVBAoTDERpZ2lDZXJ0IEluYzEZMBcGA1UECxMQd3d3
LmRpZ2ljZXJ0LmNvbTE0MDIGA1UEAxMrRGlnaUNlcnQgU0hBMiBFeHRlbmRlZCBW
YWxpZGF0aW9uIFNlcnZlciBDQTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoC
ggEBANdTpARR+JmmFkhLZyeqk0nQOe0MsLAAh/FnKIaFjI5j2ryxQDji0/XspQUY
uD0+xZkXMuwYjPrxDKZkIYXLBxA0sFKIKx9om9KxjxKws9LniB8f7zh3VFNfgHk/
LhqqqB5LKw2rt2O5Nbd9FLxZS99RStKh4gzikIKHaq7q12TWmFXo/a8aUGxUvBHy
/Urynbt/DvTVvo4WiRJV2MBxNO723C3sxIclho3YIeSwTQyJ3DkmF93215SF2AQh
cJ1vb/9cuhnhRctWVyh+HA1BV6q3uCe7seT6Ku8hI3UarS2bhjWMnHe1c63YlC3k
8wyd7sFOYn4XwHGeLN7x+RAoGTMCAwEAAaOCAUkwggFFMBIGA1UdEwEB/wQIMAYB
Af8CAQAwDgYDVR0PAQH/BAQDAgGGMB0GA1UdJQQWMBQGCCsGAQUFBwMBBggrBgEF
BQcDAjA0BggrBgEFBQcBAQQoMCYwJAYIKwYBBQUHMAGGGGh0dHA6Ly9vY3NwLmRp
Z2ljZXJ0LmNvbTBLBgNVHR8ERDBCMECgPqA8hjpodHRwOi8vY3JsNC5kaWdpY2Vy
dC5jb20vRGlnaUNlcnRIaWdoQXNzdXJhbmNlRVZSb290Q0EuY3JsMD0GA1UdIAQ2
MDQwMgYEVR0gADAqMCgGCCsGAQUFBwIBFhxodHRwczovL3d3dy5kaWdpY2VydC5j
b20vQ1BTMB0GA1UdDgQWBBQ901Cl1qCt7vNKYApl0yHU+PjWDzAfBgNVHSMEGDAW
gBSxPsNpA/i/RwHUmCYaCALvY2QrwzANBgkqhkiG9w0BAQsFAAOCAQEAnbbQkIbh
hgLtxaDwNBx0wY12zIYKqPBKikLWP8ipTa18CK3mtlC4ohpNiAexKSHc59rGPCHg
4xFJcKx6HQGkyhE6V6t9VypAdP3THYUYUN9XR3WhfVUgLkc3UHKMf4Ib0mKPLQNa
2sPIoc4sUqIAY+tzunHISScjl2SFnjgOrWNoPLpSgVh5oywM395t6zHyuqB8bPEs
1OG9d4Q3A84ytciagRpKkk47RpqF/oOi+Z6Mo8wNXrM9zwR4jxQUezKcxwCmXMS1
oVWNWlZopCJwqjyBcdmdqEU79OX2olHdx3ti6G8MdOu42vi/hw15UJGQmxg7kVkn
8TUoE6smftX3eg==
-----END CERTIFICATE-----
```

Více informací [v předchozí sekci](https://github.com/csob/paymentgateway/wiki/%C4%8Cast%C3%A9-technick%C3%A9-dotazy#zalo%C5%BEen%C3%AD-platby-prob%C4%9Bhne-ne%C3%BAsp%C4%9B%C5%A1n%C4%9B-z-d%C5%AFvodu-ned%C5%AFv%C4%9Bryhodn%C3%A9ho-certifik%C3%A1tu-p%C5%99i-komunikaci-s-eapi)


### Transakce platebním tlačítkem ČSOB / Poštovní spořitelny je klientem z účtu zaplacena, v POS Merchantu ji vidím jako autorizovanou, ale v mém e-shopu je transakce zamítnutá. 

Transakce platebním tlačítkem má jedno specifikum v životním cyklu - autorizovaná transakce se okamžitě dostane do stavu 8. Je možné, že váš e-shop vyhodnocuje jako "zaplaceno" pouze stavy 4 a 7. Je tedy nutné provést drobný zásah do integrace v e-shopu. Používáte-li náš WooCommerce plugin, aktualizujte na aktuální verzi a platby platebním tlačítkem budou plně funkční.

## Vygenerovaný klíč nelze automaticky stáhnout v Safari prohlížeči
Místo stažení se vygenerovaný klíč v [keygen aplikaci](https://platebnibrana.csob.cz/keygen/) v prolížeči Safari pouze zobrazí na stránce. Toto chování je dáno omezením v použité [js knihovně](https://github.com/eligrey/FileSaver.js). Než bude toto chování opraveno v novější verzi prohlížeče, doporučujeme manuálně uložit pomocí ⌘+S.