Below is specification of the task this project implements. For now it is in czech language only, might create english version in future.

### Specification / Zadání

Uživatel bude mít možnost zadat jako parametry simulace dvě skupiny parametrů:
- seznam Routerů, přičemž ke každému routeru bude příslušet seznam routerů / počítačů, ke kterým je připojen a "pomalost" těchto linek; dále bude u každého routeru jeho "pomalost", ale také možnost vybrat, zda-li používá firewall a jeho příslušná "pomalost" (jako pomalost můžeme rozumět dobu, jakou trvá ověřit packet)
- parametry generování packetů (jak často,...)

Procesy by byly tři:
- počítač - zajišťuje odeslání packetu ve vhodný čas, spravuje přistup k médiu (to jest posílá jeden packet za druhým, vždy čeká podle toho, jak pomalá je linka), zajišťuje opětovné poslání packetu pokud nedorazil
- router - packet, který přišel po lince zpracuje (doba odpovídá pomalosti), pokud je na routeru firewall, deleguje packet firewallu, jinak posílá (obdobně jako u počítače), zahazuje packety, kterým došel čas
- firewall - určí, zda-li je packet malicious, pokud ano, zahodí, pokud ne, deleguje zpět routeru (ten už nezpracovává, ale rovnou posílá)

Na konci simulace by potom byly dostupné statistiky (případně možno zanést i do .csv file pro případné pozdější grafické zobrazení) - hlavními takovými výsledky by mohli být délka simulace, počet nedoručených / doručených packetů, počet doručených / nedoručených malicious packetů. Dále by pak bylo možné počítat například i průměrnou dobu doručení packetu apod.

Statické směrovací tabulky budou generovány pomocí algoritmu Floyd-Warshall.