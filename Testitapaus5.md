### Testitapaus ID  : TCID0005

  * Testitapauksen suunnittelija: K5693
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 03.04.2017

### Päivityshistoria

* versio 0.1 - 03.04.2017 - K5693 - testitapauksen luonti

### Testitapauksen kuvaus

Tarkistetaan, että kertakirjautumislinkit toimivat.

### Lähde testille

Testi on suunniteltu käyttötapauksen [UseCase2](UseCase2) ja vaatimuksen [NONREQ003](https://github.com/K5693/TTos100-Reppu/wiki/Vaatimusmaarittely#yleiset-ei-toiminnalliset-vaatimukset) pohjalta.

### Alkutilanne: 
  
Opinnäytetyö on valmis arvioitavaksi tilassa, järjestelmä on luonut kertakirjautumislinkin ja lähettänyt sen toimeksiantajalle.

### Testiaskeleet:
  
| Askel | Toiminta | Odotettu tulos |
|:-:|:-:|:-:|
| 1. | Kirjaudutaan järjestelmään kertakirjautumislinkillä. | Kirjautuminen linkillä onnistuu. |
| 2. | Avataan opinnäytetyötiedosto. | Opinnäytetyön viimeisin versio on luettavissa. |
| 3. | Painetaan linkkiä arviointiin. | Arviointi ikkuna aukeaa. |
| 4. | Painetaan Kirjaudu ulos näppäintä. | Järjestelmä kirjaa käyttäjän ulos ja palautuu kirjautumisnäkymään. |
  
### Huomioitava testin aikana

 *Huomio*. Kertakirjautumislinkin varmennus ei saa kestää yli 5 sekuntia.

### Testin lopputilanne

Järjestelmä on kirjaumisnäkymässä.

### Testin tulos:

* PASS: Kirjautuminen onnistui, oikea opinnäytetyö luettavissa, arviointi linkki toimii ja kirjautuminen ulos onnistuu.
* FAIL: Kirjautuminen ei onnistu tai oikea opinnäytetyö ei ole luettavissa tai arviointi linkki ei toimi tai kirjautuminen ulos ei onnistu.