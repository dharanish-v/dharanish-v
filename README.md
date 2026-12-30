<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Dharanish V. I build software that does its work on your device.">
</picture>

These three projects do their main work where you run them. Servers come in only where they're needed: hifigram reads your music from Telegram, and Moonflow can sync your devices if you choose to sign in.

## [omni-compress](https://github.com/dharanish-v/omni-compress)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/compress-dark.svg">
  <img src="assets/compress-light.svg" width="100%" alt="Wide blocks squeezed into a small, dense strip">
</picture>

Compresses images and audio, and makes ZIP files, with one API for the browser and Node.js. It picks the fastest engine available: native web APIs, FFmpeg WebAssembly or the FFmpeg on your machine. In the browser it runs in Web Workers, so the page stays responsive.

**[Try the playground](https://dharanish-v.github.io/omni-compress/)** · [npm](https://www.npmjs.com/package/omni-compress) · `npm install omni-compress` · TypeScript

## [moonflow](https://github.com/dharanish-v/moonflow)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cycle-dark.svg">
  <img src="assets/cycle-light.svg" width="100%" alt="Moon phases across a 28-day cycle, with logged days and a predicted range">
</picture>

A private period tracker for iPhone that installs from the browser. It works fully offline and sends nothing unless you choose to sign in to sync your devices. Predictions are always shown as a range, backups are encrypted by default, and a second PIN opens an empty decoy.

**[Open the app](https://dharanish-v.github.io/moonflow/)** · React 19, TypeScript, Dexie

## [hifigram](https://github.com/dharanish-v/hifigram)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/spectrum-dark.svg">
  <img src="assets/spectrum-light.svg" width="100%" alt="Two sound spectrums: a real lossless file fades out, a fake one stops dead at a cutoff">
</picture>

Finds out which copy of a song is really the best. It reads the true bit depth and sample rate from a few hundred KB of each file, then checks the spectrum: real lossless audio fades out naturally, while a converted MP3 stops dead at a cutoff.

**[See how it works](https://github.com/dharanish-v/hifigram#readme)** · Python, SQLite, FFmpeg
