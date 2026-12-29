---
topic: FO
---

# Functioneel ontwerp

## Inleiding

### Algemeen
Dit ontwerp beschrijft een usecase voor de persoon in het kader van de [informatiestandaard Beeldbeschikbaarheid, versie 1.0.0-alpha.2](https://informatiestandaarden.nictiz.nl/wiki/Landingspagina_Beeldbeschikbaarheid). Deze informatiestandaard behandelt de uitwisseling van gegevens met de persoon nog niet expliciet. Dit ontwerp heeft als doel het scenario 'Beelden beschikbaar stellen aan een persoon in een PGO' op termijn op te nemen in de standaard Beeldbeschikbaarheid. Dit scenario wordt uitgewerkt in de vorm van de usecase 'Raadplegen beeld en verslag in persoonlijke gezondheidsomgeving'. In het vervolg wordt de term 'patiënt' gebruikt om de persoon aan te duiden.

### Doelgroep
De doelgroep voor deze pagina wijkt niet af van de [algemene doelgroep](https://informatiestandaarden.nictiz.nl/wiki/MedMij:FO:V1/FunctioneelOntwerp#Doelgroep) van de functionele ontwerpen binnen MedMij.

### Kaders en uitgangspunten

#### Richtlijn en proces
Dit ontwerp is conform specificaties genoemd in de [algemene inleiding](https://informatiestandaarden.nictiz.nl/wiki/MedMij:V2020.01/Ontwerpen#Richtlijn) van de functionele ontwerpen binnen MedMij.

#### Reikwijdte
De reikwijdte van dit ontwerp beslaat de functionele beschrijvingen en de dataset voor de gegevensuitwisselingen die voortvloeien uit uitgevoerde onderzoeken binnen het radiologisch zorgproces.

Deze eerste versie van de usecase 'Raadplegen beeld en verslag in persoonlijke gezondheidsomgeving' gaat over het beschikbaar stellen en inzien van medische beelden en verslagen die opgeslagen zijn bij zorgaanbieders die gebruikmaken van een XDS-infrastructuur. De ambitie is om dit in de nabije toekomst landelijk op te schalen, zodat beelden en verslagen van meer zorgaanbieders beschikbaar komen.

#### Infrastructuur
Voor deze usecase is een infrastructuur vereist waarin zorgaanbieders medische beelden en verslagen beschikbaar stellen via een XDS-gebaseerde uitwisselingsarchitectuur (IHE XDS). De infrastructuur moet ondersteuning bieden voor het registreren, opslaan en raadplegen van medische documenten volgens de XDS-profielen.

Daarnaast gelden de specificaties genoemd in de [algemene inleiding](https://informatiestandaarden.nictiz.nl/wiki/MedMij:FO:V1/FunctioneelOntwerp#Infrastructuur) van de functionele ontwerpen binnen MedMij.

#### Geografische reikwijdte
Geen nadere specificatie, anders dan genoemd in de [algemene inleiding](https://informatiestandaarden.nictiz.nl/wiki/MedMij:FO:V1/FunctioneelOntwerp#Geografische_reikwijdte) van de functionele ontwerpen binnen MedMij.

### Kwalificatie en testen
De vorige versie van dit ontwerp (1.0.0-rc.2) is in productie getoetst in een pilot met twee ziekenhuizen. Burgers konden hun medische beelden en verslagen via hun PGO inzien, en de gegevensdienst werkte technisch betrouwbaar. Deze versie verwerkt de verbeterpunten uit die pilot, doorloopt een ketentest en wordt daarna in productie genomen. Vervolgens vormt deze versie de basis voor een proof of concept, die onder meer met een productiepilot onderzoekt of de gegevensdienst via de landelijke infrastructuur voor beeldbeschikbaarheid tussen zorgaanbieders kan worden opgeschaald.

Later volgt meer informatie over kwalificatie.

## Usecases

### Algemeen
Een usecase is een gedetailleerde beschrijving van een praktijksituatie in de zorg, waarin het uitwisselen van informatie wordt uitgewerkt aan de hand van actoren en transacties. Hierbij wordt vastgelegd welke informatie op welk moment wordt gedeeld. Een usecase beschrijft een stap in het zorgproces en de bijbehorende informatiebehoefte. Een informatiestandaard kan meerdere usecases bevatten, die gekoppeld zijn aan scenario's. Wanneer meerdere usecases hetzelfde scenario gebruiken, kan een alternatieve indeling op basis van het proces nuttig zijn. In dit ontwerp wordt het ophalen van beelden en verslagen door een patiënt vanuit een zorgverlener als één activiteit beschouwd.

### Usecase: Raadplegen beeld en verslag in persoonlijke gezondheidsomgeving

#### Doel en relevantie raadplegen beeld en verslag
Het doel is om patiënten toegang te geven tot medische beelden en bijbehorende verslagen, zodat zij een beter inzicht krijgen in hun eigen medische situatie. Dit draagt bij aan een beter begrip van hun gezondheid en de behandelingen die zij ondergaan. Voor zorgverleners betekent dit dat patiënten beter geïnformeerd zijn over eerdere onderzoeken, wat kan bijdragen aan efficiëntere consulten en een beter afgestemd zorgproces.

##### Patiëntreis raadplegen beeld en verslag
Roos Dalstra heeft pijn op de borst en besluit naar de huisartsenpost te gaan. Hier aangekomen wordt ze gelijk naar de spoedeisende hulp doorverwezen. Er wordt een echo gemaakt van het hart. De cardioloog besluit haar in te sturen naar het academische ziekenhuis i.v.m. andere aandoeningen die Roos ook heeft. In het academische ziekenhuis worden nog een CT-scan en thoraxröntgenfoto gemaakt. Roos verblijft enkele dagen in het ziekenhuis en mag daarna naar huis. Roos wil bij thuiskomst de radiologische beelden en de bijbehorende verslagen van beide ziekenhuizen in haar persoonlijke gezondheidsomgeving (PGO) inzien. Hierdoor krijgt ze meer inzicht in haar situatie en kan ze de vervolgbehandeling beter voorbereiden.

#### Procesbeschrijving beeld en verslag
Ophalen en het overzicht zijn twee aparte stappen. Bij het ophalen ontvangt de PGO een lijst met metadata over de beschikbare beelden en verslagen, nog niet de beelden en verslagen zelf. De patiënt ziet deze lijst van beelden en/of verslagen in het overzicht. Pas als de patiënt een beeld of verslag kiest, vraagt de PGO dat op bij de zorgaanbieder.

##### Preproces
- De patiënt heeft toestemming gegeven voor het elektronisch uitwisselen van medische gegevens tussen de zorgverlener en de eigen PGO.
- Het beeld en/of het verslag zijn geregistreerd en beschikbaar voor systemen die gegevens kunnen verzamelen.

##### Proces
- De patiënt start in de eigen PGO het ophalen van het overzicht van beschikbare beelden en verslagen bij de zorgaanbieder.
- Het systeem van de patiënt (PGO) vraagt bij de zorgaanbieder op welke beelden en verslagen beschikbaar zijn.
- Het systeem van de zorgaanbieder (XIS) levert een lijst met metadata over de gevonden beelden en verslagen.
- De patiënt opent in de eigen PGO het overzicht van beelden en verslagen en ziet welke beelden en verslagen beschikbaar zijn.
- De patiënt kiest in het overzicht het gewenste beeld en/of verslag om te bekijken of te downloaden.
- Het systeem van de patiënt (PGO) vraagt het gekozen beeld en/of verslag op bij de zorgaanbieder.
- Het systeem van de zorgaanbieder (XIS) levert het gekozen beeld en/of verslag.

##### Postproces
- De patiënt ziet het opgevraagde beeld en/of verslag in de eigen PGO.

### Bedrijfsrollen en UML activity diagram
Deze usecase onderscheidt twee bedrijfsrollen, namelijk de *Patiënt* en de *Zorgaanbieder*, zoals te zien in onderstaande tabel.

| Bedrijfsrol (actor) | Beschrijving | Activiteit |
| --- | --- | --- |
| Patiënt | Gebruiker van de PGO | Wil medische beelden en verslagen raadplegen |
| Zorgaanbieder | Gebruiker van het XIS | Stelt medische beelden en verslagen beschikbaar |

**Tabel 1: Bedrijfsrollen**

### Informatieoverdracht
Zowel de patiënt als de zorgaanbieder maken ieder gebruik van een informatiesysteem:

- PGO (patiënt)
- XIS (zorgaanbieder)

#### Systemen en systeemrollen
Deze systemen kennen ieder verschillende systeemrollen, die het uitwisselen van gegevens tussen deze systemen mogelijk maken. Hier gaat het om de uitwisseling van beelden en verslagen die zijn geregistreerd bij de zorgaanbieder naar de patiënt.

| Systeem | Naam systeemrol | Systeemrolcode | Omschrijving |
| --- | --- | --- | --- |
| PGO | BeeldVerslagRaadplegen | BBS-BR-1.0.0-rc.2 | Raadplegen beeld en verslag bij zorgaanbieder |
| XIS | BeeldVerslagBeschikbaarStellen | BBS-BB-1.0.0-rc.2 | Beschikbaar stellen beeld en verslag bij patiënt |

**Tabel 2: Systeemrollen**

### Transacties en transactiegroepen
Het uitwisselen van gegevens tussen de verschillende systeemrollen gebeurt op basis van transacties. Een verzameling van transacties (bijvoorbeeld een vraag- en antwoordbericht) vormt een zogeheten transactiegroep. Voor de transacties die tussen de systeemrollen plaatsvinden, wordt met behulp van {{pagelink: LogicalModelsIndex, text: Logical Models}} de berichtspecificatie beschreven. Hier is bij de scenario’s beschreven uit welke gegevenselementen een transactie bestaat en wat de kardinaliteit van deze elementen is. Voor de technische specificaties, zie het {{pagelink: TD, text: technisch ontwerp}}.

| Transactiegroep | Transactie | Systeemrolcode | Systeem | Bedrijfsrol |
| --- | --- | --- | --- | --- |
| Verzamelen Beeld en verslag tijdlijn (PULL) | Raadplegen beeld en verslag tijdlijn | BBS-BR-1.0.0-rc.2 | PGO | Patiënt |
| Verzamelen Beeld en verslag tijdlijn (PULL) | Beschikbaar stellen beeld en verslag tijdlijn | BBS-BB-1.0.0-rc.2 | XIS | Zorgaanbieder |
| Verzamelen Beeld en verslag (PULL) | Raadplegen beeld en verslag | BBS-BR-1.0.0-rc.2 | PGO | Patiënt |
| Verzamelen Beeld en verslag (PULL) | Beschikbaar stellen beeld en verslag | BBS-BB-1.0.0-rc.2 | XIS | Zorgaanbieder |

**Tabel 3: Transactiegroepen**

### Dataset
De dataset is uitgewerkt aan de hand van {{pagelink: LogicalModelsIndex, text: Logical Models, anchor: Dataset}}.