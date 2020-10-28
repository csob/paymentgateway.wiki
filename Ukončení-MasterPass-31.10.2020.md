Společnost MasterCard se rozhodla globálně ukončit provoz služby MasterPass. To znamená i konec podpory této platební metody na platební bráně ČSOB.

MasterPass přestane být na platební bráně dostupný dne 31.10.2020 během dne. 

Nemáte-li MasterPass integrovaný přímo do e-shopu, nemusíte dělat nic. Zákazníkům se při platbě na bráně přestane zobrazovat tlačítko MasterPass. Běžná platba kartou je samozřejmě nadále dostupná a zákazník může použít kartu, kterou měl v peněžence MasterPass uloženou. 

Máte-li do e-shopu integrované platební tlačítko MasterPass, prosíme Vás o jeho odstranění. Následující API volání, sloužící k obsluze platební metody MasterPass, nebudou od 31.10.2020 funkční:

masterpass/basic/checkout
masterpass/basic/finish
masterpass/standard/checkout
masterpass/standard/extract
masterpass/standard/finish

Odpovědi na pokus o zavolání těchto metod budou vracet chybu:
eAPI1.7: RC 220 – mpass@shop disabled
eAPI1.8: RC 160 -  Payment method disabled

