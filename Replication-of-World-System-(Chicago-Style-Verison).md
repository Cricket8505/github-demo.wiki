# World System Location

The location of a world system is defined through the **Location** property. The `WorldSystemInfo.SetLocation()` function accepts a `WorldSystemLocation` value, which may be set to one of the following:

- Client
  - A client represents the environment in which a player interacts with the game and with other players. It handles audio‑visual output, communicates with the server, and maintains only the portion of the game state relevant to that player.

- Server 
  - A server hosts the complete game simulation and serves as the authoritative source of game state. It manages core gameplay logic, computes outcomes, and synchronizes events across all connected players.

- Both
> [!NOTE]
> `WorldSystemLocation` enumeration was previously named `ESystemLocation`. Although the former name remains available as an alias, it is deprecated and will be removed in a future release.

> [!NOTE]
> Legacy systems may still define system location through the **System Location** configuration property, which can be adjusted within a world system’s configuration settings.

---

**Recommended World System Placement by Host Mode**

| Host Mode                     | Client | Server | Both |
|------------------------------|:------:|:------:|:----:|
| Single‑player                | yes    | yes    | yes  |
| Multiplayer client           | yes    | yes    | no   |
| Multiplayer listen server    | yes    | yes    | yes  |
| Multiplayer dedicated server | yes    | no     | yes  |

**Key**  
- **yes** — the world system should be located in this environment  
- **no** — the world system should not be located in this environment

For more information, see [Server hosting modes](docs/SERVERHOSTING.md)

## Determining the Location of a World System

A world system should reside on the side—client or server—that is responsible for the tasks it performs. Systems that manage client‑specific processes, such as user interface elements, audio playback, or player input, belong exclusively on the client. Systems that govern server‑level responsibilities, including enemy spawning or the enforcement of game rules and logic, must be placed on the server.

For instance, a system that renders the player’s health bar or other visual indicators should exist only on the client. A system that spawns enemy NPCs should operate solely on the server. A system that manages a timed event, such as a grenade fuse, must run on both the client and the server to ensure consistent behavior.

In single‑player mode and on a listen server, the player’s device functions simultaneously as both client and server.

---

## World Controllers

Although a client‑only world system interacts with all in‑game objects, it is not associated with any particular player. Player‑specific behavior requires a world controller. A world controller manages logic that applies only to an individual player, such as responding to that player’s actions or displaying notifications intended solely for that player.

A world controller also enables communication between a player and the server—something world systems cannot do. Through a controller, the server may send information that pertains only to a specific player.

> [!NOTE]
> Legacy systems do not support world controllers.

The server always owns replicated world systems. A world controller, however, is owned by the player to whom it belongs. The exception is a listen server, which acts as both client and server and therefore owns its own controllers.

Controllers are always streamed to their respective owners, giving each client direct access to a proxy instance of its controller.

---

#### Types of World Controllers

World controllers fall into two categories:

| Type     | Description |
|----------|-------------|
| **Private** | Exists only on the owning client. A private controller manages information visible or relevant only to the player, such as health, achievements, or other personal data. |
| **Public**  | Replicated to all clients. A public controller enables interactions between players or between players and in‑game entities. For example, it allows other players to send duel requests or trade offers. |

To designate a world controller as public, set its **Public** property. Controllers are private by default.

Regardless of server type, the server is always aware of all world controllers, whether operating as a listen server (which owns controllers) or as a dedicated server (which does not).

