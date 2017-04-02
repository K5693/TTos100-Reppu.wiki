### Testitapaus ID  : TCID0001

  * Testitapauksen suunnittelija: K5693
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 03.04.2017

### Päivityshistoria

* versio 0.1 - 03.04.2017 - K5693 - testitapauksen luonti

### Testitapauksen kuvaus

Tarkistetaan, että oppilaan tietojen haku ei kestä yli 10 sekuntia.

### Lähde testille

Testi on suunniteltu vaatimuksen [GENREQ008](https://github.com/K5693/TTos100-Reppu/wiki/Vaatimusmaarittely#yleiset-toiminnalliset-vaatimukset) pohjalta.

### Alkutilanne: 
  
Opiskelijan tunnistus pitää olla valmiina ja toiminnassa.

### Testiaskeleet:
  
| Askel | Toiminta | Odotettu tulos |
|:-:|:-:|:-:|
| 1. | Kirjaudutaan JAMK opiskelijatunnuksella järjestelmään. | Kirjautuminen oikeilla tunnuksilla onnistuu. |
| 2. | Otetaan aikaa kauanko opiskelija tietojen haku kestää. | Opiskelijan tiedot latautuvat järjestelmään. |
| 3. | Tarkistetaan opiskelijan tiedot. | Oikean opiskelijan tiedot. |
  
### Huomioitava testin aikana

 *Huomio*. Opiskelijan tiedot pitäisivät tulla välittömästi oikeiden kirjautumistietojen syöttämisen jälkeen.

### Testin lopputilanne

Oikeat tiedot ovat luettavissa näytöltä.

### Testin tulos:

* PASS: Opiskelija tunnistus ja tietojen haku kestää alle 10 sekuntia.
* FAIL: Opiskelija tunnistus ja tietojen haku kestää yli 10 sekuntia.