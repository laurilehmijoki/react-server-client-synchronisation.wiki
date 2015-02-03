# React-tutoriaali

**Tavoitteet**

1. ohjelmoija oppii Reactin perusteet
2. ohjelmoija osaa rakentaa nopeasti latautuvia verkkopalveluja Reactilla

## Tutoriaali: rakenna kuvahakukone

Tehtävä: Krisse Käyttäjä pyytää sinulta verkkopalvelua, jonka avulla voi hakea kuvia internetistä. Krisse toivoo, että hakukoneessa olisi seuraavat ominaisuudet:

1. hakukoneessa on tekstikenttä, johon käyttäjä voi kirjoittaa
2. hakukone näyttää käyttäjälle joukon kuvia, jotka vastaavat tekstikentässä olevaa syötettä
3. hakukone on toimii nopeasti hitailla mobiiliyhteyksillä

Selvä homma, let's do this!!

### Ennen toteutusta: alusta koodiprojekti

Aloita hakemalla projektipohja:

    git clone --branch react-tutorial git@github.com:laurilehmijoki/react-server-client-synchronisation.git react-tutorial

Koodipohja sisältää työkaluja, joiden avulla pääset nopeasti vauhtiin.

Seuraavaksi käynnistä Node.js-palvelin:

    cd react-tutorial
    npm start

Lopuksi avaa `react-tutorial`-hakemisto suosikkieditorissasi. Nyt voimme aloittaa itse toteutuksen.

### Toteutusvaihe 1 – tekstikenttä

Avaa tiedosto `PictureApp.js` ja lisää sinne uusi React-komponentti:

```js
var React = require('react')

var PictureApp = React.createClass({
  render: function() {
    return (
      <input type="text" placeholder="Hae kuvia internetistä"/>
    )
  }
})

module.exports = PictureApp
```

Kun tallennat tiedoston, ilmestyy konsoliin uusi rivi:

    1559059 bytes written to assets/bundle.js (0.37 seconds)

Yllä olevan rivin tuotti watchify. Watchify on Browserify-paketointiohjelman automaattinen käännöstyökalu. Tiedosto `bundle.js` puolestaan sisältää koko `PictureApp.js`-sovelluksemme. Emme kuitenkaan vielä pysty toimittamaan sitä käyttäjälle, sillä sovelluksemme osoitteessa <http://localhost:3000> sisältää pelkän tyhjän sivun.

Seuraavaksi korvaamme tyhjän sivun `bundle.js`-sovelluksellamme.