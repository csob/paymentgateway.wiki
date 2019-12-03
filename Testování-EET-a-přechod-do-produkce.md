# Testování implementace EET rozšíření eAPI do e-shopu

### Změny

* [24.2.2017] upřesněno nastavení EET v POSMerchant aplikaci
* [7.3.2017] upřesněn popis simulace stavů E4-E7

[Rozšíření pro EET](Specifikace-API-rozš%C3%ADřen%C3%AD-pro-EET) je od 3.2.2017 dostupné v testovacím prostředí platební brány ("iBrána"). Podobně jako u základní integrace eAPI si můžete vyzkoušet volání brány a zpracování návratových informací do e-shopu.
iBrána vrací smyšlená EET data, formátově odpovídající skutečným datům, která se na produkčním prostředí vrací od Finanční správy (dále FS).

## Testování životního cyklu tržby

Platební brána umožňuje *na integračním prostředí iBrána* otestovat jednotlivé stavy v [životním cyklu tržby](Životn%C3%AD-cyklus-tržby) pomocí vhodně nastaveného parametru `cashRegisterId`. Obchodník v EET rozšíření nastaví tento parametr v rámci volání operace `payment/init`, případně `payment/close`. Výsledek nahlášení nebo odhlášení tržby získá obchodník voláním operace `payment/status`.

| cashRegisterId | Simulovaný stav | Poznámka
|:-:|:-:|---
|**E4** | E4 - Tržba evidována offline |Simulace offline zpracování. Platební brána se pokouší o EET nahlášení v hodinových intervalech následujících 48 hodin. V případě simulátoru druhý pokus projde a EET stav se změní na E6.
|**E5** | E5 - FS odmítla hlášení tržby|Simulace stavu, kdy nahlášení neproběhlo. U autorizované transakce se provádí okamžitý reversal.
|**E6** | E6 - Tržba evidována offline a odeslána online během 48 hodin|Simulace dodatečného odeslání hlášení a přijetí serverem FS, viz popis u stavu E4. (Pro simulaci tohoto stavu je potřeba nastavit cashRegisterId na hodnotu E4 a vyčkat na provedení opakovaného nahlášení, pak se stav změní na E6.)
|**E7** | E7 - Tržba evidována offline a NEodeslána online během 48 hodin|Simulace dodatečného odeslání hlášení a NEpřijetí serverem FS (podobné chování jako u E5, transakce je zamítnuta).
|**xxx**| E3 - Tržba nahlášena online | Jakákoli hodnota mimo výše uvedené simuluje úspěšné online nahlášení.

Simulace odhlášení je na platební bráně na integračním prostředí zjednodušena na stav *E9 - Tržba odhlášena online*.

## Potřebné kroky pro zprovoznění EET na iBráně

1. požádat ČSOB o povolení EET rozšíření pro daného obchodníka
1. v aplikaci POSMerchant na [integračním prostředí](https://iposman.iplatebnibrana.csob.cz/) provést v části "Nastavení obchodníka" nahrání EET certifikátu, dále v části "Platební brány" aktivaci certifikátu pro zadané provozovny a nakonec v "Nastavení platební brány" provést konfiguraci povolených platebních metod
1. pomocí eAPI 1.6 nebo vyšší provést operaci `payment/init` s vyplněným EET rozšířením, provést autorizaci transakce a případné zařazení do zúčtování (pokud není nastaveno automatické zařazení do zúčtování)
1. ověřit pomocí operace `payment/status` výsledek EET nahlášení 
1. provést reversal transakce pomocí operace `payment/reverse` (EET odhlášení se v tomto případě provede automaticky)
1. ověřit pomocí operace `payment/status` výsledek EET odhlášení


Poznámka: EET rozšíření bude automaticky povolené na obou prostředích - integračním i produkčním.

## Přechod do produkčního prostředí po otestování na iBráně 

1. v aplikaci POSMerchant na [produkčním prostředí](https://posman.csob.cz/) provést v části "Nastavení obchodníka" nahrání EET certifikátu, dále v části "Platební brány" aktivaci certifikátu pro zadané provozovny a nakonec v "Nastavení platební brány" provést konfiguraci povolených platebních metod
1. pomocí eAPI 1.6 nebo vyšší provést operaci `payment/init` s vyplněným EET rozšířením s parametrem `verificationMode` nastaveným na hodnotu `true`, provést autorizaci transakce a případné zařazení do zučtování  (pokud není nastaveno automatické zařazení do zúčtování)
1. ověřit pomocí operace `payment/status` výsledek EET nahlášení 
1. provést reversal transakce pomocí operace `payment/reverse` (EET odhlášení se v tomto případě provede automaticky)
1. ověřit pomocí operace `payment/status` výsledek EET odhlášení

Poznámka: po ověření funkčnosti je potřeba v ostrém provozu nastavit parametr `verificationMode` na hodnotu `false`.
