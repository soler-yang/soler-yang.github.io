# Rocky Yang Web Lab — Browser-First Engineering Tools & Daily Games

An open technical index of seven zero-upload browser utilities and daily logic/educational web games built with compact vanilla JavaScript, deterministic client-side solvers, and browser-native WebCodecs media pipelines.

## Browser Media & Audio Engineering Tools

### 1. Offline GIF Editor (`offlinegifeditor.com`)
- **Live Workbench**: [https://offlinegifeditor.com/](https://offlinegifeditor.com/)
- **Key Routes**: [Merge GIFs](https://offlinegifeditor.com/merge-gifs) · [WebP to GIF](https://offlinegifeditor.com/webp-to-gif) · [GIF to MP4](https://offlinegifeditor.com/gif-to-mp4) · [Blur GIF](https://offlinegifeditor.com/blur-gif)
- **Architecture**: Sub-95 KB core darkroom runtime handling GIF89a frame-disposal integrity, edge-connected flood-fill alpha cutout, and per-frame Visual FX scopes (`All frames`, `This frame`, or `Range`) completely offline with zero server uploads and zero `COOP/COEP` headers.

### 2. Audio Visualizer Online (`audiovisualizeronline.com`)
- **Live Workbench**: [https://audiovisualizeronline.com/](https://audiovisualizeronline.com/)
- **Architecture**: 100% client-side Web Audio FFT analyzer, Canvas/WebGL spectrum renderer, and deterministic WebCodecs exporter producing MP4, WebM, MOV, GIF, and transparent overlays with zero uploads or watermarks.

### 3. MakeMeRap (`makemerap.com`)
- **Live Studio**: [https://makemerap.com/](https://makemerap.com/)
- **Architecture**: Browser-based AI rap song and beat-synced music video studio pairing audio-first bar timing alignment with structured songwriting and cadence guides.

## Daily Logic, Language & Science Browser Games

### 4. Get Word Ladder (`getwordladder.com`)
- **Live Game**: [https://getwordladder.com/](https://getwordladder.com/)
- **Solver & Tools**: [Word Ladder BFS Solver](https://getwordladder.com/solver)
- **Architecture**: Daily 4-letter and 5-letter word ladders, 79,648-word Word Chain mode, 52,068-word 3–7 letter bidirectional BFS & exact-move solver, and CC0 printable classroom worksheets.

### 5. Play Size Comparison (`playsizecomparison.com`)
- **Live Game**: [https://playsizecomparison.com/](https://playsizecomparison.com/)
- **Architecture**: Interactive scale estimation game spanning 269 orthographic 3D models and 84 Lambert Azimuthal Equal-Area geographic reliefs, backed by an externalized catalog keeping core runtime at 61 KB plus offline 1200x630 PNG share card export.

### 6. Guess The Animal Game (`guesstheanimalgame.com`)
- **Live Game**: [https://guesstheanimalgame.com/](https://guesstheanimalgame.com/)
- **Architecture**: 365-species Linnaean taxonomy deduction game featuring 730 curated focal-cropped photos, 163 real wildlife and bird call recordings, 6 game modes, and 15 cited zoology comparison guides.

### 7. Puzzle Fern (`puzzlefern.com`)
- **Live Arcade**: [https://puzzlefern.com/](https://puzzlefern.com/)
- **Featured Puzzles**: [Nonogram Solver](https://puzzlefern.com/nonogram-solver/) · [Hashi Bridges](https://puzzlefern.com/hashi/) · [Strategy Guides](https://puzzlefern.com/guides/)
- **Architecture**: 24 daily browser logic, number, grid, and word puzzles with deterministic client-side constraint solvers and zero third-party font tracking.
