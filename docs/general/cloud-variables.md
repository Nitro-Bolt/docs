# Cloud Variables

NitroBolt uses [TurboWarp](https://turbowarp.org)'s cloud variable server by default, which can be used to create projects that interact with the cloud.

## What is a cloud variable?

A cloud variable is a special type of variable that is stored on the cloud. Updating it on one client instantly updates it across all clients. These variables have more limitations than regular variables:
- Length limit of 100,000 characters
- Can only store numbers
- Sensing colors or motion using the video sensing extension is disabled when cloud variables or custom extensions are used
- Cloud variables become "disabled" when the project is opened in the NitroBolt editor, meaning they stop receiving and sending updates to the cloud. This is to preserve project safety.

:::warning
Cloud variables may be reset when the cloud server restarts, or when nobody interacts with the project for a short period of time. Because of this, it is not recommended to use cloud variables to store persistent data.
:::

Please do not use cloud variables to make unmoderated chat rooms.

## User Agents

Bots must provide a valid [`User-Agent`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/User-Agent) header in their connection. That includes contact information (such as an email address, GitHub issue page, etc.) and the name and version of the cloud variable library being used (if applicable). Exact syntax does not matter; it just needs to be readable by humans. Here are some examples of good user agents:

- `multiplayer leaderboard bot by https://github.com/nitrocanister`
- `cloud-variable-library/1.0.1 contact@example.com`

The only exception is if your bot is running in a browser where you can't control the user agent. In this case, your browser will automatically include other headers like `Origin` with the name of your website anyway. Pretending to be a browser is not okay and is easy to detect.

<details>
<summary>If you are developing a cloud variable library</summary>

You should expose an API to set the user agent, and you should make using this API mandatory. For example, for some hypothetical cloud variable API, you might have an option like this:

```js
const CloudConnection = require('...');

const connection = new CloudConnection({
    username: '...',
    projectId: '...',
    // highlight-start
    // UPDATE THIS!
    contactInformation: 'contact@example.com'
    // highlight-end
});

connection.on('connected', () => { /* ... */ });
connection.on('set', (name, value) => { /* ... */ });
```

Your library will see the `contactInformation` option and concatenate it with the name and version of your library, resulting in a final user agent like `CloudConnectionLib/0.3.3 contact@example.com`.

If someone does not specify `contactInformation`, you should not let them continue. User agents that are lacking information will be blocked, and you will end up with nonsense bug reports from users saying "cloud variable won't connect" with no further details. Instead, give them a nice error message so they can figure it out without bothering you.

</details>

## Responsible Connection Management

We've seen a pattern of bots opening a connection, closing it, and then immediately opening a new one in an endless loop. The end result is a slow bot that uses way more network and CPU resources than it has any reason to, which is not allowed. We think this is because some poorly designed libraries have APIs that let people write code like this:

```py
while True:
    value = cloudlibrary.get_var(project_id, username, user_agent, variable_name)
    print(f"{variable_name} is {value}")
```

Where `cloudlibrary.get_var` is implemented by opening a connection and then closing it immediately. Instead, libraries should offer event-driven APIs. Instead of constantly asking the server for the latest values, open exactly one WebSocket, and let the server send updates as they happen. WebSockets are very efficient: If no variables are changing, the connection remains idle. If there are a lot of variables changing, you'll get the updates as soon as possible. Equivalent code might instead be:

```py
def on_set(name, value):
    print(f"{name} is {value}")
connection = cloudlibrary.connect(project_id, username, user_agent, on_set)
```

## Buffered Updates

For performance, the server will buffer up several cloud variable updates to send out as one group. Updates are not guaranteed to be sent in the same order they are received, and some updates may be skipped entirely. Because of this buffering, sending updated variables more than 10 times per second is completely redundant.

## Pings
The server will periodically send a [WebSocket ping frame](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_servers#pings_and_pongs_the_heartbeat_of_websockets), and you must respond with a pong or else the connection will drop. Refer to the documentation for your WebSocket library to see how to enable ping/pong support if it isn't enabled by default.

## Protocol

TurboWarp provides a [bare-bones reference library on npm](https://www.npmjs.com/package/@turbowarp/mist) for interacting with cloud variable servers.

Clients connect to the server with a WebSocket connection. Messages are encoded as text frames containing JSON objects. The JSON should have no formatting, i.e. it should not contain newlines. The examples shown here contain newlines for readability.

If the client sends something invalid or does an invalid operation, the connection will be closed.

### Handshake

When a client connects to the server, it should first send a handshake message containing a project ID and username:

```json
{
  "method": "handshake",
  "project_id": "1234567",
  "user": "ExampleUsername"
}
```

Project IDs are not limited to just numbers -- they can be any text you want. If you're using a custom ID for a project that doesn't live on the Scratch website, use text like `example.com/my-project` so that we can verify your project is legitimate. If we see a lot of cloud variable activity using a project ID that doesn't make sense, we will disable that project ID.

The cloud variable protocol requires you to provide a username. We recommend just setting the username to `player` followed by between 2 and 7 random numbers. If your bot needs a specific username, store it in a separate variable.

If the handshake was unsuccessful, the connection will be closed. If it was successful, there will be no response.

### Sending updates

#### `set`

Clients send variable updates to the server:

```json
{
  "method": "set",
  "name": "☁ variable",
  "value": "123"
}
```

If the variable name is invalid, the connection is closed. If the variable value is invalid, the message will be ignored. If the variable does not exist, it will be created.

Value can be encoded as either a string or as a number.

#### `create`

Create is treated the same as `set`:

```json
{
  "method": "create",
  "name": "☁ variable",
  "value": "123"
}
```

#### `rename`

Variables can be renamed:

```json
{
  "method": "rename",
  "name": "☁ variable",
  "new_name": "☁ other variable"
}
```

If the old variable name does not exist or the new variable name is invalid, the connection is closed.

#### `delete`

Variables can be deleted:

```json
{
  "method": "delete",
  "name": "☁ variable"
}
```

If the old variable name does not exist, the connection is closed.

#### `user` and `project_id`

All messages sent from Scratch also contain the `user` and `project_id` properties. TurboWarp's server ignores these properties, except on "handshake" messages, where they are required.

### Receiving updates

When the server receives an update from a client, it will send a set message to every other client connected to that room:

```json
{
  "method": "set",
  "name": "☁ variable",
  "value": "456"
}
```

Multiple set messages may be sent in one message where each message is separated by a newline (`\n`).

### Status Codes

```
4000  Generic Error
  When the client violates the protocol.

4002  Username Error
  When there is a problem with the provided username that can be solved by changing the username.
  For example, if the name is too short, too long, already in use, or is deemed naughty.

4003  Overloaded
  When the server or room is full

4004  Project Unavailable
  When the supplied project ID is syntatically valid but unavailable for some reason.

4005  Closed to protect your security
  When the client does something that compromises its security and the server closes the connection to force the client to fix its code.

4006  Identify yourself
  When the client is not providing sufficient information in the User-Agent header.
```
