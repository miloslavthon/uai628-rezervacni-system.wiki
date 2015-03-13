# Návrh rezervačního systému pro víceoborové použití
## Abstrakt
Cílem práce je navrhnout a implementovat rezervační systém využitelný v různých oborech, jako jsou např. rezervace ve fitness, rezervace u lékaře, rezervace výukových kurzů či rezervace návštěvy v poradenské kanceláři. Poskytovatelům služeb systém umožní zveřejňovat události či termíny, které si mohou jejich klienti rezervovat. Klientům systém umožní vyhledání volných termínů a provedení rezervace.

## Popis problému
Základním předpokladem pro návrh rezervačního systému je jeho dostatečná variabilita použití. Systém by tedy neměl být zaměřen na využití v nějaké konkrétní oblasti, ale měl by poskytnout spíše obecnou funkcionalitu pro různé typy rezervací.

**Typ rezervace** určuje charakter událostí zveřejňovaných jedním poskytovatelem služeb, tedy zda se jedná o události určené pro více osob, či pro jednotlivce, zda je možné zveřejnit opakující se termín, popř. specifikuje omezení rezervace.

Jednou skupinou uživatelů systému budou **poskytovatelé služeb** (zkráceně též poskytovatelé) z různých oborů. Poskytovatelé budou moci zveřejňovat události a příslušné termíny, které si mohou klienti rezervovat. Zároveň budou mít poskytovatelé přehled o zveřejněných termínech a o aktuálně provedených rezervacích s možností exportu seznamu osob, které mají vybraný termín rezervován.

Druhou skupinou uživatelů systému budou **klienti**, kteří mají možnost provádět rezervace zveřejněných termínů a získávat aktuální přehled o vlastních provedených rezervacích.

Poněkud odlišnou skupinou uživatelů systému jsou **administrátoři**, kteří provádí základní nastavení systému, spravují seznam poskytovatelů služeb a pro každého z nich nastavují typ rezervace.

## Požadavky
* Systém neomezuje počet spravovaných poskytovatelů služeb.
* Administrátor může omezit počet zveřejněných událostí pro určitého poskytovatele služeb.
* Administrátor může omezit počet platných rezervací provedených jedním klientem pro jednoho poskytovatele služeb.
* Poskytovatel služeb může klientovi zrušit již provedenou rezervaci, musí však uvést důvod zrušení, který klient uvidí ve svém přehledu provedených rezervací.
* Klient se do celého systému registruje pouze jednou, přístup k rezervacím jednotlivých poskytovatelů služeb může podléhat schválení příslušným poskytovatelem (např. z důvodu ověření totožnosti, apod.).

## Technické řešení
Systém bude řešen jako hostovaná webová aplikace v prostředí ASP.NET. V jedné instanci aplikace bude možné spravovat více zákazníků a každý registrovaný uživatel si bude moci rezervovat události od více zákazníků. Systém bude schopen ukládat data do různých typů databází (MS SQL, Oracle, MySQL, SQLite).