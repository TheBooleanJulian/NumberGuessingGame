<p align="center"><img src=".github/assets/hero.png" alt="Number Guessing Game: A classic number guessing game in Python: Julian's first program, rebuilt from TI-84 BASIC" width="100%"></p>

<div align="center">

# NumberGuessingGame

**A classic number guessing game in Python — Julian's first program, rebuilt from TI-84 BASIC.**

![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)

<!-- tbj:badges:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
[![License](https://img.shields.io/badge/license-AGPLv3%20%2F%20Commercial-00E5FF)](LICENSE)
[![thebooleanjulian.dev](https://img.shields.io/badge/by-thebooleanjulian.dev-05060D)](https://thebooleanjulian.dev)
<!-- tbj:badges:end -->

</div>

---

## What it does

Originally written in September 2015 on a TI-84 graphic calculator as Julian's very first program, this is a Python rebuild of that same simple number guessing game. The player tries to guess a randomly chosen number, and the program handles invalid (non-integer) inputs gracefully rather than crashing — a deliberate improvement over the original calculator version.

## Features

- Random number generation for each game session
- Input validation that safeguards against non-integer entries
- Feedback guiding the player toward the correct answer

## Tech Stack

| Layer | Choice |
|---|---|
| Language | Python |

## Screenshots

![A finished game in the terminal, won in five tries](docs/screenshots/game.png)

## Setup / Quick Start

```bash
git clone https://github.com/TheBooleanJulian/NumberGuessingGame
cd NumberGuessingGame
python "Number guessing game.py"
```

## Status / Roadmap

- [x] Core guessing loop with random number generation
- [x] Non-integer input validation
- [ ] Configurable range / difficulty
- [ ] Automated tests

## Changelog

- **2026-07-18** — Expanded README with project overview, features, and quick start
- **2022-06-07** — README updated
- **2019-08-21** — Initial Python implementation uploaded, with non-integer input safeguarding

<!-- tbj:license:start · managed by tbj-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->

<!-- tbj:footer:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
---

<div align="center">
<sub>Built by <a href="https://github.com/TheBooleanJulian">@TheBooleanJulian</a> · <a href="https://thebooleanjulian.dev">thebooleanjulian.dev</a></sub>
</div>
<!-- tbj:footer:end -->
