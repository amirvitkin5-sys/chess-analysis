# Chess Analysis Board

A Hebrew desktop chess analysis project for personal practice. Start a new game or place the pieces manually, select your color, and enter the moves. Stockfish runs in the browser, ranks legal moves and highlights its first choice. The other moves are shown in engine order. Optional Lichess Masters counts are fetched only when requested and never affect the recommendation.

## Usage

- Use the project for practice, post-game review, or games that permit engine help.
- Positions and move history stay in the page session. Requesting Masters statistics sends the current position to Lichess. There is no API key, account integration, paid chess service or analytics.
- Stockfish evaluates the position at a finite search budget. A deeper search can return a different move. The Masters Explorer covers games in that database and may be unavailable or rate-limited.

## Source and reproducible build

The root `index.html` is the bundled page. Download and extract [`chess-source.zip`](chess-source.zip) for the readable TypeScript, React, CSS, lockfile and build instructions. Build with Node.js and Python 3 as described there. To host a rebuild, copy the generated `index.html` and both Stockfish files to the site root, keeping their filenames, plus the source and license files. No build service or package installation is required at Pages runtime.

## Credits and license

The project is maintained in this GitHub profile. The chess engine is Stockfish by the Stockfish contributors, in the [Stockfish.js 17.1 Lite single-threaded browser build](https://github.com/nmrugg/stockfish.js/tree/602fd7e1a571a2be71f242942db90483731f2a1f), copyright Chess.com, LLC (2025), GPLv3. The exact upstream C++ and build scripts are in the [matching source archive](https://codeload.github.com/nmrugg/stockfish.js/tar.gz/602fd7e1a571a2be71f242942db90483731f2a1f). The engine artifacts are unchanged. See [`LICENSE`](LICENSE) for GPLv3, [`NOTICE.txt`](NOTICE.txt) for contributor and dependency licenses, and [Lichess Opening Explorer](https://github.com/lichess-org/lila-openingexplorer) for historical data.
