# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#Asiakastarina)
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Tässä dokumentissa kuvaillaan vaatimusmäärittely opinnäytetyön tarkistustyökalulle.

### Palvelukuvaus

Palvelu sisältää JAMK:n opiskelijoiden opinnäytetöihin liittyvät tiedot ja tiedostot, aihe-ehdotuksesta aina opinnäytetyöryhmän lausuntoon asti.

### Vaatimusmäärittelytyön tilaaja

JAMK-IT TTOS100-kurssi

### Vaatimusmäärittelyn toimittaja

K5693

## Asiakastarina

KV:na haluan tarkastaa ja hyväksyä aiheen sähköisenä.
 
Opiskelijana haluan pystyä näkemään eri versiot päättötyöstä sekä niihin kirjatut kommentit.

Ohjaajana haluan nähdä eri versiot päättötyöstä ja kommentoida niitä sekä todeta työn etenemisen.

Toimeksiantajan haluan pystyä kommentoimaan ja arvioimaan päättötyötä.

 

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)



Sidosryhmä | Muuta
--- | ---
[Opiskelija](Asiakasprofiili1) | Päättötyön tekijä
[Ohjaaja1](Asiakasprofiili2)   |  Päättötyön ohjaaja 1
[Ohjaaja2](Asiakasprofiili3)   |   Päättötyön ohjaaja 2
[Toimeksiantaja](Asiakasprofiili4)   |   Päättötyön tilaaja
[Koulutusvastaava](Asiakasprofiili5)   |   Koulutusvastaava
[Opinnäytetyöryhmä](Asiakasprofiili6)   |   Opinnäytetyöryhmä
[Vertaisarvioija](Asiakasprofiili7)   |   Opiskelija arvioija


## Sidosryhmäkuva (Stakeholder map)

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


## Asiakaspolku (Customer Journey)

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Kaikilla pitää olla pääsy näkemään oma arviointi ja opinnäytetyön viimeisin versio, kun arviointi päätös on tehty. | Pääsyn hallinta | Ylläpito | 
| GENREQ002 | Dokumentin eri versiot pitää pysyä tallessa opinnäytetyön teon ajan | Dokumentin hallinta | Ylläpito | 
| GENREQ003 | Järjestelmän tulee käyttää JAMK:n ulkoasua | Ulkonäkö | Ohjelmoija | 
| GENREQ004 | Arviointiin pitää sisällyttää mahdollisuus vapaaseen tekstipalautteeseen | Mikä osa-alue | Kuka vastaa | 
| GENREQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 



## Yleiset käyttötapaukset (General Use Cases)


![](https://openclipart.org/image/800px/svg_to_png/28058/cfry-Use-Case.png&disposition=attachment)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Järjestelmä lähettää tiedon koulutusvastaavalle, kun opiskelija lataa aihe-ehdotuksensa järjestelmään. | Toiminnallinen | Ylläpito | 
| REQ002 | Järjestelmä lähettää yksilöidyn linkin opinnäytetyöstä ja arviointityökalusta, jokaiselle arvioijalle. | Toiminnallinen | Ylläpito | 
| REQ003 | Järjestelmä lähettää tiedon koulutusvastaavan valitsemille ohjaajille | Toiminnallinen | Ylläpito | 
| REQ004 | Työkalu laskee painotetun keskiarvon annetuista arvioista | Toiminnallinen | Ylläpito | 
| REQ005 | Järjestelmä tallentaa annetut arviot opinnäytetyöhön | Toiminnallinen | Ylläpito | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)



### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ006 | Järjestelmä tulee olla käytettävissä 24/7 | Suorituskyky | DBa | 
| REQ007 | Vaatimus? | Suorituskyky | DBa | 
| REQ008 | Vaatimus? | Suorituskyky | DBa | 


### Tietoturva?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ009 | Ainoastaan ohjaajat voivat nähdä kaikkien antamat arviot | Tietoturva | CIO | 
| REQ010 | Palveluun kirjautuminen ainoastaan JAMK-tunnuksilla | Tietoturva | CIO | 


## Palvelu MockUp-prototyyppi




## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](Ominaisuus1) | | |
| [Ominaisuus 2](Ominaisuus2) | | |
| [Ominaisuus 3](Ominaisuus3) | | |


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

