# Vaatimusmäärittely


## Sisällysluettelo
  
* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhmät-ja-profiilikuvaukset)
* [Sidosryhmäkuva](#sidosryhmäkuva)
* [Asiakaspolku](#asiaskaspolku)
* [Yleiset käyttötapaukset](#yleiset-käyttötapaukset)
* [Yleiset toiminnalliset vaatimukset](#yleiset-toiminnalliset-vaatimukset)
* [Yleiset ei-toiminnalliset vaatimukset](#yleiset-ei-toiminnalliset-vaatimukset)
* [Suorityskykyvaatimukset](#suorituskykyvaatimukset)
* [Tietoturvavaatimukset](#tietoturvavaatimukset)
* [MockUp -prototyyppi](#mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](#tärkeimmät-tunnistetut-ominaisuudet)
* [Julkaisun suunnitelma](#julkaisun-suunnitelma)
* [Testitapaukset](#testitapaukset)
* [Lähteet](#lähteet)

## Johdatus

Tässä dokumentissa kuvaillaan vaatimusmäärittely opinnäytetyön arviointityökalulle.

### Palvelukuvaus

Palvelu sisältää JAMK:n opiskelijoiden opinnäytetöihin liittyvät tiedot ja tiedostot, aihe-ehdotuksesta aina opinnäytetyöryhmän lausuntoon asti.

### Vaatimusmäärittelytyön tilaaja

JAMK-IT TTOS100-kurssi

### Vaatimusmäärittelyn toimittaja

K5693

[Takaisin ylös](#vaatimusmäärittely)
  
  
## Asiakastarina
  
KV:na haluan tarkastaa ja hyväksyä aiheen sähköisenä.
 
Opiskelijana haluan pystyä näkemään eri versiot päättötyöstä sekä niihin kirjatut kommentit.

Ohjaajana haluan nähdä eri versiot päättötyöstä ja kommentoida niitä sekä todeta työn etenemisen.

Toimeksiantajana haluan pystyä kommentoimaan ja arvioimaan päättötyötä.
  
[Takaisin ylös](#vaatimusmäärittely) 
  
  
## Sidosryhmät ja profiilikuvaukset
  
| Sidosryhmä | Muuta |
|:-:|:-:|
[Opiskelija](Asiakasprofiili1) | Päättötyön tekijä |
[Ohjaaja1](Asiakasprofiili2)   |  Päättötyön ohjaaja 1 |
[Ohjaaja2](Asiakasprofiili3)   |   Päättötyön ohjaaja 2 |
[Toimeksiantaja](Asiakasprofiili4)   |   Päättötyön tilaaja |
[Koulutusvastaava](Asiakasprofiili5)   |   Koulutusvastaava |
[Opinnäytetyöryhmä](Asiakasprofiili6)   |   Opinnäytetyöryhmä |
[Vertaisarvioija](Asiakasprofiili7)   |   Opiskelija arvioija |
  
[*Takaisin ylös*](#vaatimusmäärittely)
  
  
## Sidosryhmäkuva 
  
![](https://www.lucidchart.com/publicSegments/view/d25d129d-fc23-46c3-9e8b-80131360623a/image.png)
  
[*Takaisin ylös*](#vaatimusmäärittely)
  
  
## Asiakaspolku
  
Asiakaspolku opinnäytetyön etenemisestä Oppilaan silmin.
  
![](https://www.lucidchart.com/publicSegments/view/55022f96-b286-4680-9d07-6720b35ee811/image.png)
  
[*Takaisin ylös*](#vaatimusmäärittely)
  
  
## Yleiset käyttötapaukset

| Käyttötapaus | Selite |
|:-:|:-:|  
| [UseCase1](UseCase1) | Aihe-ehdotuksen jättäminen |
| [UseCase2](UseCase2) | Toimeksiantajan arviointi |
  
[*Takaisin ylös*](#vaatimusmäärittely)
  
  
## Yleiset toiminnalliset vaatimukset
  
| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Järjestelmä lähettää tiedon koulutusvastaavalle, kun opiskelija lataa aihe-ehdotuksensa järjestelmään. | Toiminnallinen | Ylläpito | 
| GENREQ002 | Järjestelmä lähettää yksilöidyn linkin opinnäytetyöstä ja arviointityökalusta, jokaiselle arvioijalle. | Toiminnallinen | Ylläpito | 
| GENREQ003 | Järjestelmä lähettää tiedon koulutusvastaavan valitsemille ohjaajille | Toiminnallinen | Ylläpito | 
| GENREQ004 | Työkalu laskee painotetun keskiarvon annetuista arvioista | Toiminnallinen | Ylläpito | 
| GENREQ005 | Järjestelmä tallentaa annetut arviot opinnäytetyöhön | Toiminnallinen | Ylläpito | 
| GENREQ006 | Kaikilla pitää olla pääsy näkemään oma arviointi ja opinnäytetyön viimeisin versio, kun arviointi päätös on tehty. | Toiminnallinen | Ylläpito | 
| GENREQ007 | Dokumentin eri versiot pitää pysyä tallessa opinnäytetyön teon ajan | Toiminnallinen | Ylläpito | 
| GENREQ008 | Oppilastietojen haku ei saa kestää yli 10 sekuntia | Toiminnallinen | Ylläpito |  
| GENREQ009 | Arviointiin pitää sisällyttää mahdollisuus vapaaseen tekstipalautteeseen | Toiminnallinen | Ylläpito | 
| GENREQ010 | Järjestelmä lähettää yhteenvedon ohjaajille, kun kaikki osapuolet ovat suorittaneet arvioinnin. | Toiminnallinen | Ylläpito | 
  
[*Takaisin ylös*](#vaatimusmäärittely)
  
  
## Yleiset ei-toiminnalliset vaatimukset
  
| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| NONREQ001 | Järjestelmän tulee käyttää JAMK:n ulkoasua | Ei-toiminnallinen | Ylläpito |  
| NONREQ002 | Postinumeron tarkistus ei saa kestää yli 3 sekuntia | Ei-toiminnallinen | Ylläpito | 
| NONREQ003 | Kirjautumislinkin varmennus ei saa kestää yli 5sek. | Ei-toiminnallinen | Ylläpito | 
| NONREQ004 | Kirjautumislinkin tulee vanheta 5 arkipäivän sisällä. | Ei-toiminnallinen | Ylläpito | 
| NONREQ005 | Samaa kirjautumislinkkiä ei voi käyttää useammin kuin kerran. | Ei-toiminnallinen | Ylläpito |
  
[*Takaisin ylös*](#vaatimusmäärittely)
  
  
### Suorituskykyvaatimukset
  
| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| PERFREQ001 | Järjestelmä tulee olla käytettävissä 24/7 | Suorituskyky | DBa | 
| PREFREQ002 | Järjestelmän tulee pystyä käsittelemään monia yhtäaikaisia kirjautumisia | Suorituskyky | DBa | 
  
  
[*Takaisin ylös*](#vaatimusmäärittely)
  
### Tietoturvavaatimukset
  
| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| SECREQ001 | Ainoastaan ohjaajat voivat nähdä kaikkien antamat arviot | Tietoturva | CIO | 
| SECREQ002 | Palveluun kirjautuminen ainoastaan JAMK-tunnuksilla | Tietoturva | CIO | 
  
[*Takaisin ylös*](#vaatimusmäärittely)
  
  
## MockUp-prototyyppi

| Prototyyppi | Selite |
| :-: | :-: |  
| [FluidUI](https://www.fluidui.com/editor/live/livePreview/cF9OVGNLTGlwcnQ5M3QyTjZyNDNJcnI4VlRMdVRua2J0ZA==) | Arviointityökalu prototyyppi |
  
[*Takaisin ylös*](#vaatimusmäärittely)
  
  
## Tärkeimmät tunnistetut ominaisuudet
  
| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Kirjautuminen](Ominaisuus1) | Korkea | Tehtävä ensimmäiseksi |
| [Tiedostojen lisääminen](Ominaisuus2) | Korkea | |
| [Kertakirjautuminen](Ominaisuus3) | Matala | Viimeiseinä |
  
[*Takaisin ylös*](#vaatimusmäärittely)
  
  
## Julkaisun suunnitelma
  
![](https://www.lucidchart.com/publicSegments/view/edf2c6e8-5e39-4dc4-bb0f-8e731f57cc92/image.png)
  
[*Takaisin ylös*](#vaatimusmäärittely)
  
  
## Testitapaukset
  
| TestitapausID | Perustuu |
| :-: | :-: |
| [TCID0001](Testitapaus1) | [UseCase1](UseCase1) |
| [TCID0002](Testitapaus2) | [GENREQ001](#yleiset-toiminnalliset-vaatimukset) |
| [TCID0003](Testitapaus3) | [GENREQ007](#yleiset-toiminnalliset-vaatimukset) |
| [TCID0004](Testitapaus4) | [GENREQ008](#yleiset-toiminnalliset-vaatimukset) |
| [TCID0005](Testitapaus5) | [UseCase2](UseCase2), [NONREQ003](#yleiset-ei-toiminnalliset-vaatimukset) |
  
  
*Lähteet*
  
| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely | https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely | 

