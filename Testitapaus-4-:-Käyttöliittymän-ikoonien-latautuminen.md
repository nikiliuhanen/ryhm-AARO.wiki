Testitapaus 4 : Käyttöliittymän ikoonien latautuminen
Aggoh edited this page 17 minutes ago · 2 revisions
Pages 7

   
    Testitapaus 4 : Käyttöliittymän ikoonien latautuminen
    Vaatimusmäärittely

Add a custom sidebar
Clone this wiki locally
Testitapaus ID : TCID0003

    Testitapauksen suunnittelija: Niki Liuhanen, Aaro Lyytinen ja Santtu Boman
    Testitapauksen hyväksyjä: Niki Liuhanen, Aaro Lyytinen ja Santtu Boman
    Luontipvm : 31.03.2016

Päivityshistoria

    versio 1.1 - 22.03.2016 - Tarhytti - pohjaan tehty kosmeettisia muutoksia
    versio 1.0 - 24.12.2015 - Tarhytti - testitapaus hyväksytty
    versio 0.1 - 24.03.2016 - ArpeMan - testitapaus luotu

Testin kuvaus

Tarkistetaan sovelluksen ikonien toimivuus, että kun sovellus avataan aukeaa käyttöliittymän "painikkeet" oikein laitteen näytölle.
Tarkistetaan ikonien oikea määrä, kuvat ovat oikeat, värit eivät vääristy sekä teksti on selkolukuinen.

Testin tavoite:

Tarkistetaan että kaikki toimii oikein. Ikonit ovat oikean kokoiset, väriset ja selkeä tekstiset. Testataan, ettei ikonien latautumisessa kestä yli 1 sekunttia, kun suormittimen kuorma on alle 80% tai yli 3 sekunttia suorittimen kuorman ollessa yli 80% 
Testataan, ettei latausvaihe aiheuta komplikaatiota muihin tärkeisiin sovelluksiin, joita samanaikaisesti käytetään.

    Vaatimus: REQID10204 Ikoonit latautuu alle 1 sekunnissa kun prosessorin kuorma < 80%
    Vaatimus: REQID10204 Ikoonit latautuu alle 3 sekunnissa kun prosessorin kuorma > 80%
    Vaatimus: REQID10204 Ikoonit latautuu oikeissa väreissä ja teksteissä oikeisiin kohtiin.
    Käyttötapaus: UC00004
    Ominaisuus: Käyttöliittymän ikoonien latautuminen

Alkutilanne (Pre-state):

Sovellus asennettuna. Käynnistetään sovellus ja aletaan kirjata vaiheita ylös.  

Testiaskeleet (Test Steps)

Toista latausajat ikoonille palvelun kuormitusasteilla 30%, 50%, 80% ja 90%

    Aseta palvelun kuormitus
    Mittaa sovelluksen käynnistymiseen kuluva aika
    Tarkista ikonien kuva, väri ja teksti.
    Sulje sovellus

Huomioitava testin aikana

esim

    Huomioi: Käynnistyksen aikana näyttö ei välky
    Huomioi: Näytön kirkkaus on säädetty vähintään yli 60%
    Huomioi: Sovellus ei vaikuta muihin tärkeiden ohjelmien toimintaan


Testin lopputilanne (End-State)

    Jokainen latautuminen onnistui

Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Latautumiseen kului aikaa =< 1 sekuntia
PASS Ikonit näkyvät oikein (värit, tekstit ja sijoitus)
FAIL Latautumiseen kului aikaa > 2 sekuntia
PASS Ikonit vääristyvät (värit, tekstit ja sijoitus)
