# STARFIELD: UNITED HORIZONS

### Explore the universe together.

**Original Project continued by ProbeTech**

## A New Frontier in Starfield Multiplayer

Starfield: United Horizons is an open-source cooperative multiplayer project dedicated to bringing players together in the vast universe of Starfield.

Our vision is to transform the traditional single-player experience into a shared adventure where players can explore distant worlds, fight alongside each other, undertake cooperative missions, build settlements and create unforgettable experiences together.

## Continuing the PULSAR Legacy

United Horizons builds upon the original PULSAR multiplayer project, whose developer generously released the complete source code under the GPL-3.0 license, allowing the community to continue its development.

We would like to express our appreciation to the original developer and contributors for their pioneering work in bringing multiplayer functionality to Starfield.

ProbeTech is continuing this work through an independent fork, with the goal of improving stability, expanding functionality and developing a reliable multiplayer framework for the Starfield community.

## Project Objectives

- Stable and reliable multiplayer connectivity.
- Smooth player movement and animation synchronization.
- Cooperative combat and exploration.
- Shared interactive environments.
- Cooperative missions and activities.
- Character and inventory synchronization.
- Dedicated server infrastructure.
- Persistent multiplayer environments.
- Multiplayer spaceship operations.
- Expanded multiplayer modding capabilities.

## Current Development Status

Starfield: United Horizons is currently in its initial technical evaluation and development phase.

The inherited PULSAR framework has demonstrated functional cooperative gameplay. However, known synchronization issues, engine limitations and stability problems remain.

Our initial priority is to review the existing source code, establish a reproducible build environment, verify compatibility and create a stable foundation before introducing new features.

This is an experimental project under active development and should not yet be considered a production-ready multiplayer experience.

## Open-Source Development

United Horizons continues under the GPL-3.0 license.

The inherited source code includes the SFSE plugin, multiplayer tool, companion daemon, relay server and lobby backend.

Developers, reverse engineers, Creation Kit modders, Papyrus scripters and multiplayer enthusiasts are welcome to contribute to the project's future.

## Technical Documentation

- [Project Overview](docs/OVERVIEW.md)
- [Build Instructions](BUILD.md)
- [Technical Design and Architecture](docs/design/)

## Our Vision

Starfield offers an extraordinary universe filled with possibilities. We believe that exploring this universe together can open an entirely new dimension of gameplay.

United Horizons is the beginning of that journey.

**One universe. Countless adventures. Together.**

---

**Starfield: United Horizons**

A ProbeTech Multiplayer Project.

Based on the original PULSAR project.

Licensed under GPL-3.0.

This is an independent, unofficial community project and is not affiliated with or endorsed by Bethesda Game Studios.


**Bug reports.** Most known problems are already listed further down and
in [docs/OVERVIEW.md](docs/OVERVIEW.md).

## What you need

* **Starfield, the Steam version.** The mod loads through SFSE, which only supports Steam. The Game Pass and Microsoft Store version is not supported, and the mod will never run on consoles.
* **Starfield 1.16.244.** The plugin resolves engine functions by address, and those addresses are tied to the exact game version. A game update breaks the mod until someone re-resolves them.
* **SFSE (Starfield Script Extender)**: https://sfse.silverlock.org/
* Windows. A friend with the same setup.

## Install

The mod itself is one click. It is bundled inside the tool, so you never download mod files separately and you never copy anything by hand. The only thing you set up yourself is SFSE.

1. Install **SFSE**: drop its files into your Starfield folder, next to the game exe.
2. Start **PULSAR** (Pulsar.exe). If you do not have it yet, grab it from the [Releases](https://github.com/ramisotti13-eng/pulsar-tool/releases) on this page, unzip it anywhere except the Starfield folder, and run it.
3. Open the **Setup** page and click **Install mod**. That one click copies the whole mod into Starfield. Then click **Fix all** so the required game settings are set.

Close Starfield before installing or updating.

## Play together

Both players run the game through the tool, and **both have to be in game with a save loaded** (not sitting in the main menu) for the connection to work.

1. On the **Co-op** page, type your name.
2. One of you clicks **Host** and shares the code that appears. The other clicks **Join** and enters that code. Starfield launches for both of you.
3. Each of you loads a savegame. A fresh save, right after character creation, is the smoothest starting point. Use the same one when you join a lobby.
4. Once the connection is made, the host's current game is sent over to the joiner and loaded, so you both end up in the same place in the same world.

**The save sync in step 4 can take a while, so please be patient.** A Starfield save is several megabytes. It has to transfer to the joiner and then load, and during that time it can look like nothing is happening for a few seconds. That is expected. It is not frozen and it is not a crash, just let it finish.

Even though the joiner loads the host's game, your own character is restored right after, so both of you keep your own level, skills, perks and inventory. You can reset your character any time in the tool under Settings.

Tip: press **F8** in game to regroup at the host after a fast travel, or any time you drift apart.

For a private game without the lobby, use **Play directly**: the host shares an IP and port, and the other joins by IP (over the internet you also forward that port on your router).

## Good to know

A few things that look like problems but usually are not:

* **A character vanishing on a planet is normally not a disconnect.** It is a cell transition: the engine has to reload that character on the other side. Give it a few seconds, or move closer, and it comes back.
* **Lost each other or out of sync? Press F8.** That pulls the client back to the host. It is the manual regroup and it fixes most "where did they go" moments.
* **On a planet surface each of you can fast travel on your own.** The host fast traveling does not drag the client along on purpose. Use F8 afterwards to regroup at the host.
* **The other player is shown as a copy of their character.** A short flicker of that copy when changing cells is cosmetic and known. It does not mean something broke.
* **The first time someone enters a vehicle, the game shows a short tutorial popup.** That popup is local to whoever entered, so the other player will not see it. That is normal.
* **If the tool shows offline, use Reconnect** on the Co-op page. A relay can hiccup for a moment.

## Other mods

PULSAR was never tested alongside other mods. It is technically possible to run
them together, so you are welcome to try, but expect that some combinations will
not work. If something breaks, try again with only PULSAR active before you
conclude it is a PULSAR problem.

## What works

* **2 player co-op.** More is not supported: the engine does not run headless and the networking is built around a single peer. Four players might be reachable with real work, a large server is not. The reasoning is in [docs/OVERVIEW.md](docs/OVERVIEW.md).
* **Host and join by a short code**, or connect directly by IP for LAN and direct play.
* **Your character carries over.** Level, skills, perks, inventory and credits are saved and follow you between sessions and across savegames. Both of you keep your own progress.
* **Shared combat.** Enemies, damage and kills are synced, and both players get the kill XP in a shared fight.
* **Downed and revive.** When you go down you can be picked back up instead of dying.
* **The world stays in sync.** NPC positions, doors, grabbed objects, time and weather, and basic quest progress.
* **Follow into space and on the ground.** The client comes along through takeoff, landing and ground vehicle driving. Some of this is rough.
* **Proximity voice chat.** Push to talk or open mic, and the other player gets quieter with distance.
* **Fast travel and regroup.** Travel on your own, then press F8 to pull yourself to the host.
* **Encrypted connection.** All co-op traffic is encrypted peer to peer, and relays mean you usually do not need to forward a port. The lobby only does matchmaking and never sees game data.
* **Character backup.** Export and import your character to a file, and reset it from Settings whenever you want.

## What does not work

Stated plainly, because you will run into these:

* Station and point-of-interest spawns can diverge in space, leaving the client with a stale position that looks like being stuck inside the ship.
* A mid-session regroup does not always re-apply the client's own character profile.
* Host worn gear can persist as an unusable ghost item on the client.
* The client's gravity can stay disabled after a station or space transition.
* Riding a vehicle together crashes the client on entry.
* Equipment sync is implemented but disabled: applying it to the remote copy crashes its animation graph.

The full list, cosmetic issues included, is in [docs/OVERVIEW.md](docs/OVERVIEW.md).

## Host your own relay (optional, advanced)

A relay just passes traffic between two players when a direct connection is hard. The tool picks one from the public list automatically, so you do not need your own while public relays are registered. The official one is funded until the end of 2026; after that, a community relay is what keeps NAT-blocked players connecting.

You might want your own as a private relay for your group, or to serve a region that does not have one yet. The relay source is in this repository under `lobby/relay`, with a Dockerfile. The standalone repository is at https://github.com/ramisotti13-eng/pulsar-relay

A relay only forwards traffic. It never loads your save or touches your character, and because the connection is encrypted it only ever sees encrypted bytes.

## Running your own lobby

The lobby backend is in this repository too, under `lobby/server` and
`lobby/deploy`. No lobby address is compiled into the tool: it reads one from a
config file or an environment variable, and otherwise falls back to a local
stack. That is deliberate, so the project does not stop working when the
official lobby goes offline at the end of 2026. See [BUILD.md](BUILD.md).

`lobby/deploy` contains a working Caddy and Docker Compose setup, so standing up
a replacement is a deployment job rather than a development one.

## Source, license, contributing

Everything is here: the SFSE plugin (`src/`, `include/`), the tool
(`lobby/pulsar`), the companion daemon (`lobby/companion`), the relay
(`lobby/relay`) and the lobby backend (`lobby/server`).

* [docs/OVERVIEW.md](docs/OVERVIEW.md) covers the architecture and the honest state of things.
* [BUILD.md](BUILD.md) is the build guide. You must apply the patches in `patches/` after cloning, or the plugin will not work.
* [docs/design/](docs/design/) holds one design document per feature, written before it was built. They record why each thing ended up the way it did, including approaches that were rejected. That reasoning is what you cannot recover from reading the code. Note the warning there about stale line numbers.
* [docs/PULSAR_Technical.md](docs/PULSAR_Technical.md) is the technical reference for the plugin itself.

Licensed under GPL-3.0, see [LICENSE](LICENSE), with additional attribution
terms in [LICENSE-ADDITIONAL](LICENSE-ADDITIONAL): keep the credit to the
original, mark your version as modified, and do not name your fork plainly
"PULSAR". Everything else the GPL grants you is untouched, commercial use
included.

Third-party components are listed in [THIRD-PARTY.md](THIRD-PARTY.md).

## Disclaimer

Not affiliated with, endorsed by, or connected to Bethesda Softworks or ZeniMax.
Starfield is their trademark. This repository contains no Bethesda assets.

Mods carry risk. Back up your saves.

---

Built by ramisotti13-eng. Thanks to everyone who tested the alpha. I hope
someone takes it further.
