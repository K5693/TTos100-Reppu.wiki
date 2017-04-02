### Testitapaus ID  : TCID0001

  * Testitapauksen suunnittelija: K5693
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 03.04.2017

### Päivityshistoria

* versio 0.1 - 03.04.2017 - K5693 - testitapauksen luonti

### Testitapauksen kuvaus

Tarkistetaan, että aihe-ehdotuksen jättäminen onnistuu.

### Lähde testille

Testi on suunniteltu käyttötapauksen [UseCase1](UseCase1) pohjalta.

### Alkutilanne: 
  
Opiskelijan tunnistus pitää olla valmiina ja toiminnassa.

### Testiaskeleet:
  
| Askel | Toiminta | Odotettu tulos |
|:-:|:-:|:-:|
| 1. | Kirjaudutaan JAMK opiskelijatunnuksella järjestelmään. | Kirjautuminen oikeilla tunnuksilla onnistuu. |
| 2. | Ladataan PDF-dokumentti järjestelmään. | Tiedoston lataus onnistuu. |
| 3. | Kirjataan toimeksiantajan tiedot järjestelmään. | Pakollisten tietokenttien täyttö onnistuu ja on pakotettu. |
| 4. | Painetaan tallenna. | Tiedot ja tiedosto tallentuu ja niihin jäävät oikeat aikaleimat. |
  
### Huomioitava testin aikana

 *Huomio*. Pakolliset tietokentät tulee olla pakotettuja.

### Testin lopputilanne

Järjestelmä palaa kirjautumisen jälkeiseen ikkunaan ja näyttää aihe-ehdotuksen ladatuksi.

### Testin tulos:

* PASS: Tiedosto ja tiedot tallentuvat oikein sekä pakolliset tietokentät olivat pakotettuja.
* FAIL: Tiedosto tai tiedot eivät tallentuneet tai pakolliset tietokentät eivät olleet pakotettuja.