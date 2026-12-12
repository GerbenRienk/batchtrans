## Inleiding en algemene beschrijving
De oplossing die we u willen aanbieden bestaat uit twee OpenSource pakketten: LibreClinica[^1] voor klinische data en LimeSurvey[^2] voor PatientReportedOutcomeMeasurements (PROM's).
Beide worden al decennia lang wereldwijd gebruikt en zijn uitstekend te combineren, omdat beide webservices ondersteunen. Samenwerking met TrialDataSolutions biedt het RIVM de mogelijkheid om deze techniek snel in te zetten, door training intern deskundigheid op te bouwen en bij tijdelijk capaciteits tekort een deel van de werkzaamheden uit te besteden.

Vanzelfsprekend zijn we niet tot in detail op de hoogte van de IT infrastruktuur van het RIVM, maar we zagen in een publikatie over de database voor COVID-19 epidemiologie [^3] een architectuur plaat met het RIVM als het middelpunt, met een breed palet aan software. Dit betekent dat er (waarschijnlijk meer dan voldoende) expertise is om een extra Ubuntu-server in te richten om deze twee applicaties en zowel hun onderlinge communicatie, als de communicatie met interne en eventueel externe systemen te laten draaien.

We zagen dat in het recente verleden gebruik is gemaakt van onder andere GLEAN[^4] en Castor[^5] en dit zijn natuurlijk produkten die zich bewezen hebben. Echter, voor wat bijvoorbeeld meertalige vragenlijsten, layout die anders is dan alles-in-een-lange-rij, gebruik van klikbare afbeeldingen, etc. is er weinig flexibliiteit om maatwerk te leveren.


## Ook nog melden
University Hospital Medical Information Network (UMIN) Center 



## vraagstelling
Het RIVM wil inzicht krijgen in beschikbare oplossingen en benaderingen. Binnen deze verkenning
worden de volgende thema’s meegenomen:
• Ondersteuning van het proces klinisch, mensgebonden onderzoek.
• Passendheid binnen het digitale landschap van het RIVM.
• Partnership en gezamenlijke doorontwikkeling, inclusief een ontwikkelagenda.
• Kostenmodel van de applicatie.
• Balans tussen standaardoplossing en maatwerk.
• Voldoen aan wet- en regelgeving voor mensgebonden onderzoek.
• Beheer van de applicatie.
• Leveranciersprofiel en continuïteit.

3.3 Vragen
U wordt vriendelijk verzocht de vragen in de bijgevoegde PowerPoint (“Themas voor Inkoop
clinical research tooling RIVM”) schriftelijk te beantwoorden. Mochten de vragen in een
productbeschrijving reeds beantwoord worden, volstaat het ook om deze met ons te delen. In het
beantwoorden van de vragen kan dan verwezen worden naar specifieke informatie.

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



Dia 3
A De toekomstige digitale oplossing moet het proces “Klinisch, mensgebonden onderzoek” optimaal ondersteunen
› Geef inzicht in de belangrijkste functies van de applicatie
	– Hoe is het beheer van deelnemers ingevuld? Het beheer voldoet volledig aan de GDPR regels.
	– Hoe is het beheer van vragenlijsten ingevuld (denk bijvoorbeeld aan complexe logica, routering etc.)? Er zijn diverse mogelijkheden voor het tonen/verbergen van vragen afhankelijk van bijvoorbeeld eerder ingevulde antwoorden, het behoren tot een randomisatiearm etc.
	– Hoe gaat de software om met herhaalmetingen en longitudinaal onderzoek? Wanneer de vragen per meting bepaald kunnen deze probleemloos geagendeerd worden volgens een vast patroon of door middel van ongeplande bezoeken.
	– Welke mogelijkheden biedt de applicatie om veelvoorkomende handelingen te automatiseren (bijvoorbeeld opvolging naar deelnemers)? Standaard is hierin niet voorzien, maar in het verleden hebben we wel op basis van de webservices opvolgings-herinneringen gegenereerd in externe plannings systemen
	– Welke standaard rapportages zijn aanwezig en welke mogelijkheden zijn er om zelf rapportages aan te maken? Er zijn geen standaard rapportages, wel de mogelijkheid data te exporteren naar SPSS, R of SAS.
	– In welke mate is een workflow in te stellen zodanig dat deze bij het werkproces van de afdeling past? Natuurlijk hangt dit af van de processen van de afdeling, maar in de loop der jaren hebben we de software in instellingen van divers karakter efficient kunnen inzetten
	– Hoe is de software geschikt gemaakt voor alle doelgroepen, zowel gebruikers van het RIVM als deelnemers aan de studie (bijvoorbeeld gebruiksgemak en toegankelijkheid voor mensen met een andere taal of beperking)?
	Voor LibreClinica, de klinische data, geldt dat de interface is diverse talen te gebruiken is, afhankelijk van de instelling van de browser. LimeSurvey, voor de deelnemer vragenlijsten, kan zoveel taal varianten aan als gewenst. De output komt allemaal in dezelfde tabel.

Dia 4
B De toekomstige digitale oplossing moet passen in het digitale landschap van het RIVM
› Geef een toelichting op de opzet van de applicatie (in applicatieservices en functies) Er kan voor twee varianten gekozen worden: on premise of externe hosting. Bij beide varianten kan een virtuele server ingericht worden met bijvoorbeeld 16G aan geheugen en 500Gb aan diskruimte.
› Welke technologiestack wordt gebruikt (cloud, on premise, opslagtypen) en waar wordt data opgeslagen (EER of anders). We hebben goede ervaringen met linux/ubuntu met daarop Apache, Tomcat en PostgreSQL. Hierbij is Apache voor alle internet communicatie. LibreClinica is een java applikatie die draait op tomcat, waarbij de data worden opgeslagen in een (of meer) postgres databases. De communicatie tussen LibreClinica en Apache gebeurt via een AJP poort en die tussen LibreClinica en PostgreSQL via een unix socket. Wellicht een wat technisch verhaal, maar wel nodig om duidelijk te maken dat de communicatie met de buitenwereld allemaal plaats vindt op poort 443.
› Licht toe hoe interoperabel de applicatie is (hoe ziet het koppelvlak eruit) en welke standaarden en protocollen worden gebruikt.
› Hoe ziet een mogelijk migratietraject eruit?
	– Op welke manier wordt vendor lock-in voorkomen en is geborgd dat data eenvoudig kan worden geëxporteerd?

Dia 5
C De leverancier van de digitale oplossing streeft een partnership met het RIVM na en geeft actief invulling aan een gezamenlijke (door)ontwikkeling
› Hoe worden eindgebruikers betrokken bij de doorontwikkeling van de applicatie?
› Beschrijf de aanpak van reguliere deployments van de software en hoe klanten in dit traject worden betrokken
› Licht toe of en hoe klanten gezamenlijk input leveren op een ontwikkelagenda

Dia 6
D Er is een ontwikkelagenda van de software
› Hoe ziet de product- en dienstenroadmap eruit voor de komende 3–5 jaar, en welke ontwikkelingen zijn daarin het belangrijkst?
› Wat is de visie op relevante technologische ontwikkelingen en hoe vertaalt zich dat naar de software?
› Wat is de visie op de recente ontwikkelingen in het veld van zorg & ICT en hoe vertaalt zich dat naar de software?

Dia 7
E Wat is het kostenmodel van de applicatie?
› Geef een toelichting op het kostenmodel (prijs/licentiemodel, indexatie)
› Welke variaties zijn daarin mogelijk (staffels, op- en afschaling)
› Geef een indicatie van de kosten over de gehele te verwachten levensduur (TCO)

Dia 8
F In welke mate is de software een standaard oplossing vs maatwerk?
› Licht toe in welke mate maatwerk mogelijk is en wat daarbij de kosten zijn (eenmalig en terugkerend)
› Geef een toelichting op de werkwijze van het toegepaste maatwerk in deployments

Dia 9
G De software voldoet aan alle eisen rondom wet- en regelgeving (specifiek voor mensgebonden onderzoek)
› Alle maatregelen tbv de huidige wet- en regelgeving, specifiek gericht op medisch-wetenschappelijk onderzoek, is aanwezig in de software
	– Specifieke aandacht voor de mogelijkheden tot pseudonimiseren en anonimiseren van de data
› Geef een toelichting hoe maatregelen tav toekomstige wet- en regelgeving wordt geïmplementeerd in de software

Dia 10
H Inzicht in het beheer van de applicatie
› Licht toe hoe het technisch beheer van de applicatie is ingeregeld
› Licht toe welke rol het RIVM in moet nemen ten aanzien van technisch beheer en functioneel beheer
› Beschrijf in grote lijnen het incidentmanagementproces (inclusief afspraken over repsonstijden, beschikbaarheid van de applicatie, communicatie leverancier naar klant)

Dia 11
I Inzicht in het leveranciersprofiel
› Korte schets van de organisatie (omvang, locatie, continuïteit)
› Welke relevante klanten in de sector?
› Wat is het onderscheidend vermogen tov andere leveranciers?



[^1]: [LibreClinica](https://libreclinica.org) is de opvolger van [OpenClinica] opensource software voor Electronic Data Capture
[^2]: [LimeSurvey](https://github.com/LimeSurvey/LimeSurvey) 
[^3]: [The daily updated Dutch national database on COVID-19 epidemiology, vaccination and sewage surveillance](https://pmc.ncbi.nlm.nih.gov/articles/PMC10359398/)
[^4]: [GLEAN op de site van Sidekick IT](https://sidekickit.nl/optimalisatie-rivm-glean-study-manager/)
[^5]: [The RECLAIM adaptive platform trial](https://pmc.ncbi.nlm.nih.gov/articles/PMC13020272)
