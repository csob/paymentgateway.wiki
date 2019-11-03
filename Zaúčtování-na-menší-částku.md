Od eAPI v1.5 byla přidána možnost uzavřít transakci na menší částku, než na jakou byla původně autorizovaná.

Z pohledu business procesu nově tedy eAPI umožňuje autorizovat a následně uzavřít transakci na menší částku. Ať už z důvodu, že obchodník nemůže část zboží dodat, nebo že konečná cena nákupu vzniká až poté, co zákazník opustil e-shop. Obchodník nicméně tento okamžik umí předvídat - nezavře sice při inicializaci transakci automaticky pomocí `"closePayment": true`, je nicméně schopen uzavřít transakci později na jeden pokus.

Dostupné je pro platby kartou (včetně OneClick) a pro Apple Pay a MasterPass platby. 