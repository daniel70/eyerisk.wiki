![Database Layout](https://raw.githubusercontent.com/daniel70/eyerisk/master/documentation/eyerisk%40localhost.png)

Alle tabellen beginnen met 'risk_' omdat dat de naam van de applicatie is in Django.

Standaarden worden vantevoren ingeladen en maken gebruik van de volgende 5 tabellen:
* standard (e.g. Cobit 5)
* control - domain (e.g. Evaluate, Direct and Monitor)
* control - process (e.g. APO01, Manage the IT Management Framework)
* control - practice (e.g. APO01.01, Define the organisational structure)
* control - activity (e.g. 2. Identify decisions required for the achievement of enterprise outcomes and the IT strategy, and for the management and execution of IT services)

Bedrijven kunnen zelf selecties maken. Deze komen in de tabel **selection**, bevat een naam (Intergamma - ITCF) en een verwijzing naar Company.