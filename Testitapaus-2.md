### Testitapaus ID  : TCID0002

  * Testitapauksen suunnittelija: Niki Liuhanen, Aaro Lyytinen ja Santtu Boman
  * Testitapauksen hyväksyjä: Niki Liuhanen, Aaro Lyytinen ja Santtu Boman
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 1.1 - 22.03.2016 - Tarhytti - pohjaan tehty kosmeettisia muutoksia
* versio 1.0 - 24.12.2015 - Tarhytti - testitapaus hyväksytty
* versio 0.1 - 24.03.2016 - ArpeMan - testitapaus luotu

### Testin kuvaus

Tarkistetaan ohjelman käyttöönotto.  
Tarkista, että sovellus aukeaa moitteettomasti alle 5 sekunnissa kun palvelun kuormitus on alle 80%
Tarkista, että toiset ohjelmat eivät vaikutu sovelluksen käynnistyessä.

### Testin tavoite

Tarkistetaan, että palvelun kuormitusaste ei vaikuta liiaksi sovelluksen aukeamiseen. Sovelluksen käynnistyminen testataan palvelun ollessa eri kuormitusasteilla. Mittaus tehdään käyttäjärajapinnasta.

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan sovelluksen käynnistys saa kestää normaalisti korkeintaan (5) sekuntia   
  * Käyttötapaus: [UC00001]()
  * Ominaisuus: [KÄYTTÖÖNOTTO]()

### Alkutilanne (Pre-state): 

esim: Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, sovellus asennettu, ajanmittaus mahdollista

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa sovelluksen käynnistymiseen kuluva aika
 3. Sulje sovellus

### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Käynnistyksen aikana näyttö ei välky
 * *Huomioi:* esim. Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat.
 * *Huomioi:* esim. Sovelluksen logo ilmestyy näytölle välittömästi (alle 1s)
 * *Huomioi:* esim. Sovellus ei vaikuta muihin tärkeiden ohjelmien toimintaan 

### Testin lopputilanne (End-State)

esim.
 - Jokainen käynnistys onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 5 sekuntia
FAIL Kirjaantumiseen kului aikaa  > 5 sekuntia