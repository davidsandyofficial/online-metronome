# Online Metronome

**[▶ Try it live: https://sandymusiclab.com/tools/online-metronome/](https://sandymusiclab.com/tools/online-metronome/)**

[![License](https://img.shields.io/github/license/davidsandyofficial/online-metronome)](LICENSE) [![Live demo](https://img.shields.io/badge/demo-try%20live-brightgreen)](https://sandymusiclab.com/tools/online-metronome/)

Part of [Sandy Music Lab](https://sandymusiclab.com/).

A free, open-source online metronome with tap tempo, accents, subdivisions, a speed trainer and silent bars. One HTML file, no build step, no sign-up.

**Live version: [https://sandymusiclab.com/tools/online-metronome/](https://sandymusiclab.com/tools/online-metronome/)**
**Try it on GitHub Pages: [davidsandyofficial.github.io/online-metronome](https://davidsandyofficial.github.io/online-metronome/)**

![Online Metronome screenshot](screenshot.png)

## Features

- Tempo from 20 to 300 BPM, with a slider, +/- buttons, half and double time
- Tap tempo to find the BPM of any song
- Time signatures, beats per bar from 1 to 16, and subdivisions up to thirty-second notes
- Swing, polyrhythm and count-in
- Change any beat to off, soft, normal or accent
- Speed trainer that raises or lowers the tempo every few bars
- Silent bars to test that you can keep time without the click
- Several click sounds, adjustable volume and visual delay for Bluetooth headphones
- Practice log, presets and tempo math
- Keyboard shortcuts, full screen mode, light and dark theme
- Timing runs on the Web Audio clock, so clicks stay steady

## How to use

1. Open `index.html` in a browser, or use the live version.
2. Press **Start** (or Space) and set the tempo.
3. Tap the **Tap tempo** button along with a song to find its BPM.
4. Use the tabs under the beat grid for sound, speed trainer, silent bars and the practice log.

## Run it yourself

It is one static file with no dependencies, no build step and no server code.

```bash
git clone https://github.com/davidsandyofficial/online-metronome.git
cd online-metronome
python3 -m http.server 8000   # then open http://localhost:8000
```

Or just open `index.html`. Copy the file onto any static host, such as GitHub Pages, Netlify or your own server.

## How it works

It uses the Web Audio API for sound. A short look-ahead timer schedules each click on the audio clock, so timing stays steady even when the page is busy. Settings and the practice log are kept in your browser's `localStorage`.

## Embed it on your site

You can embed the live version in an iframe. It is free, with no sign-up:

```html
<iframe src="https://sandymusiclab.com/tools/online-metronome/?embed=1" width="100%" height="640" style="border:0" loading="lazy" title="Online Metronome"></iframe>
<p><a href="https://sandymusiclab.com/tools/online-metronome/">Online Metronome</a> by Sandy Music Lab</p>
```

## Contributing

Bug reports and pull requests are welcome. Please open an issue first for bigger changes.

## Attribution & Embedding

If you host, fork, or embed this tool, please keep the visible attribution link to the original live page on my site. When you embed it in an iframe, add this credit below the iframe:

```html
<p><a href="https://sandymusiclab.com/tools/online-metronome/">Online Metronome</a> by David Sandy, originally published on <a href="https://sandymusiclab.com/">sandymusiclab.com</a>.</p>
```

## License

MIT. See [LICENSE](LICENSE). If you use it on a public page, a credit link is appreciated.

---

Made by [Sandy Music Lab](https://sandymusiclab.com). More free tools for guitarists and musicians: [sandymusiclab.com/tools](https://sandymusiclab.com/tools/).

## More from David Sandy

- [Sandy Music Lab](https://sandymusiclab.com/): guitar lessons, music resources and free tools
- [David Sandy Official](https://davidsandyofficial.com/): free browser games and business tools
