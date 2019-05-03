Unit testing the middleware requires a mock socket to be injected into the middleware and its initialized status to be toggled to true.


## Ensure your middleware is properly bundled

Your middleware export (bundle) should expose the following information at *minimum*

- The socket ID
- A reference to this library ( 'socket.io-middlware' )
- The initialized middleware from calling `socket.io-middlware.socketio(...arguments)`

Here's an example of a properly bundled middleware:

```js
import * as socketMiddleware from 'socket.io-middleware';
import stateEvents from './state/';
import clientEvents from './client/';
import serverEvents from './server/';

export const middleware = socketMiddleware;
export const id = 'GS';

const initialSocket = null;

export default socketMiddleware.socketio(
  initialSocket,
  clientEvents,
  serverEvents,
  stateEvents,
  id
);
```

## Inject a mock socket

In your unit tests, you need to inject a mock socket to ensure that the proper events are emitted. You should inject a new mock socket after each test. In mocha, for example, we can do this with a global `beforeEach` handler.

```js
describe('Gameserver Middleware', () => {

  // socket ID under test
  let id;

  // mock socket reference
  let mockSocket;

  // a reference to the redux store to test any dispatch actions
  let store;

  // our GameServer middleware
  let mockMiddleware;

  // reference to socket.io-middleware to inject a mock socket into its state
  let socketMiddleware;


  const stubMiddleware = () => {
    const GameServerModule = require('Network/gameserver');

    // import your redux store here
    store = require('Redux/').default.store;

    socketMiddleware = GameServerModule.middleware;
    mockMiddleware = GameServerModule.default;

    id = GameServerModule.id;

    // inject the mock socket into socket.io-middleware's state
    socketMiddleware.SOCKETS[id] = mockSocket;

    // if running only one event, you can use:
    // socketMiddleware.toggleInitStatus(id);
    // otherwise:
    socketMiddleware.SOCKET_INITIALIZED[id] = true;
  };

  beforeEach(() => {
    mockSocket = {
      emit: sinon.spy(),
    };

    stubMiddleware();
  });

});
```
