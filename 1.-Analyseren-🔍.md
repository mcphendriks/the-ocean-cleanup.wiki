# Analysefase

📅 Looptijd van het project: 25-09-2023 tot en met 16-10-2023 (sprint 14)

## Doel Project

The Ocean Cleanup heeft als doel om al het plastic uit de oceaan te halen. Om te voorkomen dat er nog meer plastic in de oceaan belandt, proberen ze de toevoer van plastic te verminderen. 

Het doel van deze opdracht is het bestaande dashboard omzetten in Sveltekit, het dashboard weergeeft verschillende interceptors . Daarnaast moet het per interceptor mogelijk zijn om data uit het CMS en data uit de API gecombineerd te tonen. Bijvoorbeeld: De cijfers (data) komt uit de API, de titel, beschrijving en afbeeldingen komen uit het CMS. Aan jullie de vraag om te bedenken hoe de API nog waardevoller kan worden (welke data is nog meer relevant). Deze data wordt dan in de API beschikbaar gemaakt zodat jullie het kunnen toevoegen aan het dashboard.

* [De opdracht](https://github.com/fdnd-agency/ocean-cleanup#de-opdracht)


## Gesprekken met Opdrachtgever


| 📅  Datum  | Belangrijke punten  |
| ------------- | ------------- |
| 25-09-2023 | Uitleg gekregen over de opdracht, stand-ups meetings afgesproken voor elke woensdag 14:30. In de debriefing staat een samenvatting over wat we besproken hebben.  |
| 27-09-2023  |Martijn's stand-up om 14:30 uur: Vragen: Kunnen we een dummy API instellen voor een tweede systeem? Systeem 001/002 is met pensioen, en we hebben tijdens de vergadering besloten om dit als onze laagste prioriteit te zetten. Is het mogelijk om de gegevens voor de "system statuses"-sectie op te halen, of is er een alternatieve methode beschikbaar? Welke technologie gebruiken jullie voor de wereldkaart? We maken gebruik van Mapbox voor de wereldkaart. (Mapbox biedt tal van opties, Martijn stelt voor om deze via code in te stellen om de complexiteit te verminderen.)| | Content Cell  |
| 28-09-2023 | Stand-up, 9:30uur: Projectbord doorgenomen, voortgang bekeken, nieuwe taken toegevoegd. Cathelijne koppelt Hygraph aan GitHub en onderzoekt content-relatie (teamprobleem). Roeli optimaliseert Sanne's code. Michelle past design aan na woensdagbespreking en koppelen van Moscow-labels. |
|04-10-2023| stand-up om 16 uur: Tijdens de stand-up met Martijn hebben we de voortgang van taken besproken. Martijn heeft geadviseerd om opnieuw naar de planning te kijken en prioriteiten te stellen om ervoor te zorgen dat we in ieder geval een product kunnen opleveren. Martijn hebben gevraagd om de gegevens van de 'trash month'-component toe te voegen, en hij heeft ingestemd om dit te doen. Hij heeft wel aangegeven dat we moeten aangeven hoe we deze gegevens in de API willen vormgeven. Tijdens de teamvergadering hebben we de taken opnieuw doorgenomen en besloten om niet al te diep in te gaan op codeconventie-afspraken. Daarnaast hebben we besloten dat de sidebar geen prioriteit meer heeft, in overleg met Martijn. Dark mode heeft ook niet de hoogste prioriteit. Iedereen heeft afgesproken om individuele gesprekken te voeren met Cathelijn om te bespreken welke data uit Hygraph hij/zij nodig heeft voor componenten waar hen aan werken.  
| 06-10-2023 | Content Cell  |

## Briefing/Debriefing

📅 Datum: 25-09-2023

De volledige debriefing kun je [hier](https://github.com/mcphendriks/fdnd-the-ocean-cleanup/wiki/Debriefing-Ocean-Cleanup) terugvinden.

## Inventarisatie van Bestaande Informatie
📅 Datum: 25-09-2023

The Ocean Cleanup heeft als doel om al het plastic uit de oceaan te halen. Om te voorkomen dat er nog meer plastic in de oceaan belandt, proberen ze de toevoer van plastic te verminderen. Hier worden Interceptors voor gebruikt. Deze machines halen plastic uit de rivier voordat het de oceaan bereikt. Er staan er meerdere verspreid over de hele wereld.

## Team Afspraken 
📅 Datum: 25-09-2023

### Team-canvas:
<img width="974" alt="Screenshot 2023-09-26 at 18 50 06" src="https://github.com/mcphendriks/fdnd-the-ocean-cleanup/assets/106346778/1a788700-6ed3-4757-9f34-2ac2788dc29c">

* Maandag, woensdag en vrijdag stand-up meetings.
* Stand-up met opdrachtgever woensdag 14:30.
* Documentatie bijhouden in de Readme en Wiki.
* Voortdurende communicatie via Teams.
* Elk teamlid zorgt ervoor dat je de dagelijkse voortgang volgt, en indien nodig je planning bijwerkt in het projectboard.
* Branch-namingconventie: Gebruik de naam van het component, bijvoorbeeld: squadpage/login
* Codebeoordeling: Elke teamlid bekijkt je PR en keurt en goed voordat de code wordt samengevoegd.
* Issue-koppeling: Koppel PR's aan gerelateerde GitHub-issues om de traceerbaarheid en communicatie te verbeteren
* Merge-strategie: Merge pull request

### Code Conventies afspraken 
* Gebruikt kebab-case voor HTML & CSS, Gebruikt camelCase voor Javascript.
* Inspring en opmaak
* Gebruik betekenisvolle bestandsnamen die de inhoud van het bestand weerspiegelen.
* Gebruik Engelse namen
* Gebruik geen hoofdletters
* Javascript: Semicolons, empty lines, "" || '' ?
* For loop of ForEach??
* Sla elementen op als variabele, sla elementen op in variabele?

## Overzicht Creëren
📅 Datum: 27-09-2023

De pagina bestaat uit een dashboard-pagina, dashboard/oceaan, dashboard/rivers. 

### Data-model

<img width="900" alt="Screenshot 2023-09-27 at 17 30 13" src="https://github.com/mcphendriks/fdnd-the-ocean-cleanup/assets/106346778/f08b3504-fb1d-4938-8bc6-98ac255294de">

####  Feedback op het datamodel:
* - De kaart is visueel, maar eigenlijk is het een lijst met rivieren, dus er is een relatie met content relation.
* - De systeemstatussen: Van Rich-tekst naar content realation.
* - Rivieren en oceanen zijn geen pagina's, maar kunnen wel als custom types worden ingesteld.

## Projectboard 
📅 Datum: 25-09-2023

Onze planning en taken zetten we in een [Projectboard](https://github.com/users/mcphendriks/projects/13) Vanuit hier maken we issues aan.
Taken opgesteld door te kijken naar bestaande dashboard en naar Feathers. Daarna werden deze taken besproken en ingedeeld aan de hand van pokerpunten. De veranderingen worden genoteerd

## Definitions of Done
Deze zijn vastgesteld tijdens de briefing met de opdrachtgever. 

📅 Datum: 25-09-2023

- BONUS: Het dashboard mag meer "App like" aanvoelen door o.a. page-transitions.
- Het Dashboard maakt gebruik van SvelteKit en Hygraph ✅
- Er wordt content getoond vanuit de API en het CMS. Elke Interceptor heeft zowel data uit de API als content uit het CMS nodig.✅
- Alle data uit de API wordt gevisualiseerd in het Dashboard (er is meer data in de API dan nu in het Dashboard wordt weergegeven)
- Bedenk hoe de API nog waardevoller kan worden. Welke data is nog meer relevant? Dit voegen wij dat toe aan de API.
- Het dashboard voelt "smooth" en "App like"aan

## Brainstorming
📅 Datum: 27-09-2023

### Hoe kan de API nog waardevoller worden (welke data is nog meer relevant)? 

We hebben besloten om in Sanne's ontwerp de twee blokken met het percentage verwijderd afval te vervangen door twee cirkeldiagrammen. Eén cirkeldiagram toont de verdeling van opgehaald afval uit rivieren en oceanen, en het andere laat de verdeling van opgehaald afval uit verschillende continenten zien, omdat deze gegevens relevanter zijn. Het was moeilijk om het percentage van Sanne's cirkeldiagram vast te stellen, het was niet duidelijk was waar het precies procenten op gebaseerd zijn.

Het doel van de opdrachtgever was om zoveel mogelijk data op te halen uit de API. Dit hebben we dus gedaan door onderstaande extra diagrammen aan het dashboard toe te voegen. Daarnaast hebben we een grafriek bedacht, waarbij het data van de maandelijkse aan hoeveelheid afval wordt getoond. 

**Sanne's design**

<img width="300" alt="Screenshot 2023-09-28 at 11 45 18" src="https://github.com/mcphendriks/fdnd-the-ocean-cleanup/assets/106346778/8ca0b469-aaa3-4bb0-a121-a42d2d3c4e42">

**Ons design** 

<img width="300" alt="Screenshot 2023-09-28 at 10 17 28" src="https://github.com/mcphendriks/fdnd-the-ocean-cleanup/assets/106346778/e685bdbe-6c83-4252-8548-38edb11b35d1">

<img width="300" alt="Screenshot 2023-09-28 at 11 11 05" src="https://github.com/mcphendriks/fdnd-the-ocean-cleanup/assets/106346778/30673dfe-625b-4d43-aa55-00875acd4be7">

### Materiaal
* [Voorbeeld Sanne](https://github.com/sannevanseeventer/GRRR-The-Ocean-Cleanup)
* [Bonus](https://github.com/fdnd-agency/ocean-cleanup#bonus)
* [Doelen](https://github.com/fdnd-agency/ocean-cleanup#doelen)
* [Resources](https://github.com/fdnd-agency/ocean-cleanup#resources)
* [Backlog](https://github.com/orgs/fdnd-agency/projects/18/views/2)
* [Huisstijl (The-Ocean-Cleanup-Styleguide.pdf)](https://github.com/fdnd-agency/ocean-cleanup/files/12681927/The-Ocean-Cleanup-Styleguide.pdf)
* [API](https://fdnd-toc-api.netlify.app/)
* [Preferred tech stack](https://github.com/fdnd-agency/ocean-cleanup#preferred-tech-stack)
* Framework: [SvelteKit](https://kit.svelte.dev/)
* Headless CMS: [Hygraph](https://hygraph.com/)

<img width="" alt="" src="">
<img width="" alt="" src="">





