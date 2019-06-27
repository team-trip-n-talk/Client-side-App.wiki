* `app.js`
* `utils folder`
* * `messageHandler.js`

#### app.js
`socket`
Sets up socket connection and sends up token for authentication

`socket.on`
Recieves incoming messages and calls display function to show them

`rl.on`
Enables reading of messages typed on the command line

#### messageHandler.js

`displayIncomingMessage(payload, name) -> console.logs message`
Helps display an incoming message

`prepMessage(name, line) -> message`
Preps a message for delivery. Sends it as a string.

`_getDate`
Gets current date to attach to message