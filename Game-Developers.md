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

### Step 4 - Start up a local Kiboto server
- Download and install the Kiboto server.
- Configure it to run on a local network (more detailed instructions on how to do this coming soon).

### Step 5 - testing your integration
- Start the game server
- Start the Kiboto server - optionally on another machine.
- Start the game clients on each competing computers and initialize a game session, configuring the bot connection.
- Once the session is open, you can minimize the game on each computer and start the bots.
- Once they successfully connect, simply maximize the game and watch the bots go.

## The HTTP Interface
Coming soon.