# Snake

A single-file browser Snake: the **Snake** grows by eating **Apple**s on a 20×20 **Board**, and your best **Score** survives reloads.

## Play

Open `snake.html` in a browser — double-click it, or pass the path to Chrome:

    file:///path/to/snake.html

There is nothing to install, build, or serve. The game runs straight from disk, offline, with no dependencies.

The **Idle** screen waits for a direction key. Press one to start a **Run**; the **Snake** then moves one cell per **Tick**, at 8 **Tick**s per second.

## Controls

| Key | Action |
| --- | --- |
| Arrows or `W` `A` `S` `D` | Steer the **Snake** — one **Turn** per **Tick** |
| `Space` or `P` | Pause and resume the **Run** |
| `R` | Start a new **Run** after **Game Over** or **Won** |

A **Run** auto-pauses when the window loses focus, so switching tabs cannot cost you a **Run**.

## Checks

Add `?test=1` to the URL to replace the **Board** with the in-page check list:

    file:///path/to/snake.html?test=1

Each assertion is listed as pass or fail, followed by a summary count. The browser is the only test runner; there is no toolchain to install.

## Verification

Captured from the final `snake.html` in Chrome:

| Idle | A live **Run** |
| --- | --- |
| ![The Idle screen](docs/screenshots/idle.png) | ![A live Run](docs/screenshots/run.png) |

![All 27 checks passing in the browser](docs/screenshots/checks.png)

The last shot is `snake.html?test=1`: every assertion is listed as pass or fail, followed by the summary count.
