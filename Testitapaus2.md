### Testitapaus ID  : TCID0002

  * Testitapauksen suunnittelija: K5693
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 03.04.2017

### Päivityshistoria

* versio 0.1 - 03.04.2017 - K5693 - testitapauksen luonti

### Testitapauksen kuvaus

Tarkistetaan, että järjestelmä lähettää viestin uudesta aihe-ehdotuksesta koulutusvastaavalle.

### Lähde testille

Testi on suunniteltu vaatimuksen [GENREQ001](https://github.com/K5693/TTos100-Reppu/wiki/Vaatimusmaarittely#yleiset-toiminnalliset-vaatimukset) pohjalta.

### Alkutilanne: 
  
Aihe-ehdotus on ladattu järjestelmään, toimeksiantajan tiedot on täytetty, tallenna nappia ei ole painettu.

### Testiaskeleet:

| Askel | Toiminta | Odotettu tulos |
|:-:|:-:|:-:|
 | 1. | Painetaan tallenna nappia. | Ilmoitus tallennus onnistui. |
 | 2. | Kuitataan ilmoitus. | Järjestelmä palaa kirjautumisen jälkeiseen ikkunaan. |
 | 3. | Avataan koulutusvastaavan sähköpostit ja tarkistetaan onko ilmoitus saapunut. | Sähköposti-ilmoitus uudesta aihe-ehdotuksesta. |
 | 4. | Kirjaudutaan järjestelmään koulutusvastaavana järjestelmään ja tarkistetaan, että ilmoitus oli oikeasta aihe-ehdotuksesta. | Oikea aihe-ehdotus löytyy järjestelmästä. |
  
### Huomioitava testin aikana

 *Huomio*. Tallennus ilmoituksen ei saa kestää yli 3 sekuntia.
 *Huomio*. Sähköpostin tulisi lähteä välittömästi tallenna napin painalluksen jälkeen.

### Testin lopputilanne

Koulutusvastaavan sähköposteista löytyy aihe-ehdotusilmoitus ja kyseinen aihe-ehdotus löytyy järjestelmästä koulutusvastaavan tunniksilla.

### Testin tulos:

* PASS: Sähköposti lähetys ok ja aihe-ehdotus järjestelmässä näkyvissä koulutusvastaavan tunnuksilla.
* FAIL: Shhköposti ei lähtenyt tai aihe-ehdotus ei näkyvissä koulutusvastaavan tunnuksilla.