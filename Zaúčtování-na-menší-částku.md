Od eAPI v1.5 byla přidána možnost uzavřít transakci na menší částku, než na jakou byla původně autorizovaná.

Z pohledu business procesu nově tedy eAPI umožňuje autorizovat a následně uzavřít transakci na menší částku. Ať už z důvodu neschopnosti (nemožnosti na straně) obchodníka dodat část zboží, nebo proto, že konečná cena nákupu vzniká až poté, co zákazník opustil e-shop. Obchodník ale tento okamžik umí předvídat - nezavře sice při inicializaci transakci automaticky pomocí `"closePayment": true`, je však schopen uzavřít transakci později na jeden pokus.

Dostupné je pro platby kartou (včetně OneClick) a pro Apple Pay a MasterPass platby. 