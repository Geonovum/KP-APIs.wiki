# Kennisplatform API's

Geonovum is samen met Bureau Forum Standaardisatie, Kamer van Koophandel, VNG Realisatie, Logius en het Kadaster het Kennisplatform API's gestart. Gezien de ontwikkeling naar een digitale samenleving waar veel digitale diensten eenvoudig met elkaar moeten kunnen samenwerken, geloven wij dat de Nederlandse overheid baat heeft bij een Kennisplatform API’s, waarin we gezamenlijk kijken naar strategische en tactische vraagstukken rond het ontwikkelen van API’s door de overheid en gebruik van deze APIs buiten en binnen de overheid.

* [Wat is een API?](https://www.geonovum.nl/node/250#Watis)
* [Waarom een kennisplatform?](https://www.geonovum.nl/node/250#kennisplatform)
* [Masterclasses](https://www.geonovum.nl/themas/kennisplatform-apis#Masterclasses)
* [API Strategie](https://www.geonovum.nl/node/250#APIStrategie)
* [Pas toe leg uit](https://www.geonovum.nl/node/250#PTLU)
* [Werkgroepen](https://www.geonovum.nl/node/250#werkgroepen)
* [Meedoen?](https://www.geonovum.nl/node/250#Meedoen)

> Copy of the readme:
# Readme KP-APIs

Meer informatie over het Kennisplatform APIs is te vinden op via <https://www.geonovum.nl/themas/kennisplatform-apis>.
Hier vind je ook de mogelijkheid je aan te melden voor de werkgroepen, het slack kanaal en de nieuwsbrief.

De API strategie bestaat uit een een inleidend document, verschillende normatieve documenten (NL GOV standaarden) en meerdere modulen die voor verschillende functionele of technische situaties kunnen worden ingezet. Een actueel overzicht van alle documenten is weergegeven in de onderstaande infographic:

![NL API Strategie Infographic](https://raw.githubusercontent.com/Geonovum/KP-APIs/0fc4558e76a2ef31883b4ccef7b9d16ec25ec26d/media/API_infographic.svg)

De verschillende onderdelen van de NL API Strategie bevat de volgende documenten:

| Onderdeel              | Documentnaam &  Verwijzing naar de gepubliceerde versie                                                          |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Algemeen               | [Inleiding NL API Strategie](https://geonovum.github.io/KP-APIs/API-strategie-algemeen/Inleiding/)               |
| Algemeen               | [Architectuur NL API Strategie](https://geonovum.github.io/KP-APIs/API-strategie-algemeen/Architectuur/)         |
| Algemeen               | [Gebruikerswensen NL API Strategie](https://geonovum.github.io/KP-APIs/API-strategie-algemeen/Gebruikerswensen/) |
| Normatief              | [API Design Rules (ADR)](https://publicatie.centrumvoorstandaarden.nl/api/adr/)                                  |
| Normatief              | [Open API Specification (OAS)](https://forumstandaardisatie.nl/open-standaarden/openapi-specification)           |
| Normatief              | [NL GOV OAuth profiel](https://publicatie.centrumvoorstandaarden.nl/api/oauth/)                                  |
| Normatief              | [Digikoppeling REST API koppelvlak specificatie](https://publicatie.centrumvoorstandaarden.nl/dk/restapi/)       |
| Functionele module     | [GEO module](https://geonovum.github.io/KP-APIs/API-strategie-modules/geospatial/)                               |
| Technische module      | [Transport Security module](https://geonovum.github.io/KP-APIs/API-strategie-modules/transport-security/)        |
| Technische module      | [Access control module](https://geonovum.github.io/KP-APIs/API-strategie-modules/access-control/)                |

## Folders

> De hoofdstructuur van de repository is aangepast !!!

Overzicht van de folders in de repository en het doel van de folder:

| Nr  | Folder                                         | Doel                                                                                                                                                                                             |
| --- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | archief                                        | Parkeren en bewaren alle oude files en media die niet meer actief wordt gebruikt.                                                                                                                |
| 2   | media                                          | Bron voor alle style sheets en media bestanden die in de tekst worden gebruikt. Zowel de bewerkbare bronbestanden als de gerenderde .svg, .png, .jpg bestanden worden in deze folder opgeslagen. |
| 3   | overleggen                                     | Hoofdmap voor alle werkmappen van de overleggen van de stuurgroep en werkgroepen.                                                                                                                |
| 3.1 | &nbsp;&nbsp;/Stuurgroep                        | Alle bestanden, verslagen en overige stukken van de stuurgroep.                                                                                                                                  |
| 3.2 | &nbsp;&nbsp;/Werkgroep API architectuur        | Alle bestanden, verslagen en overige stukken van deze werkgroep.                                                                                                                                 |
| 3.3 | &nbsp;&nbsp;/Werkgroep API beveiliging         | Alle bestanden, verslagen en overige stukken van deze werkgroep.                                                                                                                                 |
| 3.4 | &nbsp;&nbsp;/Werkgroep API design rules        | Alle bestanden, verslagen en overige stukken van deze werkgroep.                                                                                                                                 |
| 3.5 | &nbsp;&nbsp;/Werkgroep API design visie        | Alle bestanden, verslagen en overige stukken van deze werkgroep.                                                                                                                                 |
| 3.6 | &nbsp;&nbsp;/Werkgroep API strategie en beleid | Alle bestanden, verslagen en overige stukken van deze werkgroep.                                                                                                                                 |
| 4   | API-strategie-algemeen                         | Hoofdmap van de Algemene documenten van de API Strategie.                                                                                                                                        |
| 4.1 | &nbsp;&nbsp;/Inleiding                         | Map voor **het eerste inhoudelijke en inleidende document** <br />(wat iedereen moet lezen voor een algemeen beeld van de NL API Strategie.)                                                     |
| 4.2 | &nbsp;&nbsp;/Architectuur                      | Map voor het **architectuur document** van de NL API Strategie. <br />Dit document is een verdieping van de inleiding. [ARC]                                                                     |
| 4.3 | &nbsp;&nbsp;/Gebruikerswensen                  | Map voor het document over **gebruikerswensen** en het bieden van een uitstekende **developer experience**. [DEX]                                                                                |
| 5   | API-strategie-modules                          | Hoofdmap voor alle modulen                                                                                                                                                                       |
| 5.1 | &nbsp;&nbsp;/\_extensies-legacy                | Map voor de verzameling van oude extenties. Deze map wordt verwijdert wanneer alle extenties zijn verwerkt tot modulen.                                                                          |
| 5.2 | &nbsp;&nbsp;/\_template                        | Map voor de **template** die gebruikt kan worden voor nieuwe modulen                                                                                                                             |
| 5.3 | &nbsp;&nbsp;/access-control                    | Map voor de **module access control** [ACC]                                                                                                                                                      |
| 5.4 | &nbsp;&nbsp;/geospatial                        | Map voor de **module geospatial** [GEO]                                                                                                                                                          |
| 5.5 | &nbsp;&nbsp;/transport-security                | Map voor de **module transport security** [TRS]                                                                                                                                                  |
|     |                                                |                                                                                                                                                                                                  |
| 6   | API-strategie-governance                       | Hoofdmap voor alle governance documenten en bestanden van het Kennisplatform APIs en de NL-API-Strategie                                                                                         |
|     |                                                |                                                                                                                                                                                                  |