### Testitapaus ID : TCID0005

* Testitapauksen suunnittelija: Niki Liuhanen, Aaro Lyytinen ja Santtu Boman
* Testitapauksen hyväksyjä: Niki Liuhanen, Aaro Lyytinen ja Santtu Boman
* Luontipvm : 31.03.2016

### Päivityshistoria

* versio 1.1 - 22.03.2016 - Tarhytti - pohjaan tehty kosmeettisia muutoksia
* versio 1.0 - 24.12.2015 - Tarhytti - testitapaus hyväksytty
* versio 0.1 - 31.03.2016 - ArpeMan - testitapaus luotu

### Testin kuvaus

Tarkistetaan videopuhelun soittamisen toimivuus. Testataan, että soitto kulkee palvelimien läpi sovittujen aikarajojen sisällä, sekä muodostaa vakaan yhteyden PetCapsulen ja pääkäyttäjän välille.

### Testin tavoite:

Tarkistetaan että kaikki toimii oikein. Yhteys muodostuu korkeissakin ruuhka
Testataan, ettei latausvaihe aiheuta komplikaatiota muihin tärkeisiin sovelluksiin, joita samanaikaisesti käytetään.

* Vaatimus: REQID10204 Yhteys palvelimeen 10 sekunnissa kun internetkuorma < 80%
* Vaatimus: REQID10204 Yhteys palvelimeen alle 20 sekunnissa kun prosessorin kuorma > 80%
* Vaatimus: REQID10204 Kuva näkyy sovelluksessa oikein ja yhteys on vakaa.
* Käyttötapaus: UC00005
* Ominaisuus: Videonpuhelun soittaminen sovelluksen avulla.

### Alkutilanne (Pre-state):

*Sovellus asennettuna ja kirjauduttu palvelimelle. Käynnistetään sovellus ja ruvetaan testaamaan soittamista PetCapsulen videopuheluun..  

### Testiaskeleet (Test Steps)

*Toista palvelimen vastaus palvelun kuormitusasteilla 30%, 50%, 80% ja 90%

Aseta palvelun kuormitus
Mittaa yhteyden muodostukseen kuluva aika
Tarkista kuvanlaatu, värit, kontrastit ja valaisuus.
Sulje videopuhelu

### Huomioitava testin aikana

* Huomioi: Käynnistyksen aikana näyttö ei välky
* Huomioi: Näytön kirkkaus on säädetty vähintään yli 60%
* Huomioi: Sovellus ei vaikuta muihin tärkeiden ohjelmien toimintaan


### Testin lopputilanne (End-State)

*Jokainen latautuminen onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS Palvelimeen saatu yhteys =< 10 sekuntia
* PASS Videonkuva näkyy oikein (värit, tekstit ja sijoitus)
* FAIL Palvelimeen saatu yhteys > 11 sekuntia
* PASS Videonkuva näkyy väärin (värit, tekstit ja sijoitus)