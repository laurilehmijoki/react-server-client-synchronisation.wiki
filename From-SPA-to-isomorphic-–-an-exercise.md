## Goal

Use the same file to describe both the initial server response and the application logic on the client.

## Start

    git clone --branch spa https://github.com/laurilehmijoki/react-server-client-synchronisation.git
    cd react-server-client-synchronisation

## Tips

Start from the assumption that the `PictureApp` component will receive an `initialModel` as a [React property](http://facebook.github.io/react/docs/tutorial.html#component-properties). 

Next, use the `initialModel` property to describe the [initial state](http://facebook.github.io/react/docs/component-specs.html#getinitialstate) of the `PictureApp` component.

Then refactor `PictureApp` such that it will describe the whole HTML document.

Finally, in `server.js`, use [React.renderToString](http://facebook.github.io/react/docs/top-level-api.html#react.rendertostring) to serve the string presentation of the initial state.