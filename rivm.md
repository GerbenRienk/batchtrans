## Inleiding en algemene beschrijving
De oplossing die we u willen aanbieden bestaat uit twee OpenSource pakketten: LibreClinica[^1] voor klinische data en LimeSurvey[^2] voor PatientReportedOutcomeMeasurements (PROM's).
Beide worden al decennia lang wereldwijd gebruikt en zijn uitstekend te combineren, omdat beide webservices ondersteunen. Samenwerking met TrialDataSolutions biedt het RIVM de mogelijkheid om deze techniek snel in te zetten, door training intern deskundigheid op te bouwen en bij tijdelijk capaciteits tekort een deel van de werkzaamheden uit te besteden.

Vanzelfsprekend zijn we niet tot in detail op de hoogte van de IT infrastruktuur van het RIVM, maar we zagen in een publikatie over de database voor COVID-19 epidemiologie [^3] een architectuur plaat met het RIVM als het middelpunt, met een breed palet aan software. Dit betekent dat er (waarschijnlijk meer dan voldoende) expertise is om een extra Ubuntu-server in te richten om deze twee applicaties en zowel hun onderlinge communicatie, als de communicatie met interne en eventueel externe systemen te laten draaien.

We zagen dat het RIVM in het recente verleden gebruik heeft gemaakt van onder andere GLEAN[^4] en Castor[^5] en dit zijn natuurlijk produkten die zich bewezen hebben. Echter, voor wat bijvoorbeeld meertalige vragenlijsten, layout die anders is dan alles-in-een-lange-rij, gebruik van klikbare afbeeldingen, etc. is er weinig flexibiliteit om maatwerk te leveren.

In Europa is de belangstellingen voor beide pakketten de laatste tijd erg gegroeid, mede in verband met Digitale Autonomie. Hier wordt het gebruikt door diverse universiteiten, het Deutsche Krebsforschungszentrum (DKFZ)[^6] en de WHO[^7]. En bijvoorbeeld in Japan heeft het University hospital Medical Information Network (UMIN) Center[8^] de Japanse vertaling[9^] compleet gemaakt en zij gaan dit begin volgend jaar presenteren aan de academische ziekenhuizen

Hieronder vindt u onze reactie op de gedetailleerde vragen, zoals gesteld op de powerpoint 
## is dit voldoende aan bod gekomen?
• Kostenmodel van de applicatie.
• Balans tussen standaardoplossing en maatwerk.
• Voldoen aan wet- en regelgeving voor mensgebonden onderzoek.
• Beheer van de applicatie.
• Leveranciersprofiel en continuïteit.

Dia 2
Thema’s voor marktverkenning
A › De toekomstige digitale oplossing moet het proces “Klinisch, mensgebonden onderzoek” optimaal ondersteunen
B › De software moet passen in het digitale landschap van het RIVM
C › De leverancier van de software streeft een partnership met het RIVM na en geeft actief invulling aan een gezamenlijke (door)ontwikkeling
D › Er is een ontwikkelagenda van de software
E › Wat is het kostenmodel van de applicatie?
F › In welke mate is de digitale ondersteuning een standaard oplossing vs maatwerk?
G › De software voldoet aan alle eisen rondom wet- en regelgeving (specifiek voor mensgebonden onderzoek)
H › Inzicht in het beheer van de applicatie
I › Inzicht in het leveranciersprofiel

### De toekomstige digitale oplossing moet het proces “Klinisch, mensgebonden onderzoek” optimaal ondersteunen; geef inzicht in de belangrijkste functies van de applicatie
- *Hoe is het beheer van deelnemers ingevuld?* Het beheer voldoet volledig aan de GDPR regels.
- *Hoe is het beheer van vragenlijsten ingevuld (denk bijvoorbeeld aan complexe logica, routering etc.)?* Er zijn diverse mogelijkheden voor het tonen/verbergen van vragen afhankelijk van bijvoorbeeld eerder ingevulde antwoorden, het behoren tot een randomisatiearm etc.
- *Hoe gaat de software om met herhaalmetingen en longitudinaal onderzoek?* Wanneer de vragen per meting bepaald zijn, dan kunnen deze probleemloos geagendeerd worden volgens een vast patroon of door middel van ongeplande bezoeken.
- *Welke mogelijkheden biedt de applicatie om veelvoorkomende handelingen te automatiseren (bijvoorbeeld opvolging naar deelnemers)?* Standaard is hierin niet voorzien, maar in het verleden hebben we wel op basis van de webservices opvolgings-herinneringen gegenereerd in externe plannings systemen
- *Welke standaard rapportages zijn aanwezig en welke mogelijkheden zijn er om zelf rapportages aan te maken?* Er zijn geen standaard rapportages, wel de mogelijkheid data te exporteren naar R, SAS of SPSS.
- *In welke mate is een workflow in te stellen zodanig dat deze bij het werkproces van de afdeling past?* Natuurlijk hangt dit af van de processen van de afdeling, maar in de loop der jaren hebben we de software in instellingen van divers karakter efficient kunnen inzetten
- *Hoe is de software geschikt gemaakt voor alle doelgroepen, zowel gebruikers van het RIVM als deelnemers aan de studie (bijvoorbeeld gebruiksgemak en toegankelijkheid voor mensen met een andere taal of beperking)?*
	Voor LibreClinica, de klinische data, geldt dat de interface is diverse talen te gebruiken is, afhankelijk van de instelling van de browser. LimeSurvey, voor de deelnemer vragenlijsten, kan zoveel taal varianten aan als gewenst. De output komt allemaal in dezelfde tabel.

### De toekomstige digitale oplossing moet passen in het digitale landschap van het RIVM
- *Geef een toelichting op de opzet van de applicatie (in applicatieservices en functies)* Er kan voor twee varianten gekozen worden: on premise of externe hosting. Bij beide varianten kan een virtuele server ingericht worden met bijvoorbeeld 16G aan geheugen en 500Gb aan diskruimte.
- *Welke technologiestack wordt gebruikt (cloud, on premise, opslagtypen) en waar wordt data opgeslagen (EER of anders)*. We hebben goede ervaringen met linux/ubuntu met daarop Apache, Tomcat en PostgreSQL. Hierbij is Apache voor alle internet communicatie. LibreClinica is een java applikatie die draait op tomcat, waarbij de data worden opgeslagen in een (of meer) postgres databases. De communicatie tussen LibreClinica en Apache gebeurt via een AJP poort en die tussen LibreClinica en PostgreSQL via een unix socket. Wellicht een wat technisch verhaal, maar wel nodig om duidelijk te maken dat de communicatie met de buitenwereld allemaal plaats vindt op poort 443.
- *Licht toe hoe interoperabel de applicatie is (hoe ziet het koppelvlak eruit) en welke standaarden en protocollen worden gebruikt.* Beide applicaties hebben webservices: SOAP en REST. LibreClinica kan gebruik maken van LDAP, als dat aanwezig is. 2FA is mogelijk, in te stellen per gebruiker.
- *Hoe ziet een mogelijk migratietraject eruit?* We weten niet helemaal zeker over wat voor soort migratie de vraag gaat, maar bij migreren van de huidige versie naar een nieuwe zetten we een acceptatie instantie op waarop getest kan worden. Afhankelijk van de uitkomst wordt gekozen voor het migreren van een instantie of het inrichten van een nieuwe instantie.
- *Op welke manier wordt vendor lock-in voorkomen en is geborgd dat data eenvoudig kan worden geëxporteerd?* Alle code staat op github en eventuele python jobs voor het overzetten van data ook[10^]

### De leverancier van de digitale oplossing streeft een partnership met het RIVM na en geeft actief invulling aan een gezamenlijke (door)ontwikkeling
- *Hoe worden eindgebruikers betrokken bij de doorontwikkeling van de applicatie?* TrialDataSolutions denkt graag met het RIVM mee over hoe de applicatie zoals hij is aangepast en uitgebreid kan worden.
- *Beschrijf de aanpak van reguliere deployments van de software en hoe klanten in dit traject worden betrokken* Zie boven.
- *Licht toe of en hoe klanten gezamenlijk input leveren op een ontwikkelagenda* Op github kunnen issues gemeld worden (en ook PR's gecreëerd worden), maar ook enhancements.

### Er is een ontwikkelagenda van de software?
- *Hoe ziet de product- en dienstenroadmap eruit voor de komende 3–5 jaar, en welke ontwikkelingen zijn daarin het belangrijkst?* Zie volgende punt.
- *Wat is de visie op relevante technologische ontwikkelingen en hoe vertaalt zich dat naar de software?* Zoals bij alle software momenteel zien we dat ook hier AI gebruikt wordt om kwetsbaarheden te ontdekken. Het core ontwikkelteam heeft een aparte workflow ontwikkeld, zodat deze bevindingen en meldingen snel en vertrouwelijk afgehandeld kunnen worden.
- *Wat is de visie op de recente ontwikkelingen in het veld van zorg & ICT en hoe vertaalt zich dat naar de software?* Het zijn twee ongelijke grootheden, maar AI en EHDS. Voor zover mij bekend heeft niemand binnen het core-ontwikkelteam plannen om AI in te zetten binnen de applicatie, gezien de privacy overwegingen. De regels rond EHDS zullen zich natuurlijk allereerst concentreren rond EPD's, maar nu al wordt er gefilosofeerd over wat de consequenties zouden kunnen zijn voor klinisch onderzoek.

### Wat is het kostenmodel van de applicatie?
- *Geef een toelichting op het kostenmodel (prijs/licentiemodel, indexatie)* Omdat TrialDataSolutions met opensource werkt bestaan de kosten uit aanschaf/huur plus beheer van een (virtuele) server en het aantal door ons gewerkte uren. 
- *Welke variaties zijn daarin mogelijk (staffels, op- en afschaling)* Dit is wat ingewikkeld uit te leggen, maar op één server kunnen meerdere LibreClinica instanties bestaan. Per LibreClinica instantie kunnen meerdere studies opgezet worden. In het verleden hebben we verschillende variaties hierop geïmplementeerd: bijvoorbeeld 1 LibreClinica-instantie met 300 studies, maar ook 1 LibreClinica-instantie per studie, met dan wel de ontwikkel-omgeving en de produktieomgeving samen, etc.
- *Geef een indicatie van de kosten over de gehele te verwachten levensduur (TCO)* Dat is vrij moeilijk aan te geven, anders dan in voorbeelden. 

### In welke mate is de software een standaard oplossing vs maatwerk?
- *Licht toe in welke mate maatwerk mogelijk is en wat daarbij de kosten zijn (eenmalig en terugkerend)* Alleen gewerkte uren worden in rekening gebracht, zie ook onder.
- *Geef een toelichting op de werkwijze van het toegepaste maatwerk in deployments* De aard van de applicatie maakt het mogelijk maatwerk te gebruiken over opeenvolgende versies.

### De software voldoet aan alle eisen rondom wet- en regelgeving (specifiek voor mensgebonden onderzoek)
- *Alle maatregelen tbv de huidige wet- en regelgeving, specifiek gericht op medisch-wetenschappelijk onderzoek, is aanwezig in de software. Specifieke aandacht voor de mogelijkheden tot pseudonimiseren en anonimiseren van de data* Dit is geregeld.
- *Geef een toelichting hoe maatregelen tav toekomstige wet- en regelgeving wordt geïmplementeerd in de software* Zie boven.

### Inzicht in het beheer van de applicatie
- *Licht toe hoe het technisch beheer van de applicatie is ingeregeld* Zie boven.
- *Licht toe welke rol het RIVM in moet nemen ten aanzien van technisch beheer en functioneel beheer* Zoals eerder aangegeven is dit afhankelijk van welke server-setup gebruik wordt gemaakt. 
- *Beschrijf in grote lijnen het incidentmanagementproces (inclusief afspraken over repsonstijden, beschikbaarheid van de applicatie, communicatie leverancier naar klant)* In geval van interne hosting zal het eigen IT team de sporadische incidenten kunnen afhandelen. Voor alle andere gevallen zijn er afspraken te maken.

### Inzicht in het leveranciersprofiel
- *Korte schets van de organisatie (omvang, locatie, continuïteit)* TrialDataSolutions, gevestigd in Amsterdam, is ruim 15 jaar werkzaam op het gebied van EDC. 
- *Welke relevante klanten in de sector?* Onze klanten zijn bijna allemaal academisch of non-profit, in en buiten Europa.
- *Wat is het onderscheidend vermogen tov andere leveranciers?* 



[^1]: [LibreClinica](https://libreclinica.org) is de opvolger van [OpenClinica] opensource software voor Electronic Data Capture
[^2]: [LimeSurvey](https://github.com/LimeSurvey/LimeSurvey) 
[^3]: [The daily updated Dutch national database on COVID-19 epidemiology, vaccination and sewage surveillance](https://pmc.ncbi.nlm.nih.gov/articles/PMC10359398/)
[^4]: [GLEAN op de site van Sidekick IT](https://sidekickit.nl/optimalisatie-rivm-glean-study-manager/)
[^5]: [The RECLAIM adaptive platform trial](https://pmc.ncbi.nlm.nih.gov/articles/PMC13020272)
[^6]: [DKFZ](https://www.dkfz.de/en/)
[^7]: [WHO Childhood Obesity Surveillance Initiative](https://www.who.int/europe/initiatives/who-european-childhood-obesity-surveillance-initiative-(cosi))
[8^]: [UMIN](https://www.umin.ac.jp/ctr/index-j.htm)
[9^]: [i81n](http://trialdatasolutions.com/tds/howto/propertiesfiles.jsp)
[10^]: [Repo t.b.v. het importeren van LimeSurvey-data in LibreClinica](https://github.com/GerbenRienk/dc_oli_lva)
