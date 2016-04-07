# Ominaisuus 3: Videopuhelun käyttö

* Ominaisuuden vastuuhenkilö: Aaro Lyytinen
* Status (Ehdotus/Hyväksytty/Hylätty)

### Kuvaus

Videopuhelu-palvelun käyttöönotto sovelluksessa, Videopuhelun soittaminen. Videopuhelun ominaisuuksien käyttö.
Asiakkaan pitää aktivoida videopuhelu-ominaisuus palvelussa. Tätä varten asiakas on luonut käyttäjän [Palvelun käyttöönotossa] (https://github.com/nikiliuhanen/ryhm-AARO/wiki/Ominaisuus-1-:-K%C3%A4ytt%C3%B6%C3%B6notto)
### Käyttötapaukset (Use Cases)

* [Use Case 1](https://github.com/nikiliuhanen/ryhm-AARO/wiki/K%C3%A4ytt%C3%B6tapaus-3-Videopuhelun-k%C3%A4ytt%C3%B6%C3%B6notto)
* [Use Case 2](https://github.com/nikiliuhanen/ryhm-AARO/wiki/K%C3%A4ytt%C3%B6tapaus-3.1-Videopuhelun-k%C3%A4ytt%C3%B6)
* [Use Case 3](https://github.com/nikiliuhanen/ryhm-AARO/wiki/K%C3%A4ytt%C3%B6tapaus-3.2-Videopuhelun-ongelmatilaanteet)

### Alustavat käyttäjätarinat (User Storys)
* "Asiakkaana Haluan helpon tavan nähdä ja interaktivoida lemmikkini kanssa!"
* "Käyttäjänä arvostan nopeaa rekisteröitymistä ja kirjautumisen täytyy olla helppoa"
* "Helpdeskin pitää olla nopeasti tavoitettavissa ja sen pitää pystyä ohjeistamaan tietämätöntäkin käyttäjää"
* "Virkani puolesta arvostan yksityisyyttäni ja toivon vakaata salattua yhteyttä."

### Käyttöliittymänäkymä/mock

* [Käyttöliittymä](https://ninjamock.com/s/V1J4S)

![asd](http://imgur.com/Sjbuukc)

### Ominaisuuteen liittyvät toiminnalliset vaatimukset
*
* Käyttäjä pystyy käynnistämään videopuhelu-yhteyden omaan lemmikkiinsä,
  kun on kirjautunut omilla tunnuksilla sovellukseen. [Käyttöönotto](https://github.com/nikiliuhanen/ryhm-AARO/wiki/Ominaisuus-1-:-K%C3%A4ytt%C3%B6%C3%B6notto)
* Käyttäjä näkee jatkuvasti ruudulla videopuhelu kuvaa.
* Käyttäjä voi leikittää lemmikkiiän videopuhelun aktivoi laser toiminnolla.
* Kuvan kirkkautta voi säätäää.
* Äänenvoimakkuutta voi säätää.
* Käyttäjä voi napata videopuhelusta kuvakaappauksia.
* Käyttäjä voi tilata lemmikilleen lisää ruokaa
* Kuvan voi laittaa fullscreen-modeen.




### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset
* Videopuhelun yhteyden muodostamisessa saa mennä korkeintaan 15s. 
Sen jälkeen aikakatko ja kerrotaan käyttäjälle että "yhteyttä ei voitu muodostaa.
 Haluatko kokeilla uudelleen?"
* Ruoka-tilauksen saapumisesta ilmoitus käyttäjälle
* Ilmoitus käyttäjälle liiketunnistimen avulla,
 kun lemmikki on muutaman tunnin nukkumisen jälkeen herännyt ja liikkuu.



### Ominaisuuteen liittyvät rajaukset
* Vaatii kirjautumisen sovellukseen omilla tunnuksilla.
* Videopuhelu vaatii vakaan nettiyhteyden.
* Yhteyden katketessa ilmoitetaan yhteyden katkeamisen syy käyttäjälle.
* Ruokaa ei voi tilata kuin kuuden tunnin välein.



### Testauksessa huomioitavaa:
* [Videopuhelun soittaminen](https://github.com/nikiliuhanen/ryhm-AARO/wiki/Testitapaus-5-:-Videopuhelun-soittaminen)
* [Sovelluksen käyttöönotto](https://github.com/nikiliuhanen/ryhm-AARO/wiki/Testitapaus-1-:-Sovelluksen-k%C3%A4ynnistys)



### Status/Aikataulu/Roadmap

| Status | |
|:----:|:----:|
| Hyväksytty/ Hylätty | - |