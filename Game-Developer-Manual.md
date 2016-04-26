### Overview
Integrating the Kiboto Game SDK into your game client allows bot developers to control the game with AI, instead of a traditional human player. It does this by firing event messages to a Kiboto server, which then routes the events to subscribing bot servers. The bots then decide what to do and send action messages back to the game through Kiboto. The game then executes those actions depending on an agreed protocol between game and bots.

An example would be a virtual game of chess: The game tells bot-1 what the board layout is, and that it's turn is up. The bot replies Knight to A5, and the game state updates if it's a legal move. The game then tells bot-2 the new board layout, and that it's turn is up. Rinse and repeat.

##### This guide has 2 sections:

###### 1. Setup
This is an overview of how to set up and run Kiboto in a local environment in order to test the game integration. It doesn't cover technical integration; for that, you can check out the readme in the game SDK repo, and the sample game:

- [KibotoGameSDK](https://github.com/circlesandlines/KibotoGameSDK)
- [Bare Bones Game Sample](https://drive.google.com/folderview?id=0B7ZGS1ASW7bhYW14Qko4aDlOemc&usp=sharing)

You can also use and study the "start_local_demo" recipe for an automated workflow. You can just change the script names from the default samples to your own!

- [Kiboto Recipes](https://github.com/circlesandlines/KibotoRecipes/blob/master/start_local_demo)

###### 2. HTTP Interface
This is for creating your own clients in any language by covering the HTTP interface to the Kiboto server.

## Setup

Kiboto assumes a basic multiplayer game setup where your game has a server and clients that initiate sessions (aka. matches). We will go over setting up a local AI session by integrating the Game SDK into the client.

What you need:
- a game you are working on that has a client and server component
- two computers with your game's client on it (competitors).

  if your game is web-based, you just need one computer and two tabs open to your game client in your browser
- kiboto game, server, and bot repos

### Step 1 - integrate the game SDK into the client code
The sample given is implemented in javascript, and gives a basic idea of how the SDK works. It does 3 things:
- initialize the match's metadata - session ID, game ID, player ID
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

## The HTTP Interface - creating your own client SDK
You might have implemented your game in another language or engine, like C#, C++, unity, unreal, etc.
Not a problem! The interface to connect to a Kiboto server is very simple.

### Step 1 - initialize the session
You need to notify the Kiboto server that you want to start listening for bot actions and sending in-game events. You do this by firing an HTTP GET request to the following url:

```
http://<hostname>:<port>/session?game_id=<your_game>&session_id=<your_session_id>&player_id=<the_player_id>
```

```
<hostname>: Where is the Kiboto server being run? Either a domain or IP address. This can be localhost if you are just testing.
<port>: The port the Kiboto server is listening on
<your_game>: This is the name of your game, or a unique identifier of your choosing
<your_session_id>: Normally, each match has a unique ID to organize all actions with. That is your session ID.
<the_player_id>: Each player connected to the match will have their own identifier. we leave this to the game to decide, as usually, it would store an ID anyway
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

## The resulting workflow
Anyone should be able to host a competitive AI session when the SDK is integrated into the game client. The end goal is to have this workflow in place:

1. start up the kiboto server
2. start up the game client
3. enable kiboto mode if it is featured in the game
4. select the kiboto server by domain or IP
5. start the match
6. The game should then wait for the bots to start before beginning the session.
7. start up a bot, and/or wait for others to start theirs
8. watch the bots take control

## That's it!

If you have any problems, or questions, you can ask them on the [Kiboto user group](https://groups.google.com/forum/#!forum/kibotosupport). Simply ask to join and you will be approved.

You should also reach out to info@kiboto.com for direct support. It is encouraged at this stage.