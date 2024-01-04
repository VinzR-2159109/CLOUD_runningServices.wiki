# Dependencies
* ws: A Node.js WebSocket library for creating WebSocket servers.
* http: The built-in HTTP module in Node.js for creating an HTTP server.

# Server Initialization
The server is created using the http.createServer() method, and a WebSocket Server (wss) is attached to it. The server listens on port 3000.
```js
const WebSocket = require('ws');
const http = require('http');

const server = http.createServer();
const wss = new WebSocket.Server({ server });

server.listen(3000, () => {
  console.log('WebSocket server is listening on port 3000');
});
```

# WebSocket Connection Handling
The server listens for incoming WebSocket connections and logs when a client connects or disconnects.
```js
wss.on('connection', (ws) => {
  console.log('Client connected');

  ws.on('message', (message) => {
    try {
      const parsedMessage = JSON.parse(message);
      handleMessage(parsedMessage, wss.clients);
    } catch (error) {
      console.error('Error parsing JSON:', error);
    }
  });

  ws.on('close', () => {
    console.log('Client disconnected');
  });
});
```

# Message Handling
Incoming messages are parsed as JSON, and the handleMessage function is called to process them based on their type.
```js
function handleMessage(parsedMessage, clients) {
  switch (parsedMessage.type) {
    // ... (various message types)
  }
}
```

# Safety Alert Mechanism
The server supports the activation, deactivation, and handling of safety alerts. It utilizes a timer to check for safety alerts and send help if no deactivation message is received within a specified time.
```js
function resetTimer() {
  // ... (reset the timer)
}

function checkSafetyAlert() {
  // ... (check and send help if safety alert is still active)
}

function sendHelp(message) {
  // ... (send help message to all connected clients)
}
```
# Location Updates
The server processes messages of type 'locationUpdate' and updates the last known location.
```js
case 'locationUpdate':
  console.log('Location Update received:', parsedMessage.location);
  lastKnownLocation = parsedMessage.location;
  break;
```
# SOS Signal
The server processes messages of type 'SOS' and sends help messages to all connected clients.
```js
case 'SOS':
  sendHelp('SOS signal received. Sending help to:');
  break;
```