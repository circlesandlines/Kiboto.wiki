Integrating the Kiboto SDK into your game allows Bot developers to control players for the sake of competition. It does this by firing HTTP POST requests to the mediating Kiboto server, that routes the events to subscribing Bot servers.

## Setup

Kiboto assumes a basic multiplayer game setup where your game has a server and clients that initiate sessions. We will go over setting up a local AI session by integrating the Game SDK into the client.

What you need:
- game server
- two computers with your game's client on it (competitors)
- kiboto game, server, and bot repos

### Step 1 - integrate the game SDK into the client code
The sample given is implemented in javascript, and gives a basic idea of how the SDK works. It does 3 things:
- initialize the AI session's metadata
- connect to the Kiboto server to initialize the session
- send game defined events to the Kiboto server
- [optionally] store the replies into a message queue

The interface is very simple, so translating it into another programming language should be very easy.

### Step 2 - define the message protocol
You need to define the JSON message structure that the bots will read and interpret. This is entirely up to the game developer; All we recommend is to keep it simple!

### Step 3 - create testing bots
You can download and install the bot SDK and write a very simple - even randomized - script to test all the control points you've outlined in the protocol. Just follow the implementation in the sample bot scripts in the repo.

### Step 4 - start up a local Kiboto server
- Download and install the Kiboto server.
- Configure it to run on a local network (more detailed instructions on how to do this coming soon).

### Step 5 - testing your integration
- Start the game server
- Start the Kiboto server - optionally on another machine.
- Start the game clients on each competing computers and initialize a game session, configuring the bot connection.
- Once the session is open, you can minimize the game on each computer and start the bots.
- Once they successfully connect, simply maximize the game and watch the bots go.

## The HTTP Interface - creating your own client interface
You might have implemented your game in another language or engine, like C#, C++, unity, unreal, etc.
Not a problem! The interface to connect to a Kiboto server is very simple.

### Step 1 - initialize the session
You need to notify the Kiboto server that you want to start listening for bot actions and sending in-game events. You do this by firing an HTTP GET request to the following url:

`http://<hostname>:<port>/session?game_id=<your_game>&session_id=<your_session_id>&player_id=<the_player_id>`

```
<hostname>: Where is the Kiboto server being run? Either a domain or IP address.
<port>: The port the Kiboto server is listening on
<your_game>: This is the name of your game, or a unique identifier of your choosing
<your_session_id>: Normally, each match has a unique ID to organize all actions with. That is your session ID.
<the_player_id>: Each player connected to the match will have their own identifier. we leave this to the game to decide, as usually, It would store an ID anyway
```

If the HTTP request returns a status code of 200, it means that the bot has connected, and you may notify the game server. In your game server, if both bots have successfully connected, you may start the match.

### Step 2 - sending in-game event updates to the bots through the Kiboto server
A game needs to keep the players (bots) up to date with what's going on in the match. It does this by firing developer specified events to the Kiboto server with an HTTP POST request, formatted as a JSON string. Events will be sent to the following url:

`http://<hostname>:<port>/event`

The post data will be formatted as follows:

```
{
   "session_key": <your_session_id>,
   "message": <your_event_payload>
}
```

Where `<your_session_id>` is the same one specified in the initialization, and `<your_event_payload>` is what you want the bots to know about this event.

### Step 3
The bots will respond to your POST request with a JSON action payload. Your game can then interpret this action as specified by your protocol. Simply keep sending events and listening for actions for as long as the match lasts.

That's it!

If you have any problems, or questions, you can ask them on the Kiboto user group:

[GitHub](https://groups.google.com/forum/#!forum/kibotosupport)
