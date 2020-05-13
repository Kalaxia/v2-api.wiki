### Actix

[Actix](https://actix.rs/) is a high level concurrent library allowing people to define complex concurrent systems (web servers or big data processing topologies...) with Actors and Systems.

- A System is an environment (with potentially some global shared state) in which Actors live. 
- An Actor is an independant entity doing things among other actors.
- Actors can communicate by passing Messages to other Actors, and can access the shared data of the System they live in.

#### Systems

Internaly, a `System` can be seen as a multi-threaded environment executing scheduled tasks.

Tasks are of different nature:
- Execute some code at a given time
- Process a `Message` existing in a __mailbox__.
- ...

#### Actors

Actors can be any structure `S`. The only thing you need to provide is a `Context`
type which can contain a `S` and be managed by a system through some traits.
We won't talk about these traits for now, as actix gives us a convenient generic
type: [Context](https://docs.rs/actix/0.9.0/actix/struct.Context.html).

For any type `T`, a `Context<T>` can be used as the wrapping context if you want
to implement `Actor` for `T`.

Starting an actor is done with the [`start()`](https://docs.rs/actix/0.9.0/actix/trait.Actor.html#method.start) method of the trait Actor.
This method will return a handle to the actor, used to communicate with it
through messages (an [`Addr<T>`](https://docs.rs/actix/0.9.0/actix/struct.Addr.html))

#### Messages

Some jobs are triggered by messages sent between actors. When an actor starts
living, the system creates a __mailbox__ for it for each message type it can
handle. Whenever a message is sent through a __mailbox__, a free worker thread
will execute the provided code to handle this message.

To provide the code needed for an actor `A` to handle a message of type `M`, you need to implement `Handler<M> for A`.

To send a message to an actor, one must use the method `Addr::do_send()`.

### Actix web

On top of Actix is [Actix-web](https://docs.rs/actix-web/2.0.0/actix_web/), a HTTP REST server framework. The http server is an Actix System which spawns Actors for handling requests.

Each route is managed by a `handler`, which is a simple function which takes parameters (from URI, global state, or request body) and returns a resource, anotated with a pragma (e.g. `#[get("/")]`) which represent the http method and the route handled.

For a handler to work, the return type must implement the `Responder` trait, responsible for converting an object into a valid http response.

Examples of how we implement these structures (handlers, traits...) can be found in every file of the project, but especially in the `src/lib` module.

### WebSocket

As we need sometimes to notify the players, Kalaxia uses a websocket connexion to send notifications. The user receiving these notifications is responsible for fetching the newly available data. For this purpose, we implemented a messaging protocol, with an Actor for each player's websocket connection. These Actors can be talked to by using the `websocket` attribute of the `game::player::Player` structure.

The implementation of the websocket Actor is located in `src/ws/client.rs`, and the messages un `src/ws/protocol.rs`.
