### Testitapaus ID  : TCID0003

  * Testitapauksen suunnittelija: Niki Liuhanen, Aaro Lyytinen ja Santtu Boman
  * Testitapauksen hyväksyjä: Niki Liuhanen, Aaro Lyytinen ja Santtu Boman
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 1.1 - 22.03.2016 - Tarhytti - pohjaan tehty kosmeettisia muutoksia
* versio 1.0 - 24.12.2015 - Tarhytti - testitapaus hyväksytty
* versio 0.1 - 24.03.2016 - ArpeMan - testitapaus luotu

### Testin kuvaus

Tarkistetaan ohjelman kirjautumista käyttäjälle, jolla on ennestään jo tili olemassa.  
Tarkista, että kirjutuminen saa kestää 4 sekunttia kun palvelun kuormitus on alle 80%
Tarkista, että käyttäjä pystyy kirjautumaan palvelimelle ilman häiriöitä.

### Testin tavoite

Tarkistetaan, että palvelun kuormitusaste ei vaikuta liiaksi kirjautumiseen palvelimelle. Kirjautuminen testataan palvelun ollessa eri kuormitusasteilla. Mittaus tehdään käyttäjärajapinnasta.

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan sovelluksen käynnistys saa kestää normaalisti korkeintaan (5) sekuntia   
  * Käyttötapaus: [UC00003]()
  * Ominaisuus: [KIRJAUTUMINEN, olemassa oleva tili]()

### Alkutilanne (Pre-state): 

esim: Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, sovellus asennettu, rekisteröinti tehty, ajanmittaus mahdollista

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa sovelluksen käynnistymiseen kuluva aika  
 3. Tarkista, että palvelin reagoi kirjautumiseen  
 4. Sulje sovellus  


### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Käynnistyksen aikana näyttö ei välky
 * *Huomioi:* esim. Kirjautuminen palvelimelle =< 4 sekunttia
 * *Huomioi:* esim. Sovelluksen kirjaudutaan palvelimelle teksti ilmestyy ruudulle (alle 1s)
 * *Huomioi:* esim. Sovellus ei vaikuta muihin tärkeiden ohjelmien toimintaan 

### Testin lopputilanne (End-State)

esim.
 - Jokainen kirjautuminen onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 4 sekuntia  
FAIL Kirjaantumiseen kului aikaa  > 4 sekuntia