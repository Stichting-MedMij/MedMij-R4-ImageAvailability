---
topic: FunctioneleEisen
---

# Functionele eisen

## Inleiding
Deze functionele eisen zijn opgesteld voor de DVA's en PGO's in het kader van gegevensdienst Beeldbeschikbaarheid. Ze beschrijven de minimale eisen waaraan voldaan moet worden om deze gegevensdienst correct te ondersteunen. Hieraan moet door een DVA of PGO altijd worden voldaan om gekwalificeerd te worden voor de gegevensdienst.

Naast de functionele eisen zijn ter ondersteuning ook {{pagelink: Weergavevoorbeelden, text: weergavevoorbeelden}} opgesteld. De weergavevoorbeelden bestaan uit visuele richtlijnen en UX-voorbeelden die aangeven hoe deze functionaliteit patiëntvriendelijk kan worden gepresenteerd.

## Eisen voor DVA
<a name="EisRateLimiting"></a> | ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 1 | PGO-leverancier | Inzicht in de manier waarop rate limiting door de DVA is geconfigureerd | Een stabielere aansluiting op de DVA heb |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | De DVA stelt documentatie beschikbaar waarin beschreven is hoe rate limiting is toegepast. |
| 2. | Als de limiet gespecificeerd door de DVA wordt overschreden door de PGO, wordt als response een HTTP-statuscode 429 (Too Many Requests) gegeven op de request(s) van de PGO. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 2 | PGO-leverancier | Eenduidige foutinformatie ontvangen bij het ophalen en tonen van beelden en verslagen | De zorggebruiker een passende melding kan tonen die aansluit bij de oorzaak van het probleem |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | De DVA retourneert bij iedere fout tijdens een ITI-67- of ITI-68-transactie een HTTP-statuscode waarmee de PGO de fout kan classificeren. |
| 2. | De DVA retourneert HTTP-statuscode 400 indien een verzoek niet verwerkt kan worden als gevolg van een ongeldige of onvolledige aanvraag. |
| 3. | De DVA retourneert HTTP-statuscode 401 of 403 indien een verzoek niet verwerkt kan worden als gevolg van een authenticatie- of autorisatieprobleem. |
| 4. | De DVA retourneert HTTP-statuscode 404 indien een opgevraagd beeld, verslag, studie, serie of instance niet beschikbaar is. |
| 5. | Indien een studie, serie of instance ontbreekt, bevat de foutrespons voldoende informatie om vast te stellen of het ontbreken betrekking heeft op het volledige opgevraagde object of op een onderdeel daarvan. |
| 6. | De DVA retourneert HTTP-statuscode 500, 502 of 504 indien een verzoek niet verwerkt kan worden als gevolg van een technische storing in de DVA, een achterliggende voorziening of een timeout. |
| 7. | Indien een beeld of verslag niet weergegeven kan worden nadat het succesvol is opgehaald, levert de DVA foutinformatie die door de PGO onderscheiden kan worden van een situatie waarin het betreffende object niet beschikbaar is. |
| 8. | De DVA retourneert foutinformatie op een consistente wijze voor gelijke foutcondities binnen ITI-67- en ITI-68-transacties. |
| 9. | De DVA retourneert HTTP-statuscode 429 met een Retry-After-header indien een verzoek niet verwerkt kan worden doordat de DVA of een achterliggende voorziening tijdelijk overbelast is. Overschrijdt de PGO de rate limiting, dan retourneert de DVA HTTP-statuscode 429, zoals in {{pagelink: Functionele eisen, text: deze, anchor: EisRateLimiting}} eis voor DVA, bij voorkeur met een Retry-After-header. |

## Eisen voor PGO
| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 1 | Zorggebruiker | Zo vroeg mogelijk in het proces geattendeerd worden dat mijn beelden het beste bekeken kunnen worden op een computerscherm | Begrijp dat mijn beelden op een groot scherm duidelijker getoond en beter beoordeeld kunnen worden dan op een mobiel of tablet, en dat ik mijn beelden niet onnodig op een ongeschikt apparaat ophaal |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Er wordt zo vroeg mogelijk in het proces een visueel duidelijke melding getoond, in ieder geval vóór het ophalen van beelden in het overzichtsscherm op mobiel of tablet (in zowel de webviewer als DICOM-download). |
| 2. | In de melding wordt een advies beschreven om de beelden op een computerscherm te bekijken. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 2 | Zorggebruiker | Inzage hebben in mijn beschikbare beelden en verslagen | Altijd een actueel overzicht van de beelden en verslagen van mijn zorgaanbieder(s) heb |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Elke keer dat het overzichtsscherm wordt geopend, wordt het overzicht van beelden en verslagen (opnieuw) opgehaald bij alle zorgaanbieders waarbij eerder beelden en verslagen zijn opgehaald. |
| 2. | Voor elk document (i.e. beeld of verslag) wordt basisinformatie getoond, namelijk: <br/> <ul> <li> onderzoeksdatum (VerrichtingStartDatum, bbs-dataelement-174); <li> type document; <li> naam onderzoek (BeeldTitel, bbs-medmij-dataelement-1; VerslagTitel, bbs-medmij-dataelement-2); <li> zorgaanbieder (OrganisatieNaam, bbs-dataelement-523); <li> uitvoerend zorgverlener (indien beschikbaar) (Uitvoerder.Zorgverlener.Naamgegevens (Voornamen/Initialen/Geslachtsnaam), bbs-dataelement-385); <li> type beeld (Modaliteit, bbs-medmij-dataelement-5). |
| 3. | Als de titel van het beeld of verslag ontbreekt, dan wordt dit expliciet vermeld in de betreffende overzichtsregel. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 3 | Zorggebruiker | Geïnformeerd worden dat er een vertraging kan zitten op de vrijgave van de beelden en verslagen van mijn onderzoek | Duidelijkheid heb over de variërende tijdsduur in beschikbaarheid van mijn beelden en verslagen |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Er wordt in het overzichtsscherm een visueel duidelijke melding getoond met daarin beschreven dat er een aantal dagen vertraging kan zitten op de vrijgave van de beelden en verslagen na onderzoeksdatum met een tijdsduur afhankelijk van betreffende zorgaanbieder(s). |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 4 | Zorggebruiker | Beelden in de webviewer bekijken | Geen DICOM-viewer op mijn apparaat hoef te downloaden |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Vanuit het overzichtsscherm kan de gebruiker met één klik een viewer openen om beelden te bekijken. |
| 2. | Bij het uitvoeren van de requests aan de DVA wordt rekening gehouden met de door de DVA gespecificeerde rate limiting. |
| 3. | De gebruiker kan (rendered) DICOM-beelden bekijken zonder extra software te installeren. |
| 4. | De viewer werkt in gangbare webbrowsers en is bruikbaar op desktop, tablet en mobiel (responsive of mobiele variant). |
| 5. | De gebruiker krijgt duidelijke visuele feedback (bijvoorbeeld een laadindicator of wachtcursor met tekst) wanneer beelden worden geladen. |
| 6. | Indien mogelijk wordt de voortgang van het laden weergegeven in procenten of met een voortgangsbalk. |
| 7. | Als het laden langer duurt dan 60 seconden, dient de gebruiker te worden geïnformeerd. |
| 8. | De viewer opent in hetzelfde venster of in een herkenbare pagina binnen de PGO (geen verwarring met andere portalen). |
| 9. | De gebruiker kan in- en uitzoomen bij het bekijken van het beeld. |
| 10. | De gebruiker kan intuïtief door de beelden binnen een beeldenreeks (serie) navigeren (bijvoorbeeld door te scrollen of te swipen) en deze afspelen als een filmpje wanneer een document meerdere beelden bevat (bijvoorbeeld bij een CT of MRI). Intuïtief houdt hier in dat de gebruiker met één handeling naar het volgende of vorige beeld gaat: bij meerdere instances door de instances, bij één multiframe-instance door de frames. |
| 11. | Bevat een serie naast andere instances een multiframe-instance, dan wordt deze als één beeld getoond, met een aanduiding dat het meerdere beelden bevat. De gebruiker kan de multiframe-instance openen om door de frames te navigeren en deze af te spelen, en keert bij het verlaten terug naar de serie. |
| 12. | Bevat een serie een PDF-document (SOP-klasse Encapsulated PDF Storage), dan wordt dit niet als beeld getoond, maar herkenbaar als document. De gebruiker kan het PDF-document openen en lezen zoals beschreven in eis 5. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 5 | Zorggebruiker | Verslagen kunnen bekijken via de browser | Geen PDF-software op mijn apparaat hoef te downloaden |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Verslagen zijn in de PGO te openen zonder externe PDF-viewer of door ze eerst te downloaden. |
| 2. | Verslagen zijn leesbaar op alle schermformaten (desktop, tablet, mobiel). |
| 3. | De gebruiker kan in- en uitzoomen bij het bekijken van het verslag. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 6 | Zorggebruiker | In het overzicht van mijn beelden en verslagen direct zien welke documenten bij hetzelfde onderzoek horen | Direct zie wat er per onderzoek beschikbaar is en mijn uitslag (beeld en verslag samen) kan interpreteren om goed voorbereid te zijn op een vervolgconsult |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Bij elk verslag of beeld wordt automatisch gecontroleerd of er een bijbehorend gekoppeld document is (i.e. verslag bij beeld of beeld bij verslag). |
| 2. | Indien gekoppeld, worden beeld en verslag in het overzicht duidelijk visueel gelinkt. |
| 3. | De koppeling gebeurt op basis van een gedeelde unieke identifier (AccessionNumber, bbs-medmij-dataelement-3). |
| 4. | Bij elk onderzoek in het overzicht geven iconen of labels aan welke documenten beschikbaar zijn: een beeldicoon of -label als er alleen een beeld is, een verslagicoon of -label als er alleen een verslag is, en beide iconen of labels als er zowel een beeld als verslag beschikbaar zijn. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 7 | Zorggebruiker | Beelden en verslagen in het overzicht op chronologische volgorde van onderzoeksdatum zien | Ik niet hoef te sorteren om het juiste beeld te vinden |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Beelden en verslagen worden automatisch gesorteerd op onderzoeksdatum (VerrichtingStartDatum, bbs-dataelement-174), van meest recent naar minst recent. |
| 2. | De sortering kan handmatig worden gewijzigd. |
| 3. | De sortering blijft behouden bij filteracties door de gebruiker. |
| 4. | De onderzoeksdatum wordt zichtbaar getoond bij ieder verslag/beeld. |
| 5. | Indien twee documenten dezelfde onderzoeksdatum hebben, worden ze op tijdstip gesorteerd (indien beschikbaar). |
| 6. | De sortering blijft behouden na openen en sluiten van een beeld of verslag. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 8 | Zorggebruiker | Beelden en verslagen van meerdere zorgaanbieders in één overzicht kunnen bekijken | Ik in één oogopslag kan zien bij welke zorgaanbieders ik ben geweest en welke beelden en verslagen daar zijn opgevraagd |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Beelden en verslagen van meerdere zorgaanbieders worden in één gecombineerd overzicht weergegeven. |
| 2. | Elk beeld en verslag in het overzicht toont duidelijk de naam van de zorgaanbieder waar het onderzoek heeft plaatsgevonden. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 9 | Zorggebruiker | Beelden en verslagen in het overzicht kunnen filteren op basis van onderzoeksdatum | Snel de juiste onderzoeken kan zien |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | De gebruiker kan een datumfilter instellen in het overzichtsscherm van beelden en verslagen (bijvoorbeeld via datumselectie, periode of jaar). |
| 2. | Het filter werkt op onderzoeksdatum (VerrichtingStartDatum, bbs-dataelement-174). |
| 3. | Er is standaard geen filter actief; alle beelden en verslagen worden getoond tot de gebruiker zelf filtert. |
| 4. | Na toepassing van een filter wordt het overzicht direct bijgewerkt zonder paginaverversing. |
| 5. | De filtering blijft behouden na openen en sluiten van een beeld of verslag. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 10 | Zorggebruiker | Beelden en verslagen in het overzicht kunnen doorzoeken | Snel de juiste onderzoeken kan zien |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Zoeken op (een deel van) de naam van het onderzoek in een zoekbalk is mogelijk. |
| 2. | Invoer in de zoekbalk filtert de rijen in realtime of na bevestiging (bijvoorbeeld Enter-toets). |
| 3. | Invoer in de zoekbalk filtert de rijen op basis van deels overeenkomende waarden in de kolommen ('contains'). |
| 4. | De zoekterm wordt niet hoofdlettergevoelig behandeld (i.e. zoeken is case insensitive). |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 11 | Zorggebruiker | Beelden kunnen downloaden in het originele bestandsformaat via een knop in mijn PGO | Zelf beschikking heb over mijn beelden en deze kan delen met andere zorgverleners of bewaren voor mijn eigen administratie |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Bij elk beschikbaar beeld is een duidelijke knop zichtbaar met het label 'Download beeld'. |
| 2. | De gebruiker kan kiezen om dit op te slaan in: <br/> <ul> <li> [DICOM-formaat](https://dicom.nema.org/medical/dicom/2018d/output/html/part10.html) (standaard voor beelden); <li> JPEG-formaat (voor persoonlijk gebruik of eenvoudige weergave); <li> PDF-formaat (voor persoonlijk gebruik of eenvoudige weergave) voor de volgende SOP-klasse: Encapsulated PDF Storage. |
| 3. | Wanneer de gebruiker kiest voor het originele formaat (DICOM), wordt een melding getoond met: <br/> <ul> <li> de aanduiding dat het om een DICOM-bestand gaat en dat er een geschikte viewer nodig is; <li> een waarschuwing dat de bestandsgrootte groot kan zijn. |
| 4. | Bevat het beeld een PDF-document (SOP-klasse Encapsulated PDF Storage), dan biedt de PGO op basis van de SOP-klasse het PDF-formaat aan in plaats van het JPEG-formaat. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 12 | Zorggebruiker | Verslagen van beelden kunnen downloaden via een knop in mijn PGO | Zelf beschikking heb over mijn verslagen |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Bij elk beschikbaar verslag is een duidelijke knop zichtbaar met het label 'Download verslag'. |
| 2. | Verslagen zijn te downloaden als PDF-bestand. |
| 3. | Na het klikken op de downloadknop ontvangt de gebruiker visuele feedback, bijvoorbeeld een melding 'Download gestart' of 'Verslag opgeslagen'. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 13 | Zorggebruiker | Beelden en verslagen in het overzicht kunnen filteren op basis van zorgaanbieder | Ik snel gegevens van een specifieke zorgverlener kan bekijken |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | De gebruiker ziet een filter waarin de beschikbare zorgaanbieders worden weergegeven. |
| 2. | Na selectie van een zorgaanbieder worden alleen de bijbehorende beelden en verslagen getoond in het overzicht. |
| 3. | In het overzicht is voor ieder beeld en verslag duidelijk aangegeven welke zorgaanbieder het heeft aangeleverd. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 14 | Zorggebruiker | Bij het beeld en verslag de betrokken zorgverlener(s) zien indien beschikbaar gesteld door de zorgaanbieder | Weet welke zorgverlener verantwoordelijk is voor de informatie |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Bij elk beeld of verslag wordt de beschikbaar gestelde naam en/of het specialisme van de uitvoerende zorgverlener (bbs-dataelement-187) getoond. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 15 | Zorggebruiker | Geattendeerd worden op het risico van mogelijke onjuiste interpretatie van de beelden en verslagen | Een zo juist mogelijke interpretatie van de beelden en verslagen heb |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Er wordt in het overzichtsscherm van beelden en verslagen eenmalig de volgende disclaimer getoond: <br/> <br/> *Uw behandelend specialist heeft de beelden of de uitslag misschien nog niet bekeken of met u besproken.* <br/> *De informatie kan soms moeilijk te begrijpen zijn.* <br/> *Zonder extra uitleg kunt u de informatie verkeerd begrijpen.* <br/> *Bespreek uw vragen met uw behandelend specialist.* |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 16 | Zorggebruiker | Geattendeerd worden wanneer beelden of verslagen niet beschikbaar, niet volledig beschikbaar of niet kunnen worden weergegeven | Begrijp dat informatie ontbreekt, onvolledig is of niet beschikbaar is en ik hier rekening mee kan houden bij het raadplegen van mijn gegevens |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Indien tijdens een ITI-67- of ITI-68-transactie een ongeldige aanvraag optreedt die resulteert in HTTP-statuscode 400, informeert de PGO de gebruiker in het overzicht van beelden en verslagen respectievelijk bij de weergave van een beeld of verslag dat door een technisch probleem geen gegevens kunnen worden weergegeven. |
| 2. | Indien tijdens een ITI-67- of ITI-68-transactie een authenticatie- of autorisatieprobleem optreedt dat resulteert in HTTP-statuscode 401 of 403, informeert de PGO de gebruiker in het overzicht van beelden en verslagen respectievelijk bij de weergave van een beeld of verslag dat opnieuw inloggen nodig kan zijn om de gegevens te kunnen raadplegen. |
| 3. | Indien tijdens een ITI-68-transactie HTTP-statuscode 404 wordt ontvangen en het opgevraagde beeld of verslag niet beschikbaar is, informeert de PGO de gebruiker bij de weergave van het beeld of verslag dat de gegevens niet beschikbaar zijn bij de zorgaanbieder. |
| 4. | Indien tijdens een ITI-68-transactie HTTP-statuscode 404 wordt ontvangen waardoor een beeldenreeks (serie) niet volledig kan worden weergegeven, informeert de PGO de gebruiker bij de weergave van het beeld dat een deel van de beelden niet beschikbaar is. |
| 5. | Indien tijdens een ITI-67- of ITI-68-transactie een technische storing optreedt die resulteert in HTTP-statuscode 500, 502 of 504, of indien een beeld of verslag niet kan worden weergegeven als gevolg van een renderfout of een SOP-Class die niet wordt ondersteund, informeert de PGO de gebruiker in het overzicht van beelden en verslagen respectievelijk bij de weergave van het beeld of verslag dat door een probleem geen gegevens kunnen worden weergegeven en dat het later opnieuw geprobeerd kan worden. |
| 6. | Indien tijdens een ITI-67- of ITI-68-transactie HTTP-statuscode 429 wordt ontvangen, herhaalt de PGO het verzoek niet eerder dan het tijdstip in de Retry-After-header, als die is meegegeven. Duurt het ophalen daardoor langer dan 60 seconden, dan informeert de PGO de gebruiker in het overzicht van beelden en verslagen respectievelijk bij de weergave van een beeld of verslag dat het op dit moment druk is en dat het later opnieuw geprobeerd kan worden. |
| 7. | In de weergavemelding wordt opgenomen met wie de gebruiker contact kan opnemen. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 17 | Zorggebruiker | Dat beelden die onderdeel uitmaken van dezelfde serie in de juiste volgorde worden getoond | Een dergelijke reeks van beelden correct kan interpreteren |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Alle opgehaalde beelden van een beeldenreeks (serie) worden in de juiste volgorde getoond of afgespeeld, zoals {{pagelink: TD, text: hier, anchor: RetrieveImagesRequestMessageWADORS}} beschreven in het technisch ontwerp. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 18 | Zorggebruiker | Dat frames die onderdeel uitmaken van hetzelfde beeld op de juiste volgorde worden getoond | Een dergelijk beeld correct kan interpreteren |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Alle opgehaalde frames van een beeld worden op numerieke volgorde van de bijbehorende framenummers getoond of afgespeeld. |