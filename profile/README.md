<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Coldwave-Engine/.github/main/profile/img/logo.svg"><img src="https://raw.githubusercontent.com/Coldwave-Engine/.github/main/profile/img/logo_black.svg" width="380" alt="COLDWAVE"></picture></p>

<h3 align="center">Most engines forget. This one remembers.</h3>

<p align="center">A free game engine for 2D and 3D where every run replays exactly.<br>
Rust at the core, gameplay in Luau or C#, made for you and your agents.</p>

<p align="center"><a href="https://coldwave.sh"><b>coldwave.sh</b></a> · <a href="https://coldwave.sh/showcase">Showcase</a> · <a href="https://coldwave.sh/docs">Docs</a> · <a href="https://coldwave.sh/status">What works today</a> · <a href="https://discord.gg/9C8JaQRwTC">Discord</a></p>

<p align="center"><a href="https://coldwave.sh/showcase"><img src="https://raw.githubusercontent.com/Coldwave-Engine/.github/main/profile/img/otheryn.jpg" width="900" alt="Last rain at Otheryn: a parent and a child on a terrace at sunset, a dark city of lit towers below and a great ship overhead"></a></p>

<table>
<tr>
<td width="25%"><a href="https://coldwave.sh/showcase"><img src="https://raw.githubusercontent.com/Coldwave-Engine/.github/main/profile/img/armada.jpg" alt="The armada: a fleet of vast dark ships before a sunrise"></a></td>
<td width="25%"><a href="https://coldwave.sh/showcase"><img src="https://raw.githubusercontent.com/Coldwave-Engine/.github/main/profile/img/river-of-bells.jpg" alt="The river of bells: a terraced white city around a great waterfall"></a></td>
<td width="25%"><a href="https://coldwave.sh/showcase"><img src="https://raw.githubusercontent.com/Coldwave-Engine/.github/main/profile/img/vaura-cut.jpg" alt="Vaura Cut: a lit station on the floor of a crater on a moon"></a></td>
<td width="25%"><a href="https://coldwave.sh/showcase"><img src="https://raw.githubusercontent.com/Coldwave-Engine/.github/main/profile/img/sennarow.jpg" alt="Sennarow: lanterns hung between giant trees at night"></a></td>
</tr>
</table>

<p align="center"><sub>Five places made for Coldwave and drawn by it, frame by frame, not in real time. <a href="https://coldwave.sh/showcase">Watch the films.</a></sub></p>

## Start

On a Mac with Apple silicon:

```sh
curl -fsSL https://coldwave.sh/install | sh
frost new mygame --template embers
frost dev mygame/game.toml
```

With a coding agent, one line sets the game up for it (`claude`, `codex` or `cursor`):

```sh
curl -fsSL https://coldwave.sh/install | sh -s -- --agent claude
```

Everywhere else, build `frost` from the [source](https://github.com/Coldwave-Engine/coldwave#readme).

## Why it is different

- **A run replays.** Sixty fixed steps a second and one checksum a step, the same on the desktop and in a browser. A recorded play is the test: `frost test` replays it and shows the first step where a change made the game go another way.
- **Change the game while it runs.** Save a Luau script and it is in the running game in 20 to 40 milliseconds, with the world still alive.
- **The engine is a server.** The editor, the command line and a coding agent are equal clients of one protocol, also served as MCP tools: step the game, read and write its world, swap a script, capture a frame.
- **Small.** An empty game is 4.0 MB on the desktop and 0.82 MB in a browser with gzip.
- **Free.** Any game, any size, commercial included. No fee, no revenue share, no account.

## Repositories

| | |
| --- | --- |
| [**coldwave**](https://github.com/Coldwave-Engine/coldwave) | The engine and its one tool, `frost`: make, play, check, test, profile and export a game. |
| [**coldwave-editor**](https://github.com/Coldwave-Engine/coldwave-editor) | The editor, where you and your agents work in the same game. Built from source for now. |

## Where it stands

Coldwave 0.5 is the first public version, and it is young. Everything is built and tested on Macs with Apple silicon. Linux builds from source, Windows has not been run yet, and the download is not signed. [What works today](https://coldwave.sh/status) is the full list, kept true with each change.

Source available under the [Coldwave License](https://coldwave.sh/license): free for any game; you may change the engine and share it; you may not sell it as a game engine.

<p align="center"><b>Make something. Then play it again.</b></p>
