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

Aktuální certifikát je možné nalézt na [https://api.platebnibrana.csob.cz](https://api.platebnibrana.csob.cz/api).

Konec platnosti serverového certifikátu je v pondělí 27. září ‎2021. Výměna bude provedena dne 23.září 2021 po 22 hodině. Pozor s novým certifikátem se mění i všechny nadřazené CA certifikáty.

Prosíme o stáhnutí certifikátu a uložení do svých aplikací, 
pokud podporujete validaci certifikátu ze strany serveru.
Nové certifikáty, které vejdou v platnost po 23.září 2021 ke stáhnutí zde:
```
-----BEGIN CERTIFICATE-----
MIIHuDCCBqCgAwIBAgIQBMX/r5fl/6FYRutoNKjpHDANBgkqhkiG9w0BAQsFADB1
MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3
d3cuZGlnaWNlcnQuY29tMTQwMgYDVQQDEytEaWdpQ2VydCBTSEEyIEV4dGVuZGVk
IFZhbGlkYXRpb24gU2VydmVyIENBMB4XDTIxMDkwMzAwMDAwMFoXDTIyMDkwMzIz
NTk1OVowgbYxHTAbBgNVBA8MFFByaXZhdGUgT3JnYW5pemF0aW9uMRMwEQYLKwYB
BAGCNzwCAQMTAkNaMRMwEQYDVQQFEwowMDAgMDEgMzUwMQswCQYDVQQGEwJDWjEP
MA0GA1UEBxMGUHJhZ3VlMS0wKwYDVQQKEyRDZXNrb3Nsb3ZlbnNrYSBvYmNob2Ru
aSBiYW5rYSwgYS4gcy4xHjAcBgNVBAMTFXBsYXRlYm5pYnJhbmEuY3NvYi5jejCC
ASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAKgEAyRZmWWGEAla4FLrplG1
f7oPiGGmr3qsE3CBMqx9Ft/giNh9Od6+++mxvX/tS2Sab+JUimR1aQU7N+oyJ0li
JvUbo4EOzfU6JXW3Uu1p9yaX+xszuUrGE1XaH7NKbB8etEyhAwHlGfYWKhQJyFCp
v2fCCsMAcZ/DXwWXDmjWylemBlKmLdzZxCtsDgfCmq+fi5dXFHSKEPRntYNO8E/y
7HrkhFhq/0kbZYlrMQbzekWK5Z7pCnZw8dMK+HzxX4LW2lgUVpg72dmA5H5igTqE
uK2+z/vrDf0XwlqMesiCP+KttRyWZDUWzIHHOrh7c/PnGni5m/2B5yml7ZoWFX0C
AwEAAaOCBAAwggP8MB8GA1UdIwQYMBaAFD3TUKXWoK3u80pgCmXTIdT4+NYPMB0G
A1UdDgQWBBSYBOJW45MKFaP2/DtpAc+zm5b5yzCBqQYDVR0RBIGhMIGeghlhcGku
cGxhdGVibmlicmFuYS5jc29iLmN6ghh3cy5wbGF0ZWJuaWJyYW5hLmNzb2IuY3qC
Gm9wZXIucGxhdGVibmlicmFuYS5jc29iLmN6ghl2YXMucGxhdGVibmlicmFuYS5j
c29iLmN6ghl3d3cucGxhdGVibmlicmFuYS5jc29iLmN6ghVwbGF0ZWJuaWJyYW5h
LmNzb2IuY3owDgYDVR0PAQH/BAQDAgWgMB0GA1UdJQQWMBQGCCsGAQUFBwMBBggr
BgEFBQcDAjB1BgNVHR8EbjBsMDSgMqAwhi5odHRwOi8vY3JsMy5kaWdpY2VydC5j
b20vc2hhMi1ldi1zZXJ2ZXItZzMuY3JsMDSgMqAwhi5odHRwOi8vY3JsNC5kaWdp
Y2VydC5jb20vc2hhMi1ldi1zZXJ2ZXItZzMuY3JsMEoGA1UdIARDMEEwCwYJYIZI
AYb9bAIBMDIGBWeBDAEBMCkwJwYIKwYBBQUHAgEWG2h0dHA6Ly93d3cuZGlnaWNl
cnQuY29tL0NQUzCBiAYIKwYBBQUHAQEEfDB6MCQGCCsGAQUFBzABhhhodHRwOi8v
b2NzcC5kaWdpY2VydC5jb20wUgYIKwYBBQUHMAKGRmh0dHA6Ly9jYWNlcnRzLmRp
Z2ljZXJ0LmNvbS9EaWdpQ2VydFNIQTJFeHRlbmRlZFZhbGlkYXRpb25TZXJ2ZXJD
QS5jcnQwDAYDVR0TAQH/BAIwADCCAYEGCisGAQQB1nkCBAIEggFxBIIBbQFrAHcA
KXm+8J45OSHwVnOfY6V35b5XfZxgCvj5TV0mXCVdx4QAAAF7rDA2HwAABAMASDBG
AiEAjcfzepUYARSXe1lKCYsi6EWPFrKafzElDXJ36WNTMbsCIQCm/YwiyjwUuVmk
DftlTTZlA+wVDjeO3cWIsmwh2S0y9QB3AFGjsPX9AXmcVm24N3iPDKR6zBsny/ee
iEKaDf7UiwXlAAABe6wwNnsAAAQDAEgwRgIhAMPACMFcWoVv+W+rfVSj5zXWvMBt
t4fdI+L97DgwKBiCAiEAhKAXIrT239FP82kmDUpDL3amwbedn4NLaskoLLTHU7cA
dwBByMqx3yJGShDGoToJQodeTjGLGwPr60vHaPCQYpYG9gAAAXusMDZSAAAEAwBI
MEYCIQCZWz06xWLPafnsVlX0BjRgIHcHbQw8tsjgQE7IBzsvfwIhAI0gTatzYXZu
eA1V07H+zEB3rp0iW/dxQehqDdaAEM2oMA0GCSqGSIb3DQEBCwUAA4IBAQAuyGri
IJkBdGlFgUKHNvgThg4jrG5nCl2StOzrhzODYGX+mErxlMCRctOsziG71W/v18E5
vQ1wPGYylnSg66cy3hSDB9pVIu2rr0pZm3UKUpu1btmkAMwPY9tILzNl2gPvZsdB
oI4kMz/4lc3PYAD2zfNVGceEu/5v6lGKsEcuqdLhBDBAi5OBKZzdgGlzC8RxYjXk
Y3LBdFVhfkrH9nZm2TNFAEUfVJrSvQxJ4RBaaI0Z4g36SwpzICMPmJB25xHMCTE7
Hnr1o7mfUxcBNA48rA045wIpQKxRyaiELyRlfiR2DeDJWk+bWQN9Dw6y07VFyWff
aAXGiWRkh20UhyyJ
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

### Transakce platebním tlačítkem ČSOB / Poštovní spořitelny je klientem z účtu zaplacena, v POS Merchantu ji vidím jako autorizovanou, ale v mém e-shopu je transakce zamítnuta

Transakce platebním tlačítkem má jedno specifikum v životním cyklu - autorizovaná transakce se okamžitě dostane do stavu 8. Je možné, že váš e-shop vyhodnocuje jako "zaplaceno" pouze stavy 4 a 7. Je tedy nutné provést drobný zásah do integrace v e-shopu.

## Vygenerovaný klíč nelze automaticky stáhnout v Safari prohlížeči
Místo stažení se vygenerovaný klíč v [keygen aplikaci](https://platebnibrana.csob.cz/keygen/) ve starších verzích prohlížeče Safari pouze zobrazí na stránce. Pokud nemůžete aktualizovat na novější verzi Safari, doporučujeme manuálně uložit pomocí ⌘+S.