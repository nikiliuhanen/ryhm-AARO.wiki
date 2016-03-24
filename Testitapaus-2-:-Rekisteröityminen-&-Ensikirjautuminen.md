### Testitapaus ID  : TCID0002

  * Testitapauksen suunnittelija: Niki Liuhanen, Aaro Lyytinen ja Santtu Boman
  * Testitapauksen hyväksyjä: Niki Liuhanen, Aaro Lyytinen ja Santtu Boman
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 1.1 - 22.03.2016 - Tarhytti - pohjaan tehty kosmeettisia muutoksia
* versio 1.0 - 24.12.2015 - Tarhytti - testitapaus hyväksytty
* versio 0.1 - 24.03.2016 - Nikiman - testitapaus luotu

### Testin kuvaus

Tarkistetaan sovellukseen rekisteröityminen ja kirjautuminen.


### Testin tavoite
* Tarkistetaan, että sovellukseen pystytään rekisteröitymään moitteettomasti. Tämän jälkeen testataan rekisteröidäänkö juuri luotu tunnus tietokantaan niin, että käyttäjällä voidaan kirjautua heti (5s) tunnusten luomisen jälkeen.

### Linkit

Tunnuksen rekisteröinti sovelluksen tietokantaan saa kestää korkeintaan 5 sekuntia jonka jälkeen tunnuksella pitää pystyä kirjautumaan.
  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [UC0002]()
  * Ominaisuus: [REKISTERÖITYMINEN & KIRJAUTUMINEN]

### Alkutilanne (Pre-state): 
Avataan sovellus, siirrytään rekisteröityminen kohtaan.


### Testiaskeleet (Test Steps)

1. Käynnistetään sovellus
2. Siirrytään rekisteröityminen kohtaan
3. Täytetään tunnukselle tarvittavat tiedot
4. Tunnus rekisteröity
5. Suoritetaan ensikirjautuminen välittömästi tunnuksen luonnin jälkeen

### Huomioitava testin aikana

* Rekisteröityminen tarkistaa tiedot mahdollisiksi (esim syntymäaika)


### Testin lopputilanne (End-State)

- Rekisteröityminen onnistui
- Kirjautuminen aikamääreeseen (5s) mennessä onnistui

 

### Testin "tuomio"/tulos (Pass/Fail Criteria):
PASS Rekisteröinti onnistui
PASS Kirjautuminen aikamääreeseen mennessä (5 sekuntia) onnistui