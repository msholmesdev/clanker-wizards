# Clanker Wizards

A game on Clanker Engine, a 2D engine in Rust made for AI agents: everything is code or plain data, and every frame can be run, read, drawn and checked headless. It is empty so far: the world clears the canvas.

## The game to make

The owner's brief, 2026-12-02: a top-down co-op roguelike zombie survival game in a medieval setting, with lots of spells and upgrades. Its details are not settled: the first session works them out with the owner, and building starts after. Write what is settled here, in this section, as it is settled.

Settled:

- 2026-12-02, the core loop: a wave holdout. The wizards hold one medieval map against zombies that come in waves, with a breather between waves, which is when upgrades are picked. Not a horde survivor with spells that cast themselves, and not a crawl through rooms.
- 2026-12-03, levels: every wizard levels at the same rate, by the waves the team has held, never by what one wizard did: no kills, damage or pickups counted for a player.
- 2026-12-03, late joiners: a player may join a match that is running. They watch until the wave ends, and in the breather they level their wizard up to where the others are, then play from the next wave. Who may join is `const JOIN_RUNNING: Joining = Joining::Friends` (the engine's A142): a friend of a player still in the match, or one such a player invited, and only in a seat no one took at the start. The seat's input is `Input::AWAY` until the frame they are played from.
- 2026-12-03, a player who leaves: their wizard is gone at once. The waves are sized by the wizards in play, counted at the start of each wave and never changed during one. A player who comes back plays at once, with the picks they had, and does not wait for the breather.
- 2026-12-03, wanted of the engine and not built at caaf8c9: a match that one player starts alone, for friends to join as it runs; and a seat a player left open to any newcomer the joining rule allows, not kept for the one who left. The engine has them as A143 and A144, proposed and waiting on the owner.
- 2026-12-03, aiming: by the mouse. A spell has one of three shapes: fired from the wizard toward the pointer, lobbed to land where the pointer was, or a blast around the wizard that is not aimed.
- 2026-12-03, casting: a wizard has three spell slots, on the left mouse button, the right mouse button and Space. What each casts is the spell the player chose for it, of any shape: no button is tied to a shape. A pick in the breather is a new spell for a slot or an upgrade to a spell in one; with every slot full, a new spell takes the place of the one the player chooses.

It is also the engine's test of rollback over a direct link, A128 in the engine's `docs/decisions.md`: a co-op action game of two to four players on the desktop, whose matches go from player to player over iroh, with SpacetimeDB for sign-in, friends and the lobby. The guide's "Rollback matches" says how a game takes it: `const NETCODE: Netcode = Netcode::Rollback` and `play`'s feature `direct`. What A128 and A130 left untried is what this game is to find out, and a problem found there is the engine's to fix, not this game's to work around:

- Two machines on two networks, with a NAT between them, and their clocks' drift.
- A step with many zombies and spells, stepped again up to the rollback window each frame: A128 measured only small toys, at 0.4 ms a frame at most.
- A match of three or four, and one that loses a player.
- A player who joins a match late.

## Tools

- Clanker Engine, at `../clanker-engine`, used by path. Its guide, `../clanker-engine/docs/guide.md`, is how to make a game with it: read it first. The reference docs it links, and the source of its crates, are there too. Nothing else in that repository is about making a game.
- `cargo sim`, `cargo play` and `cargo ship`, the engine's tools for this game, in `tools/`.
- Rust 1.99.0, pinned by `rust-toolchain.toml`.
- No other crates in the game: a test fails if `[dependencies]` holds anything but `engine` and `serde`.

## The project

- The canvas is 320×180. The window scales it ×4, and screenshots ×2 unless `--scale` says otherwise.
- The origin is top-left, +x is right, +y is down. Units are pixels and seconds.
- The game steps at a fixed 60 Hz. Frame 0 is the state after `new`, frame N the state after N steps.
- `src/lib.rs` is the game, a `World` that implements the engine's `Game`, whose `NAME` is `wizards` and `TITLE` `Clanker Wizards`. `tuning.toml` holds its tuning, `bg_color = "#202838"`, the clear color. Asset files go in `assets/`, which does not exist yet.
- The buttons are `left`, `right`, `up`, `down`, `a`, `b` and `start`. In the window: arrows or WASD, Space or Z for `a`, X for `b`, Enter for `start`. Game code reads `Input`, never keys.
- The mouse is read only by a game that sets `Game::POINTER`: then `Input` has the left, right and middle buttons and the pointer in canvas pixels, and scripts write it as `mouse_left@120,40`. The guide has the rest.
- `tests/dependencies.rs` checks the dependencies, and `tests/world.rs` the assets folder and the cleared canvas.
- `Cargo.toml` pins the engine's commit in `[workspace.metadata.engine] rev`, and `.github/workflows/ship.yml` builds the game on GitHub for Windows, Linux and the browser from it.
- `NOTES.md` is what changed for the players, which each release carries and the launcher and the games page show: a draft under `# Next`, then each release's notes, newest first. The guide's "Release notes" has its shape.

## Working rules

- Change only this folder. The engine is read-only.
- Check the engine's API against its guide and source, not memory.
- Write tests with the code. A feature without a headless test is not finished.
- Keep tool output short by default, because it lands in an agent's context. Write full dumps to files.
- `cargo test` and `cargo lint` both pass when the work is done.
- A change a player would notice adds its line under `# Next` in `NOTES.md`, in the player's words, in the commit that makes it. Before a release is tagged, `cargo ship notes TAG` makes the draft that tag's notes: commit it, then tag.

## Environment

- Windows 11. The default shell is PowerShell.
- The folder is a git repository on branch `main`.

## Commands

- `cargo test`: every test of the game.
- `cargo lint`: clippy on the game and its tools with warnings as errors. It enforces the bans that keep game code deterministic.
- `cargo sim run --input "right:40 right+a:20"`: run a script headless. It prints the frames and the hash, and writes the state, the events and the replay in `out/sim`. `--get PATH` prints one field of the end state, `--events all` the events.
- `cargo sim run --input "right:40" --shot end`: the same with a ×2 PNG of the end frame in `out/sim`. `--sheet every:10` puts up to 16 frames on one sheet, and `--pick X,Y` names every draw command that wrote that pixel.
- `cargo play`: the window, to play. R resets, F12 bookmarks the frame on screen, Esc quits. It applies edits to `tuning.toml` and the asset files as they are saved. An agent that opens it gives it `--out out/test/NAME`.
- `cargo sim assets` draws every sprite and map on one sheet, `cargo sim sound NAME` writes a sound as a WAV and a picture, `cargo sim check` and `cargo sim fuzz` check runs, and `cargo sim search` finds input that reaches a goal. `cargo sim run --help` lists every flag, and the guide has the rest.
- `cargo ship`: the game for people without Rust, in `out/ship`: a zip for this machine and a zip of the web page for itch.io. `cargo ship serve` plays the web page on localhost, and `cargo ship pin` pins the engine's commit for CI. The guide's "Shipping" has the rest.
- `python ../clanker-engine/scripts/sound_pick.py "a big dog barking once" --animal dog`: an animal's sound, cut from the engine's library of recordings that are free to use and ordered by the ear; `open` gives the owner a page to click each clip and pick one; `take CLIP ASSET` puts one in the game with its credit in `CREDITS.txt`, which `cargo ship` ships. An animal is a recording, never layers or sfxr. The guide's "Sound" has the rest.
