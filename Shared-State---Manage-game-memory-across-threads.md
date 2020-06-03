At the moment, all data is handled in RAM when a server runs.

Actix framework handles for us the multi-thread feature, but we must ensure that data is safely shared between threads.

To achieve this, we use a global shared state with exclusive locks.

What is a lock ?
----------------

Locking a resource allows the program to use it while ensuring no one else does. It secures cases where concurrent requests want to write the same resource at the same time, for example when a player tries to create a fleet in a system which is conquerred in the meantime by another player.

When updating the system owner field, the first request creates a lock, the second tries to lock the resource but has to wait for the current lock to be dropped. The first request makes its job, drops the lock, and then the second request is free to use the data.

> **Beware**: if the code panics while data is locked, the lock will be poisoned. It means that other threads won't be able to create a lock on their own, and the game will likely shutdown.

AppState
--------

AppState is the struct containing Kalaxia's logic : lobbies, players, games... Each of this resources must be used carefully, by ensuring that a concurrent request will not corrupt the data.

If you want to add a new type of data, for example a history of previous games to know which faction won. You would proceed as follows :

```rust
// main.rs

pub struct AppState{
    // ...
    previous_games: RwLock<HashMap<g::GameID, faction::FactionID>>,
}
```

Then, to access this data in a webservice, you have to lock the field :

```rust
// src/your_file.rs

#[get("/")]
pub async fn get_previous_games(state: web::Data<AppState>) -> Option<HttpResponse> {
    // Acquire a reading lock. use write() instead of read() for a writing lock
    // expect() returns the result or panics if the lock is poisoned
    let previous_games = state.previous_games.read().expect(stringify!("Previous games RwLock poisoned"));
    // Return the data in a JSON response
    Some(HttpResponse::Ok().json(previous_games))
}
```