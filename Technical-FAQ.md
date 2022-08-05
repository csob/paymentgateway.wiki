## I am getting http status 400 (Bad request) or 401 (Unauthorized) when calling the eAPI

In most of the cases, the reason is a wrong signature. The most common mistakes are:

- the string for calculation of the signature is incorrect or the signature calculation algorithm is wrong. For more detailes please visit the section describing [Integration and API security](Integration-and-API-security)
- an incorrect private key is used for the request signature (i.e. integration and production environment key mismatch)
- In case of the operation ‘payment/init’ specifically the parameter ‘closePayment’ the normally allowed values ‘true’ or ‘false’ are not used but instead (for php) value ‘1’ or ‘0’ is applied

Note. In case of the  API 1.0 - 1.8 when invalid signature is used the response code ‘400 Bad request’ is returned. However, from the version eAPI 1.9 in case of an invalid signature the http response code ‘401 Unauthorized’ is returned, including also a detailed description of the error. Further detail can be found on page [API Integration](API-Integration).


## What algorithm do I need to create and verify the signature?

To create and verify signature it is required to use an algorithm based on SHA-1 (for eAPI v1.7 or older) or SHA-256 (for eAPI v1.8 or higher). For example, in Java for initiation of class `java.security.Signature` apply the algorithm "SHA256withRSA", in PHP apply "OPENSSL_ALGO_SHA256" algorithm for `openssl_sign()` and `openssl_verify()` functions.

[Example of crypto operations in Java](https://github.com/csob/paymentgateway/blob/master/examples/eAPI%20v1.8/java/eAPI-v18-connector/src/main/java/cz/monetplus/mips/eapi/v18/service/CryptoServiceImpl.java)

[Example of crypto operations in .NET](https://github.com/csob/paymentgateway/blob/master/examples/eAPI%20v1.8/dotNET/CsobGatewayExampleSnippet.cs)

## How many items can be included in the cart?

The eAPI v1, v1.5, v1.6, v1.7, v1.8 and v1.9 requires at least one (e.g.”credit top-up) and maximum two cart (e.g. “mobile phone” and “shipping costs”) items. Future versions will introduce a new cart with broader options. 

## I am receiving response code 900 when calling payment/init operation

Please pay attention to using the correct format of the cart items. The payment gateway expects a list of items for the parameter `cart`, i.e. the items must be enclosed in `[` and `]`, even if the cart contains only a single item.

correct format: 
```
"cart":[ { "name":"Reservation", "quantity":1, "amount":10000 } ]
```

Incorrect format: 
```
"cart": { "name":"Reservation", "quantity":1, "amount":10000 }
```

Please also pay attention to the formatting of the parameter "extensions" used for the ECR. It is required to format this parameter also as a  field and not as an object. This is illustrated below.
```
"extensions":[ { "extension": "eetV3", "dttm": "20170125131559", "data": { "premiseId": 181, "cashRegisterId": "00/2535/CN58", "totalPrice": 17896.00 }, "signature": "base64-encoded-extension-signature" } ]
```

## How to load the public key in PEM format?

The public key of the payment gateway is distributed in the text PEM format. Please use the following examples for initiation:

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

Example of sign() and verify() operations [in this snippet](https://github.com/csob/paymentgateway/blob/master/examples/eAPI%20v1.8/dotNET/CsobGatewayExampleSnippet.cs).

## The payment/process call returns http status 404, not found

Operation [`payment/process`](Basic-Methods#payment-process-operation) is called using the `GET` method. Please make sure that the last portion of the URL - `signature` parameter - is "URL encoded". The signature is transmitted to the gateway as Base64 encoded, therefore it can contain the `/` character. The payment gateway will not accept an incorrectly formatted request (as it can not load the `signature`).

## What time zone should be used for dttm parameter?
Please use [`CET/CEST` timezone](API-Integration#dttm-validation). The same settings are used in responses sent from the payment gateway. The main benefit for the merchant is easier tracking of sent requests. This parameter is primarily used for signature computing.

## What encoding should be used in JSON requests?
Please use UTF-8 encoding in JSON requests in eAPI calls.

## The payment configuration is not successful due to a SSL error?
It is possible, that you are using unsupported/old version of openssl or possibly cryptographic protocols SSL v2/v3, TLS v1.0  or TLS v1.1. If you encounter the SSL error then it is recommended that you update the OpenSSL version with support of TLS v1.2.
```
reason: error:14077410:SSL routines:SSL23 _GET_SERVER_HELLO:sslv3 alert handshake failure
```
Integration - TLS v1.2 required from 12/2017

Production - TLS v1.2 required from 07/2018

## The payment configuration is not successful due to an untrusted certificate used in communication with API.

The merchant server, where the merchant shop runs, communicates with eAPI via URL address `https://api.platebnibrana.csob.cz`. This site is secured via the https protocol. For the integration the merchant on the e-shop side only needs to specify the payment gateway address, however, dependent on the technology used (for example Java), an additional configuration has to be applied by adding certificates, which are provided for `https://api.platebnibrana.csob.cz` into so called *truststore* file. This ensures that on the e-shop side, during the establishment of the secure connection with `https://api.platebnibrana.csob.cz` the e-shop should be trusting this server. The implementation of the trusted certificates is decided by the programmer of the third party application. Our recommendation is to use this integration for security reasons.
Certificate for `https://api.platebnibrana.csob.cz` is generated for a limited time period. The certificate validity and exchange process is described in the next section _Certificate exchange_.

In case of any problems with connectivity with `https://api.platebnibrana.csob.cz` is is required to download a new certificate from [https://api.platebnibrana.csob.cz](https://api.platebnibrana.csob.cz/api) including all CA certificates, which are used for signing of the new certificate. This new certificate including the CA certificates then has to be added to the truststore file (for example, Java).
 
The requirement for adding one or more certificates into the truststore is determined by the specific configuration of each system, on which the merchant’s e-shop runs. It is possible that the system that operates the merchant’s e-shop uses, in case of Java technology, default *cacerts* file, where the root certificates are stored during the installation of the Java package. In this case there might not be any modifications required (the new certificate for `https://api.platebnibrana.csob.cz` is already signed using the certificate of the certification authority, which is signed by the root certificate already saved in the *cacerts* file. The root certificate for both the original and also the new certificate for `https://api.platebnibrana.csob.cz` is the same). It is required though to have the updated JAVA package, which contains the current CA certificates.

### Certificate exchange [https://api.platebnibrana.csob.cz](https://api.platebnibrana.csob.cz/api)

This is relevant for customers who have implemented verification of the trusted certificates on [https://api.platebnibrana.csob.cz](https://api.platebnibrana.csob.cz/api).

The validity date of the server certificate expires on Monday 04. September 2022. A month ahead of this date the deadline for the server certificate exchange will be published. Please note that with the new certificates all superior CA certificates are also changed.

The current certificate can be found on [https://api.platebnibrana.csob.cz](https://api.platebnibrana.csob.cz/api).

The new certificates will be applied on the 1st of September at 10 p.m.. You can find the new certificates below. Both must be imported(RSA + ECDSA)

RSA:
```
-----BEGIN CERTIFICATE-----
MIIHeTCCBmGgAwIBAgIQDZkyDf52G4Yb3YGs+V2lQzANBgkqhkiG9w0BAQsFADB1
MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3
d3cuZGlnaWNlcnQuY29tMTQwMgYDVQQDEytEaWdpQ2VydCBTSEEyIEV4dGVuZGVk
IFZhbGlkYXRpb24gU2VydmVyIENBMB4XDTIyMDcyNjAwMDAwMFoXDTIzMDcyNjIz
NTk1OVowgbYxEzARBgsrBgEEAYI3PAIBAxMCQ1oxHTAbBgNVBA8MFFByaXZhdGUg
T3JnYW5pemF0aW9uMRMwEQYDVQQFEwowMDAgMDEgMzUwMQswCQYDVQQGEwJDWjEP
MA0GA1UEBxMGUHJhZ3VlMS0wKwYDVQQKEyRDZXNrb3Nsb3ZlbnNrYSBvYmNob2Ru
aSBiYW5rYSwgYS4gcy4xHjAcBgNVBAMTFXBsYXRlYm5pYnJhbmEuY3NvYi5jejCC
ASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAN5Tia1g84RLQDhQa/hzexlD
E+BjUBNHwghw11o8Gf5NfSymJAhMTCCNgI37aA2A9oupEnFse0pyYjUfNBp7SVWn
LRSkycpwlWpzQWncZA72Of4zr1nLqu5sQgWhzWQ9pNbbZj+ojK4MSDCA3DOi2CTU
OdduW+5LK1go7Vht+e95bFciglc4D2ZMsRTB0+edlGH5JHljHwNNPul3jwbuGqH1
GwDKQmrFZsIaKZ6nId/aG+EOVssDja7UHd5xf6SZl4GwhahRTsg340I3jT69eou0
LF4UVBOyv6lT+921fHmdfmr4QJn8IF+MVjBrhcN0peKm9lCypq1FQVOU1e0y+wkC
AwEAAaOCA8EwggO9MB8GA1UdIwQYMBaAFD3TUKXWoK3u80pgCmXTIdT4+NYPMB0G
A1UdDgQWBBTtky9CCbKnMo0OWW3FD7NUKBCGdTByBgNVHREEazBpghVwbGF0ZWJu
aWJyYW5hLmNzb2IuY3qCGWFwaS5wbGF0ZWJuaWJyYW5hLmNzb2IuY3qCGm9wZXIu
cGxhdGVibmlicmFuYS5jc29iLmN6ghl3d3cucGxhdGVibmlicmFuYS5jc29iLmN6
MA4GA1UdDwEB/wQEAwIFoDAdBgNVHSUEFjAUBggrBgEFBQcDAQYIKwYBBQUHAwIw
dQYDVR0fBG4wbDA0oDKgMIYuaHR0cDovL2NybDMuZGlnaWNlcnQuY29tL3NoYTIt
ZXYtc2VydmVyLWczLmNybDA0oDKgMIYuaHR0cDovL2NybDQuZGlnaWNlcnQuY29t
L3NoYTItZXYtc2VydmVyLWczLmNybDBKBgNVHSAEQzBBMAsGCWCGSAGG/WwCATAy
BgVngQwBATApMCcGCCsGAQUFBwIBFhtodHRwOi8vd3d3LmRpZ2ljZXJ0LmNvbS9D
UFMwgYgGCCsGAQUFBwEBBHwwejAkBggrBgEFBQcwAYYYaHR0cDovL29jc3AuZGln
aWNlcnQuY29tMFIGCCsGAQUFBzAChkZodHRwOi8vY2FjZXJ0cy5kaWdpY2VydC5j
b20vRGlnaUNlcnRTSEEyRXh0ZW5kZWRWYWxpZGF0aW9uU2VydmVyQ0EuY3J0MAkG
A1UdEwQCMAAwggF9BgorBgEEAdZ5AgQCBIIBbQSCAWkBZwB2AK33vvp8/xDIi509
nB4+GGq0Zyldz7EMJMqFhjTr3IKKAAABgjpvYnMAAAQDAEcwRQIgRm5MDgNuucpW
49kB0owv9/Q6CicsUp3mqm9zJgD9DawCIQC8TeVxeQr+7xk866mRgwkh+hCzfim4
G7hm80R5xZCgawB1ADXPGRu/sWxXvw+tTG1Cy7u2JyAmUeo/4SrvqAPDO9ZMAAAB
gjpvYmcAAAQDAEYwRAIgPYBcH8LhCX7LW6RoPX+4QMYkBMoqUg1V4u0KI/BT3TgC
IFUVj7PDjHc1gi8qtZcKj5XJMWG60NmuVwk6PyjnXl1rAHYAs3N3B+GEUPhjhtYF
qdwRCUp5LbFnDAuH3PADDnk2pZoAAAGCOm9ipAAABAMARzBFAiANtWYeMVS3/OiV
k4ltlF07c67WfdOBwIkYeh2Jp8ePQgIhAPrPL0cXtqGn9RU90jUmwJeBL0jkR3rX
IA6cwGB+PSnbMA0GCSqGSIb3DQEBCwUAA4IBAQC6O0fYNJHJ3FW2KFxeqsFunf1V
MDf0R7rJDpSonoOeUwkJa84Qfzv8cHzJV149uRztq+GOSswbFoBC1doLgh4V57YL
RgC6yHa1lrSB4X9qHHZ8ubUe3bt5DyH9X0o45w1cp1YS+gLqX09cUZiJBvY59/wo
9Mc+rqR5W+WHR778Rp7KwEkaKb67yTG7EFshAk2Dh8mM9TCvWyHoRUa4MZOKdVMO
1gOJqVV20/ayQVIMa14cAhXMKT6SnvQbZdss/JdAepVMrU1nNO8TdG6u/8V/ATI/
2vin8LDJfl4G/A9e4XLkXVKXUbRm4z8IjmbVGiPW1lFBSjCjXgm+osIOI3vN
-----END CERTIFICATE-----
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
ECDSA:
```
-----BEGIN CERTIFICATE-----
MIIGrzCCBZegAwIBAgIQB/RtFy38JEzyz6Ps5OTPqDANBgkqhkiG9w0BAQsFADB1
MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3
d3cuZGlnaWNlcnQuY29tMTQwMgYDVQQDEytEaWdpQ2VydCBTSEEyIEV4dGVuZGVk
IFZhbGlkYXRpb24gU2VydmVyIENBMB4XDTIyMDcyNjAwMDAwMFoXDTIzMDcyNjIz
NTk1OVowgbYxEzARBgsrBgEEAYI3PAIBAxMCQ1oxHTAbBgNVBA8MFFByaXZhdGUg
T3JnYW5pemF0aW9uMRMwEQYDVQQFEwowMDAgMDEgMzUwMQswCQYDVQQGEwJDWjEP
MA0GA1UEBxMGUHJhZ3VlMS0wKwYDVQQKEyRDZXNrb3Nsb3ZlbnNrYSBvYmNob2Ru
aSBiYW5rYSwgYS4gcy4xHjAcBgNVBAMTFXBsYXRlYm5pYnJhbmEuY3NvYi5jejBZ
MBMGByqGSM49AgEGCCqGSM49AwEHA0IABBHaRsEw3/7Ft9NJcGzbZGH9otIbNmy1
AZoZ5QoFlqwiLKI1fCqZN4Q+pV9u/g44stJhqwQeFUAG/eKODTNrqd6jggPCMIID
vjAfBgNVHSMEGDAWgBQ901Cl1qCt7vNKYApl0yHU+PjWDzAdBgNVHQ4EFgQUZGQI
HZg6EZGvoCXNRoluE5TrXcgwcgYDVR0RBGswaYIVcGxhdGVibmlicmFuYS5jc29i
LmN6ghlhcGkucGxhdGVibmlicmFuYS5jc29iLmN6ghpvcGVyLnBsYXRlYm5pYnJh
bmEuY3NvYi5jeoIZd3d3LnBsYXRlYm5pYnJhbmEuY3NvYi5jejAOBgNVHQ8BAf8E
BAMCB4AwHQYDVR0lBBYwFAYIKwYBBQUHAwEGCCsGAQUFBwMCMHUGA1UdHwRuMGww
NKAyoDCGLmh0dHA6Ly9jcmwzLmRpZ2ljZXJ0LmNvbS9zaGEyLWV2LXNlcnZlci1n
My5jcmwwNKAyoDCGLmh0dHA6Ly9jcmw0LmRpZ2ljZXJ0LmNvbS9zaGEyLWV2LXNl
cnZlci1nMy5jcmwwSgYDVR0gBEMwQTALBglghkgBhv1sAgEwMgYFZ4EMAQEwKTAn
BggrBgEFBQcCARYbaHR0cDovL3d3dy5kaWdpY2VydC5jb20vQ1BTMIGIBggrBgEF
BQcBAQR8MHowJAYIKwYBBQUHMAGGGGh0dHA6Ly9vY3NwLmRpZ2ljZXJ0LmNvbTBS
BggrBgEFBQcwAoZGaHR0cDovL2NhY2VydHMuZGlnaWNlcnQuY29tL0RpZ2lDZXJ0
U0hBMkV4dGVuZGVkVmFsaWRhdGlvblNlcnZlckNBLmNydDAJBgNVHRMEAjAAMIIB
fgYKKwYBBAHWeQIEAgSCAW4EggFqAWgAdQDoPtDaPvUGNTLnVyi8iWvJA9PL0RFr
7Otp4Xd9bQa9bgAAAYI6bSH2AAAEAwBGMEQCIGh6XawFQY9wVH7ZAai3ct+RKOYR
w/fSTCDj+JWQwflrAiASKrjatxP3T+sx6vAsTvoua6KnPhMqWHaXrI67R1OnXAB3
ADXPGRu/sWxXvw+tTG1Cy7u2JyAmUeo/4SrvqAPDO9ZMAAABgjptIV4AAAQDAEgw
RgIhAN9azKP++3bQipMpasXb9t1brPqOIGNmr1d8CDV6PKmWAiEAqTcp7mdEOlRo
dbslTsR/VY6D2Wibhrm/y4+tskz+UxcAdgCzc3cH4YRQ+GOG1gWp3BEJSnktsWcM
C4fc8AMOeTalmgAAAYI6bSGjAAAEAwBHMEUCIQCjtz43f4plQ5cbPjX9pYQiw9zC
5Fh6M3fEQNCXYTkbCAIgcgQCMlkJHM90cpPmMOkzG6BdK3ULOfYK41xbINIGwzEw
DQYJKoZIhvcNAQELBQADggEBAFuIyc7IXEgWGYI/nCbcXNzQUJnKsPfqt5PTONwe
rqayE+FTKz22EyJ2+xn9ZA+xvEtvtFFFHWmyTN2MQ9y/Dj/hW0iM+dWDblw6PLee
sjE0gkm078ixt4FETz+fPBOj/OX3E6t7+/adhoKTbYjDkCJxp+GWPJQAGoCbr/nR
KaZbDG8zDc5PAxhEWKxwAX8opWLD5V9i8URAqzIm4iG5uckojdsjzkbG7naLpsIY
mpRLgThOAlRs8usWOnY4PBWEM/Lem3bvuVWCOdujjJNG7IOmF/1cEfpgP5SJ6A5X
nT5jjcfNKK4LExtOeZrZaS+9pyd7FYb3LP5C2ghWWnioMSg=
-----END CERTIFICATE-----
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

## Transaction made with ČSOB payment button is paid from the client’s account, in POS Merchant this is displayed as authorised, however, in the e-shop the transaction is declined

The transaction made by the payment button has one specific characteristic in its life cycle - authorised transaction is immediately moved into state 8. It is therefore possible that your e-shop validates the transaction as “paid” only states 4 and 7. In this case it is necessary to make a small modification to the e-shop integration.

## Generated key cannot be downloaded in Safari browser
Generated key from [keygen application](https://platebnibrana.csob.cz/keygen/) is not automatically downloaded in older versions of Safari browser. The key is only displayed in the browser. Should you be unable to update Safari, we recommend storing the key manually using ⌘+S.

