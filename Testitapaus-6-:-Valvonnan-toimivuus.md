### Testitapaus ID  : TCID0006

  * Testitapauksen suunnittelija: Niki Liuhanen, Aaro Lyytinen ja Santtu Boman
  * Testitapauksen hyväksyjä: Niki Liuhanen, Aaro Lyytinen ja Santtu Boman
  * Luontipvm : 7.04.2016

### Testin kuvaus

Tarkistetaan valvonnan kameroiden, ruokinta-palvelun ja muiden ominaisuuksien toimivuus.

### Testin tavoite
* Tarkistetaan että valvonnan ominaisuudet (ruokinta,kamerat,käyttö vakaus) toimii hyvin ja moitteettomasti jokaisella käyttöjärjestelmällä.

### Linkit

* [Ominaisuus](https://github.com/nikiliuhanen/ryhm-AARO/wiki/Ominaisuudet-4:--Videovalvonta)
* [Käyttötapaus] (https://github.com/nikiliuhanen/ryhm-AARO/wiki/K%C3%A4ytt%C3%B6tapaus-2-:-Valvonta)


### Alkutilanne (Pre-state): 
Avataan sovellus, siirrytään valvonta ominaisuuteen.


### Testiaskeleet (Test Steps)

1. Käynnistetään sovellus
2. Siirrytään kirjautumiseen
3. Avataan valvonta ominaisuus
4. Tarkistetaan kameroiden toiminta ja liikkuvuus
5. Tarkistetaan saadaanko yhteyttä ruokinta palveluun
6. Kokeillaan käyttöliittymän vakautta rasituksella
7. Lopetetaan testi

### Huomioitava testin aikana

* Kamerat toimivat hyvin esim. kuva ei välky ja eikä kuva jumita
* Muistin ja prosessorinkäyttö on alle 60%
* Huonolla nettiyhteydellä kameranlaatu heikentyy

### Testin lopputilanne (End-State)

* Kameroiden liikkuvuus toimi moitteetta
* Ruokinta-palveluun saatiin hyvin yhteys.

### Testin "tuomio"/tulos (Pass/Fail Criteria):
PASS Kamerat ja niiden liikkuvuus toimii
PASS Ruokinta-palvelu toimii
PASS Käyttöliittymä vakaa