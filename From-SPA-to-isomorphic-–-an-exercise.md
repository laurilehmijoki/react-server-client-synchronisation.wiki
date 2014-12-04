## Goal

Use the same file to describe both the initial server response and the application logic on the client.

## Start

    git clone --branch spa https://github.com/laurilehmijoki/react-server-client-synchronisation.git
    cd react-server-client-synchronisation

## Tips

* On *server.js*, `require` *PictureApp.js*.
* Build the server-side response with [React.renderToString](http://facebook.github.io/react/docs/top-level-api.html#react.rendertostring).
* Define `initialModel` on the server. It should contain an array with name `pictures` and a string named `query`.
* Pass `initialModel` as a [React property](http://facebook.github.io/react/docs/tutorial.html#component-properties) to the `PictureApp` component.
* Use `initialModel` to define the [initial state](http://facebook.github.io/react/docs/component-specs.html#getinitialstate) of the `PictureApp` component.
* Define the complete HTML document in the `PictureApp` component.