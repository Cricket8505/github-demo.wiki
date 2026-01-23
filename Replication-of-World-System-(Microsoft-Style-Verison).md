## Defining a World System’s Location

A world system must run on the side responsible for the tasks it performs.

- If the system handles client‑only functionality—such as UI, audio, or player input—place it on the client.
- If the system performs server‑only tasks—such as spawning enemies or executing game rules and logic—place it on the server.

**For example:**

- A system that displays the player’s health bar should run only on the client.
- A system that spawns enemy NPCs should run only on the server.
- A system that manages a grenade countdown should run on both the client and the server.

In single‑player mode and on a listen server, the player’s device acts as both the client and the server.

---

## World Controllers

Client‑only world systems operate on all in‑game objects and aren’t associated with a specific player. To support player‑specific behavior—such as responding to a player’s actions or displaying player‑only notifications—you must use a world controller.

A world controller also enables communication between a player and the server. World systems can’t perform this communication. Through a world controller, the server can send information that applies only to a specific player.

> [!NOTE]
> Legacy systems don’t support world controllers.

The server always owns replicated world systems. A world controller, however, is always owned by the player it belongs to. The only exception is a listen server, which acts as both client and server and therefore owns its own controllers.

Controllers are always streamed to their owners, giving each client direct access to a proxy instance of its controller.

---

## Types of World Controllers

World controllers are available in two types:

| Type     | Description |
|----------|-------------|
| **Private** | Exists only on the owning client. Use a private controller for player‑specific data such as health, achievements, or other information visible only to the player. |
| **Public**  | Replicated to all clients. Use a public controller when other players or systems must interact with the associated object or entity. For example, a public controller enables duel requests or trade offers from other players. |

To make a world controller public, set its **Public** property. Controllers are private by default.

The server is always aware of all world controllers, whether running as a listen server (which owns controllers) or as a dedicated server (which doesn’t own any).
