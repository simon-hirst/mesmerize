# Mesmerize

[![Download Source](https://img.shields.io/badge/Download_Source-0078D4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/simon-hirst/mesmerize/archive/refs/heads/master.zip)

[![License](https://img.shields.io/github/license/simon-hirst/mesmerize)](LICENSE)
[![Stars](https://img.shields.io/github/stars/simon-hirst/mesmerize)](https://github.com/simon-hirst/mesmerize/stargazers)
[![WebGL](https://img.shields.io/badge/Graphics-WebGL2-990000?logo=webgl&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

**Bring your music to life with real-time audio-reactive visuals.**

Mesmerize is a browser-based WebGL2 music visualiser. It uses audio from a user-selected capture source to animate six shader scenes and transition between them.

## Features

- Six hand-tuned visual scenes with audio-reactive animation.
- Audio-reactive displacement transitions rather than simple fades.
- Fullscreen mode and picture-in-picture overlay where supported.
- Keyboard shortcuts, auto-calibration and hideable controls.
- Small shader-based extension system.
- Local development server with no npm dependencies declared.

## Visualisers

| Scene | Description |
| --- | --- |
| Spectrum Rings | Ring-based spectrum visuals |
| Particle Nebula | Particle-inspired shader scene |
| Liquid Grid | Flowing grid patterns |
| Waveform Tunnel | Tunnel-shaped waveform scene |
| Kaleido Bloom | Kaleidoscopic patterns |
| Neon Lissajous | Lissajous-inspired curves |

## Download and run

[![Download Source ZIP](https://img.shields.io/badge/Download_Source_ZIP-0078D4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/simon-hirst/mesmerize/archive/refs/heads/master.zip)

Download and extract the source, or clone it:

```bash
git clone https://github.com/simon-hirst/mesmerize.git
cd mesmerize
npm start
```

The bundled Node.js development server serves the project at [http://localhost:5173](http://localhost:5173). A modern Node.js installation is required for this command. Alternatively, serve the project directory with a local static server, such as `python -m http.server 5173`.

Use a current Chromium-based browser with WebGL2 support (Chrome or Edge recommended). Opening the HTML directly may be blocked by browser restrictions on ES modules; use localhost for reliable operation.

1. Play audio in a browser tab or a supported system audio source.
2. Open Mesmerize at localhost.
3. Click **Share Audio**.
4. Select the source and enable audio sharing in the browser dialog.
5. Choose a scene and enjoy the visualiser.

Audio capture availability depends on the browser, operating system and selected source. Tab audio is generally easier to capture than full system audio. If the browser returns no audio track, try a browser tab with **Share tab audio** enabled.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `[` / `]` | Previous / next visualiser |
| `1`–`6` | Select a visualiser |
| `F` | Fullscreen |
| `P` | Picture-in-picture overlay |
| `C` | Auto-calibrate |
| `H` | Hide or show controls |

## How it works

The browser's display-capture API asks for permission to capture a selected tab, window or screen with audio. The Web Audio API provides analysis data that drives WebGL2 shaders. Visualiser and transition managers coordinate rendering and scene changes.

The audio pipeline runs in the browser. Select only sources you intend to share, and stop browser capture when finished. Browser support varies; not all mobile browsers or Safari configurations support the required capture features.

## Development

```text
mesmerize/
├── src/
│   ├── core/
│   │   ├── audio.js
│   │   ├── transitionManager.js
│   │   ├── ui.js
│   │   ├── utils.js
│   │   └── visualizerManager.js
│   ├── visuals/
│   │   ├── base.js
│   │   └── (six shader scenes)
│   └── main.js
├── index.html
├── style.css
├── server.mjs
├── package.json
└── HOSTING.md
```

To add a visualiser, create a module in `src/visuals/` exporting a class that extends `ShaderVis`, supply the fragment shader, and register it in `src/core/visualizerManager.js`.

Test audio capture, scene switching, shader compilation, controls and transitions in a supported browser. There is no automated test command declared in `package.json`.

## Hosting

For public hosting, use a trusted static web host with HTTPS. The repository includes local start scripts and [hosting notes](HOSTING.md), but the small development server has not been hardened for public exposure. Review the server and tunnel scripts before using them; do not expose a directory containing private files.

## Project status

Source-only project. The current package declares version 1.0.0 but no GitHub Releases are published. Compatibility and deployment have not been independently verified during this documentation update.

## Contributing

Contributions, bug reports and feature suggestions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for development guidance and [SECURITY.md](SECURITY.md) for private security reporting.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for recorded changes.

## Licence

Mesmerize is distributed under the [MIT Licence](LICENSE). Third-party dependencies remain subject to their own licences.

---

**If you find Mesmerize useful, consider giving the repository a star!**

[![Star on GitHub](https://img.shields.io/badge/Star_on_GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/simon-hirst/mesmerize)
[![Report a Bug](https://img.shields.io/badge/Report_a_Bug-red?style=for-the-badge&logo=github&logoColor=white)](https://github.com/simon-hirst/mesmerize/issues/new)
[![Download](https://img.shields.io/badge/Download-0078D4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/simon-hirst/mesmerize/archive/refs/heads/master.zip)
