### Actix

[Actix](https://actix.rs/) is a high level concurrent library allowing people to define complex concurrent systems (web servers or big data processing topologies...) with Actors and Systems.

- A System is an environment (with potentially some global shared state) in which Actors live. 
- An Actor is an independant entity doing things among other actors.
- Actors can communicate by passing Messages to other Actors, and can access the shared data of the System they live in.



### Actix web

On top of Actix is [Actix-web](https://docs.rs/actix-web/2.0.0/actix_web/), a HTTP REST server framework. The http server is an Actix System which spawns Actors for handling requests.