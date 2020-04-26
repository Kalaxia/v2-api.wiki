### Actix

[Actix](https://actix.rs/) is a high level concurrent library allowing people to define complex concurrent systems (web servers or big data processing topologies...) with Actors and Systems.

- A System is an environment (with potentially some global shared state) in which Actors live. 
- An Actor is an independant entity doing things among other actors.
- Actors can communicate by passing Messages to other Actors, and can access the shared data of the System they live in.

### Actix web

On top of Actix is [Actix-web](https://docs.rs/actix-web/2.0.0/actix_web/), a HTTP REST server framework. The http server is an Actix System which spawns Actors for handling requests.

Each route is managed by a `handler`, which is a simple function which takes parameters (from URI, global state, or request body) and returns a resource, anotated with a pragma (e.g. `#[get("/")]`) which represent the http method and the route handled.

For a handler to work, the return type must implement the `Responder` trait, responsible for converting an object into a valid http response.

Examples of how we implement these structures (handlers, traits...) can be found in every file of the project, but especially in the `src/lib` module.

### WebSocket

As we need sometimes to notify the players, Kalaxia uses a websocket connexion to send notifications. The user receiving these notifications is responsible for fetching the newly available data. For this purpose, we implemented a messaging protocol, with an Actor for each player's websocket connection. These Actors can be talked to by using the `websocket` attribute of the `game::player::Player` structure.

The implementation of the websocket Actor is located in `src/ws/client.rs`, and the messages un `src/ws/protocol.rs`.