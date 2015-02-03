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

    git clone --branch react-tutorial-starting-point git@github.com:laurilehmijoki/react-server-client-synchronisation.git react-tutorial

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

Tiedostossa `server.js` on seuraava kohta:

```js
app.get('/', function(req, res, next) {
  res.send('Ok')
})
```

Yllä oleva koodi määrittelee HTTP-vastauksen hakukoneemme etusivulle. Nyt se palauttaa selaimelle tyhjän sivun. Korvaa se seuraavalla koodilla:

```js
app.get('/', function(req, res, next) {
  res.send('\
    <html>\
      <head>\
        <title>Search pictures</title>\
        <script async="true" src="/bundle.js"></script>\
        <link href="/style.css" rel="stylesheet"/>\
      </head>\
      <body id="app"></body>\
    </html>\
  ')
})
```

Nyt selain lataa luomamme `bundle.js`-tiedoston sekä yksinkertaisen CSS-tiedoston `style.css`. Jos nyt avaat sivun <http://localhost:3000> et kuitenkaan näe ruudulla mitään. Tämä johtuu siitä, että emme ole käynnistäneet `bundle.js`-tiedostossa asuvaa `PictureApp`-sovellustamme. Korjaa asia lisäämällä seuraava koodirivi tiedostoon `PictureApp.js`:

```js
window.onload = function() {
  React.render(<PictureApp/>, document.getElementById('app'))
}
```

Nyt sivu <http://localhost:3000> sisältää tyhjän hakukentän. Ensimmäinen vaiheemme on valmis!

### Toteutusvaihe 2 – näytä kuvia käyttäjälle

Seuraavaksi toteutamme itse kuvahaun. Laajennamme `PictureApp`-sovellustamme seuraavasti: kun käyttäjä syöttää tekstin ja painaa rivinvaihtonäppäintä, haemme Googlelta listan kuvia. Sitten näytämme kuvat käyttäjälle.

Aloita laajentaminen määrittelemällä `getInitialState`-funktio:

```js
var PictureApp = React.createClass({
  getInitialState: function() {
    return {
      pictureUrls: []
    }
  },
  // muuta koodia...
})
```

Yllä määrittelemme alkutilan sovelluksellemme. Määritelmämme mukaan sovelluksella on `pictureUrls`-tila, joka on aluksi `[]` eli tyhjä. 

Seuraavaksi laajenna `render`-funktiota siten, että se sisältää `<form>`-elementin ja kuvien esityslogiikan:

```js
var PictureApp = React.createClass({
  // muuta koodia...
  render: function() {
    return (
      <form>
        <input ref="searchInput" type="text" placeholder="Hae kuvia internetistä"/>
        {
          this.state.pictureUrls.map((pictureUrl, key) =>
            <div key={key} className="result">
              <img src={pictureUrl}/>
            </div>
          )
        }
      </form>
    )
  }
})
```

`<form>`-elementti on kätevä, koska sen avulla voimme helposti määritellä kuuntelijan rivinvaihtopainallusta varten. Määrittele rivinvaihtokuuntelija näin:

Ensimmäiseksi muuta rivi `<form>` riviksi `<form onSubmit={this.searchPictures}>`. 

```js
var PictureApp = React.createClass({
  render: function() {
    return (
      <form onSubmit={this.searchPictures}>  
  // muuta koodia...
})
```

Seuraavaksi määrittele `searchPictures`-metodi:

```js
var PictureApp = React.createClass({
  // muuta koodia...
  searchPictures: function(event) {
    event.preventDefault()   
  },
  // muuta koodia...
})
```

Kutsu `event.preventDefault()` estää selainta tekemästä oletustoimintoa. Oletustoiminto on form+submit-tapauksessa selaimen ohjaaminen HTTP-resurssiin `POST`. Koska kirjoitamme dynaamista hakukonesovellusta, emme halua tällaista HTTP POST -ohjausta.

Olemme jo pitkällä. Ainoastaan kuvien hakeminen palvelimelta puuttuu. Toteuta haku laajentamalla äsken lisäämääsi `searchPictures`-metodia:

```js
var PictureApp = React.createClass({
  // muuta koodia...
  searchPictures: function(event) {
    event.preventDefault()
    var $ = require('jquery')
    $.getJSON('/api/pictures?q=' + this.refs.searchInput.getDOMNode().value).done(
      function(searchResults) {
        this.setState({
          pictureUrls: searchResults.responseData.results.map((result) => result.tbUrl)
        })
      }.bind(this)
    )
  },
  // muuta koodia...
})
```

Tallenna tiedosto ja navigoi osoitteeseen <http://localhost:3000>. Voit etsiä kuvia!

### Toteutusvaihe 3 – nopeuta sivulatauksia

Toimeksiantajallamme Krisse Käyttäjällä oli vielä yksi toive: nopeat sivulataukset mobiililaitteilla. Täytämme Krissen toiveen siten, että rakennamme hakutulos-HTML:n palvelimella. Tällöin Krisse voi jakaa SOMEssa linkin <http://krissen-kuvahaku.net/?q=kissa>. Kun Krissen kaveri klikkaa linkkiä, hänen selaimessaan näkyy hakutuloskuvia jo ennen kuin selain on ladannut `bundle.js`-tiedostoa. Hitailla mobiilityhteyksillä tämä parantaa Krissen kaverien käyttäjäkokemusta merkittävästi.

Vain toteutus puuttuu! Tehdään se.

Aloita olettamalla, että `PictureApp`-komponentti saa `initialModel`-nimisen React-propertyn:

```js
var PictureApp = React.createClass({
  getInitialState: function() {
    return {
      pictureUrls: this.props.initialModel.pictureUrls,
      initialSearchQuery: this.props.initialModel.searchQuery
    }
  },
  // muuta koodia...
})
```

Yllä luomme käsitteen `initialModel`, jolla kuvaamme sovelluksen ensimmäistä tilaa.

Muuta `render`-funktiota siten, että se näyttää alkutilan hakusyötteen:

```js
<input ref="searchInput" type="text" placeholder="Hae kuvia internetistä"/>
  |
  v
<input defaultValue={this.state.initialSearchQuery} ref="searchInput" type="text" placeholder="Hae kuvia internetistä"/>
```

Seuraavaksi laajennamme `PictureApp`-sovellusta siten, että voimme käyttää sitä myös Node.js-palvelimellamme.

Ensimmäisenä, määrittele koko HTML-dokumentti `PictureApp`-komponentissa:

```js
var PictureApp = React.createClass({
  // muuta koodia...
  render: function() {
    return (
      <html>
        <head>
          <title>Search pictures</title>
          <script async="true" src="/bundle.js"/>
          <script dangerouslySetInnerHTML={{__html:
            "window.INITIAL_MODEL = " + JSON.stringify(this.props.initialModel)}} />
          <link href="/style.css" rel="stylesheet"/>
        </head>
        <body>
          <form onSubmit={this.searchPictures}>
            <input defaultValue={this.state.initialSearchQuery} ref="searchInput" type="text" placeholder="Hae kuvia internetistä"/>
            {
              this.state.pictureUrls.map((pictureUrl, key) =>
                <div key={key} className="result">
                  <img src={pictureUrl}/>
                </div>
              )
            }
          </form>
        </body>
      </html>
    )
  }
})
```

Toiseksi, rakenna `PictureApp`-tiedostoon tuki palvelinpään käytölle. Tee se korvaamalla koodi

```js
window.onload = function() {
  React.render(<PictureApp/>, document.getElementById('app'))
}
```

koodilla

```js
var inBrowser = typeof window != 'undefined'

if (inBrowser) {
  window.onload = function() {
    React.render(<PictureApp initialModel={window.INITIAL_MODEL}/>, document)
  }
}
```

Node.js-ympäristössä ei ole `window`-arvoa, sillä se on selaimen ominaisuus. Tästä syystä yllä oleva `if (inBrowser)`-ehto on välttämätön.

Lopuksi rakenna ensimmäinen hakutulossivu `server.js`-tiedostossa. Tee se korvaamalla kohta

```js
app.get('/', function(req, res, next) {
  // koodia...
})
```

koodilla

```js
var PictureApp = React.createFactory(require('../client/PictureApp.js'))

app.get('/', function(req, res, next) {
  var query = req.query.q
  function render(pictures) {
    var initialModel = {
      searchQuery: query,
      pictureUrls: pictures
    }
    res.send(React.renderToString(PictureApp({initialModel: initialModel})))
  }
  if (query) {
    request(picturesUrl(req.query.q), function(err, res, body) {
      var pictureUrls = JSON.parse(body).responseData.results.map(function(result) {
        return result.tbUrl
      })
      render(pictureUrls)
    })
  } else {
    render([])
  }
})
```

Yllä käytämme `React.renderToString`-funktiota, joka tekee HTML-merkkijonon `PictureApp`-sovelluksesta tilassa `initialModel`. Yllä olemme määritelleet arvon `initialModel` siten, että `searchQuery` saa arvon `q` URLista `http://localhost:3000/?q=HAKUSANA`. Arvo `pictureUrls` puolestaan määrittyy Google-kuvahakutuloksen perusteella.

Sovelluksemme on miltei valmis. Ennen kuin toimitamme sen Krisse Käyttäjälle, niin lisätään vielä koodi joka päivittää selaimen osoiteriviä käyttäjän syöttämän haun perusteella. Tee lisäys tiedostoon `PictureApp.js` näin:

```js
var PictureApp = React.createClass({
  // muuta koodia...
  searchPictures: function(event) {
    var query = this.refs.searchInput.getDOMNode().value
    history.replaceState(query, '', '/?q=' + query)
    // muuta koodia...
  },
})
```

Hyvä! Sovelluksemme on valmis ja pyörii osoitteessa <http://localhost:3000>.

Olemme kirjoittaneet Hakukoneen. Kerrataan vielä tekemämme hakukoneemme ominaisuudet:

1. hakukoneessa on tekstikenttä, johon käyttäjä voi kirjoittaa
2. hakukone näyttää käyttäjälle joukon kuvia, jotka vastaavat tekstikentässä olevaa syötettä
3. hakukone on toimii nopeasti hitailla mobiiliyhteyksillä