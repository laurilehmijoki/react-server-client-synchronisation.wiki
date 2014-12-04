## Goal

Use the same file to describe both the initial server response and the application logic on the client.

## Start

    git clone --branch spa https://github.com/laurilehmijoki/react-server-client-synchronisation.git
    cd react-server-client-synchronisation

## Tips

Start from the assumption that the `PictureApp` has a [React property](http://facebook.github.io/react/docs/tutorial.html#component-properties) called `initialModel`. 

Next, use the `initialModel` property to describe the [initial state](http://facebook.github.io/react/docs/component-specs.html#getinitialstate) of `PictureApp`.

Then refactor `PictureApp` such that it will describe the whole HTML document.

We define the initial state on the server. Expose that state the client like so:

```html
<script dangerouslySetInnerHTML={{__html:
  "window.INITIAL_MODEL = " + JSON.stringify(this.props.initialModel)}} />
```

When executing *PictureApp.js* on the browser, pass `window.INITIAL_MODEL` to the `PictureApp` component.

Finally, in `server.js`, use [React.renderToString](http://facebook.github.io/react/docs/top-level-api.html#react.rendertostring) to serve the string presentation of the initial state.