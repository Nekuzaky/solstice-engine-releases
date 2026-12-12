# Multiplayer on a local network

Two to eight players on the same network play the same scene together. One of them hosts, on their
own computer: there is no server to rent.

1. With nothing selected, tick **Multiplayer** in **Details > Title screen**. The title screen gains
   **Host a game** and **Join a game**.
2. Select the object the player controls and set **Details > Gameplay > Network** to
   **One per player**. Every player keeps their own, and sees the others as `Name#2`, `Name#3`…
   moving and animated.
3. Set **Network** to **Same for everyone** on what all players must see in the same place:
   enemies, doors, objects to pick up. Their script runs only on the host, and the other machines
   follow its position, rotation, animation, visibility, light and text. Destroying such an object
   removes it for everyone.
4. Everything else stays **Each machine**: cameras, interface, effects, scenery.

**Join a game** lists the games found on the network; the address of the host can also be typed.
While a game is online, the pause menu no longer stops the game, and a level change or a restart
applies to every player. A player may join at any time.

| What a script wants | How |
| --- | --- |
| Reach the nearest player, whoever it is | `nearest_player(this.name)` gives its name, for `distance`, `position` or `go_to` |
| Tell a player something | `send("Player#2", "hit")`: the message goes to the machine of that player |
| Tell a shared object something from any machine | `send("Slime 3", "hit")`: the message goes to the host, where its script runs |
| Play an effect on every machine | `send_all("Sparkle", "burst")` |
| Keep a score for everyone | `set_var_all("gems", 3)`, read with `get_var("gems")` |
| Do something only once | `if is_host() { … }`: true on the host, and in a solo game |

Test it on one computer: start the editor or the exported game twice, the first with `--host`,
the second with `--join 127.0.0.1`. The first time a game hosts, Windows asks whether it may use
the network. 

## Limits

- Made for players on the same network, who trust each other: a guest can restart the level or
  change it for everyone, and nothing stops a modified game from cheating.
- Over the internet, the host has to open port 24642 (TCP) on their router. There is no relay and
  no matchmaking.
- All players need the same game, exported from the same version of the engine.
- Saved games stay solo.

---

[Documentation index](README.md)
