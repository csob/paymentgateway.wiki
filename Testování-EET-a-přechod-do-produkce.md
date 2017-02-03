# Testování implementace EET rozšíření eAPI do e-shopu

[Rozšíření pro EET](Specifikace-API-rozš%C3%ADřen%C3%AD-pro-EET) je od 3.2.2017 dostupné v testovacím prostředí platební brány ("iBrána"). Podobně jako u základní integrace eAPI si můžete vyzkoušet volání brány a zpracování návratových informací do e-shopu.
iBrána vrací smyšlená EET data, formátově odpovídající skutečným datům, které se na produkčním prostředí vrací od Finanční správy.

## Testování životního cyklu tržby

Platební brána umožňuje *na integračním prostředí iBrána* otestovat jednotlivé stavy v [životním cyklu tržby](Životn%C3%AD-cyklus-tržby) pomocí vhodně nastaveného parametru `cashRegisterId`. Obchodník v EET rozšíření nastaví tento parametr v rámci volání operace `payment/init`, případně `payment/close`. Výsledek nahlášení nebo odhlášení tržby získá obchodník voláním operace `payment/status`.

| cashRegisterId | Simulovaný stav | Poznámka
|:-:|:-:|---
|**E4** | E4 - Tržba evidována offline |Simulace offline zpracování
|**E5** | E5 - Finanční správa odmítla hlášení tržby|Simulace stavu, kdy nahlášení neproběhlo, u autorizované transakce se provádí okamžitý reversal
|**E6** | E6 - Tržba evidována offline a odeslána online během 48 hodin|Simulace dodatečného odeslání hlášení a přijetí serverem FS
|**E7** | E7 - Tržba evidována offline a NEodeslána online během 48 hodin|Simulace dodatečného odeslání hlášení a NEpřijetí serverem FS
|**xxx**| E3 - Tržba nahlášena online | Jakákoli hodnota mimo výše uvedené simuluje úspěšné online nahlášení

Simulace odhlášení je na platební bráně na integračním prostředí zjednodušena na stav *E9 - Tržba odhlášena online*.

# Přechod do produkčního prostředí po otestování na iBráně 

Informace doplníme nejpozději v momentě spuštění produkčního prostředí.