### Testitapaus ID  : TCID0003

  * Testitapauksen suunnittelija: K5693
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 03.04.2017

### Päivityshistoria

* versio 0.1 - 03.04.2017 - K5693 - testitapauksen luonti

### Testitapauksen kuvaus

Tarkistetaan, että versionhallinta toimii ja dokumentit pysyvät tallessa.

### Lähde testille

Testi on suunniteltu vaatimuksen [GENREQ007](https://github.com/K5693/TTos100-Reppu/wiki/Vaatimusmaarittely#yleiset-toiminnalliset-vaatimukset) pohjalta.

### Alkutilanne: 
  
Opiskelijan tunnistus pitää olla valmiina ja toiminnassa, aihe-ehdotuksen hyväksytty.

### Testiaskeleet:
  
| Askel | Toiminta | Odotettu tulos |
|:-:|:-:|:-:|
| 1. | Kirjaudutaan JAMK opiskelijatunnuksella järjestelmään. | Kirjautuminen oikeilla tunnuksilla onnistuu. |
| 2. | Ladataan Word-dokumentti järjestelmään. | Tiedoston lataus onnistuu. |
| 3. | Muutetaan järjestelmän aikaa päivällä. | Järjestelmän aika muuttuu. |
| 4. | Painetaan tallenna. | Tiedosto tallentuu ja siihen jäävät oikea aikaleima. |
| 5. | Toistetaan kohdat 2-4 vähintään 3 kertaa. | Järjestelmässä vähintään 3 dokumenttia eri aikaleimalla. |

  
### Huomioitava testin aikana

 *Huomio*. Aikaleimat tulee olla oikeita ja erillaisia jokaisen latauksen jälkeen.

### Testin lopputilanne

Järjestelmässä vähintään 3 dokumenttia eri aikaleimalla ja jokaisen voi valita luettavakseen.

### Testin tulos:

* PASS: Tiedostot ovat tallentuneet oikein ja ne voidaan avata.
* FAIL: Tiedostot eivät tallentuneet oikein tai niitä ei voi avata.