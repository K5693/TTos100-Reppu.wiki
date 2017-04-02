## AIHE-EHDOTUKSEN JÄTTÄMINEN

Yleiskuvaus	
Opiskelija jättää aihe-ehdotuksen hyväksyttäväksi ja aloittaa opinnäytetyöprosessin.

## Kuva

![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/Actor%20ja%20case.png)




###Laatija	K5693

  * Päiväys / Versio	2.4.2017 v1.0
  * Prosessi	Opinnäytetyöprosessi
	
### Käyttäjäroolit

  * rooli 1	Opiskelija	        Luku- ja kirjoitusoikeudet
  * rooli 2	Koulutusvastaava	Luku- ja kirjoitusoikeudet

### Esitiedot/ehdot	
 	
  * Opiskelija on kirjautunut järjestelmään omalla opiskelijatunnuksillaan. Järjestelmä on hakenut oppilaan tiedot 
    opiskelijarekisteristä.

### Käyttötapauksen kuvaus

  * 1	Opiskelija syöttää ja tallentaa aihe-ehdotuksensa järjestelmään.
  * 2   Opiskelija syöttää toimeksiantajan tiedot järjestelmään.
  * 3	Järjestelmä tarkistaa osoitetietojen oikeellisuuden (muodollinen tarkistus) (P1).
  * 4	Järjestelmä tallentaa toimeksiantajan tiedot tietokantaan ja ilmoittaa käyttäjälle tietojen 
        tallennuksen onnistumisesta.
  * 5	Järjestelmä ilmoittaa opiskelijatunnuksen takaa löytyvälle koulutusvastaavalle uudesta aihe-ehdotuksesta.

### Poikkeukset
 
   * P1  Järjestelmä ilmoittaa käyttäjälle, jos postinumero on väärin.
	
### Lopputulos	

Aihe-ehdotus ja siihen liittyvät tiedot ovat tallennettu tietokantaan. Oikealle koulutusvastaavalle on lähtenyt ilmoitus järjestelmään jätetystä aihe-ehdotuksesta.

### Muut vaatimukset

V1 Opiskelijatietojen haku opiskelijarekisteristä ei saa kestää yli 10sek.
V2 Postinumeron tarkistus ei saa kestää yli 3sek.

### Käyttötiheys

Aihe-ehdotuksia tehdään n.200/kk.

### Muuta

# Lähde

Tämä wiki-dokumentin runko pohjautuu [Julkisenhallinnon suosituksiin](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173)

Kiitokset alkuperäisen tekijöille!