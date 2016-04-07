# Ominaisuus 1: Käyttöönotto

* Ominaisuuden vastuuhenkilö: Aaro Lyytinen
* Status (Ehdotus/Hyväksytty/Hylätty)

### Kuvaus

Sovelluksen käyttöön otto ja rekistöröityminen. Pääkäyttäjä on ostanut laitteen ja ottaa sen itse käyttöön. Käyttäjällä käytettävissa älypuhelin, joka tukee android- tai IOS-käyttölittymää, tai tietokone(Windows tai Linux)

### Käyttötapaukset (Use Cases)

* [User case 1 ](https://github.com/nikiliuhanen/ryhm-AARO/wiki/K%C3%A4ytt%C3%B6tapaus-1)  
* [User case 2 ](https://github.com/nikiliuhanen/ryhm-AARO/wiki/K%C3%A4ytt%C3%B6tapaus-1.2-%28help-desk%29)
* [User case 3 ](https://github.com/nikiliuhanen/ryhm-AARO/wiki/K%C3%A4ytt%C3%B6tapaus-1.2-%28Kotiasennus%29)


### Alustavat käyttäjätarinat (User Storys)  

* "Asiakkaana, Haluan käyttöönoton olevan helppoa koska aika on rahaa".
* "Käyttäjänä arvostan toimivuutta usean laitteen kesken".
* "Ympäristöhippinä arvostan, että laskutus voidaan liittää samaan kuin matkapuhelinoperaattorillani"
* "Vikatilanteissa haluan, että tekninen tuli pääsee laitteeseeni käsiksi, näin palvelu nopeutuu"
* "Ohjelmoijana ymmärrän että tuote on valmis vasta, kun ymmärrän ettei se ole valmis koskaan"

### Käyttöliittymänäkymä/mock

* [Käyttöliittymä](https://ninjamock.com/s/GK11S)

### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Käyttäjä näkee jatkuvasti ruudulla PetCapsule logon heti sovelluksen ikonia painettaessa
* Ensi avauksella sovellus aukeaa "kirjaudu sisään" ruutuun.
* Käyttäjän mahdollista valita automaattinen sisään kirjautuminen
* Salasana on mahdollista tilata uudestaan, tilin luonnissa käytettyyn sähköpostiin
* Sovellus jää taustalle pyörimään, jos sitä ei suljeta asetuksista
* Sovelluksessa helposti saatavilla, mistä tukea löytyy jos ongelmia ilmestyy
* Toiminto on vakaa eli varmatoiminen
* Asentaminen kaikille käyttöjärjestelmille helposti
* Asentaminen kaikille käyttöjärjestelmille samalla tavalla
* Käyttäjällä tulee olla laite, joka on yhteensopiva PetCapsulen kanssa
* Jälleenmyyjille painotetaan käyttöönoton tärkeyttä

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Uuden salasanan generointi saa kestää < 30s
* Automaattinen kirjautuminen tekee tekstitiedoston asiakkaan laitteeseen, joka muistaa salanan ja käyttäjä tilin
* Taustalle jätetty ohjelma saa käyttää laitteen muistikapasiteettia maximissaan 2%
* Uudelleen asennus mahdollisten virheiden takia oltava helppo käyttäjälle
* Päivityksistä ilmoitukset heti käyttäjille
* Päivitysilmoituksen mahdollista poistaa asetuksista
* Automaattinen kirjautuminen mahdollista poistaa asetuksista
* Automaattinen kirjautuminen mahdoollista laittaa uudestaan päälle asetuksista

### Ominaisuuteen liittyvät rajaukset

* Salasanassa on oltava vähintään yksi isokirjain ja yksi erikoismerkki
* Salasana ei kuitenkaan saa alkaa erikoismerkillä
* Virheellisestä salasanasta selvä ilmoitus käyttäjälle, miksi ei kelpaa/mitä puuttuu
* Palvelimen kaatuessa, ilmoitus käyttäjälle kirjautumisvaiheen epäonnistuessa
* Kirjautumiseen tarvitaan toimiva sähköpostiosoite
* Käyttäjän on hyväksyttävä "ehdot" ennen käyttöä
* Sovellus suositeltu käytettäväksi 7-vuotiaista ylöspäin

### Testauksessa huomioitavaa:
* [Testitapaus 1 : Käyttöönotto](https://github.com/nikiliuhanen/ryhm-AARO/wiki/Testitapaus-1-:-Sovelluksen-k%C3%A4ynnistys)  
* [Testitapaus 2 : Rekisteröinti ](https://github.com/nikiliuhanen/ryhm-AARO/wiki/Testitapaus-2-:-Rekister%C3%B6ityminen-&-Ensikirjautuminen)

* Käyttäjäpalaute on otettava huomioon mahdollisimman aikaisessa vaiheessa




### Status/Aikataulu/Roadmap

| Status | |
|:----:|:----:|
| Hyväksytty/ Hylätty | - |
