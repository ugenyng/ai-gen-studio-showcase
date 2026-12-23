<p align="center"><img src="docs/media/logo.png" width="112" alt="AI Gen Studio logo"></p>
<h1 align="center">AI Gen Studio</h1>
<p align="center">Run image and video generation in batches, with a spending cap on every run.</p>
<p align="center">My own product, June to September 2026. This page shows what it does and how it is built. The source code is private.</p>

<p align="center"><a href="docs/media/demo.mp4"><img src="docs/media/demo.gif" width="720" alt="AI Gen Studio demo: the studio, the model catalog, the queue with a budget cap and frame review"></a></p>
<p align="center"><a href="docs/media/demo.mp4">Watch the 23-second video with sound</a></p>

AI Gen Studio is a workspace for people who make ad creatives and need many versions, not one lucky shot. You bring reference images or a source video, choose a model, build a batch and set the most you want to spend. Then you review the results frame by frame.

## What it does

### Studio

![The studio with source images, a video open at frame 234, and a strip of grabbed frames](docs/media/studio.webp)

- **Start from references.** Set a base image, add references, and generate one version or a batch.
- **Step through video by the frame.** Trim a clip, grab the exact frame you need as JPEG or PNG, and use it as the next reference.
- **Get help with prompts.** A prompt assistant, built on Hermes Agent, works from your images and your instructions.
- **Take everything with you.** Download the grabbed frames as a ZIP and export the results.

### Video Lab

![Video Lab with the input form on the left, the result in the middle and the queue on the right](docs/media/videolab.webp)

- **One form for every model.** The form is built from the model's own list of settings, so a new model does not need a new screen.
- **Batches.** Combine source images with prompts, and each pair becomes a job in the queue.
- **Parallel jobs.** Run up to six WaveSpeed jobs at once. On your own GPUs, jobs are spread across the servers you connect.
- **A spending cap.** A run does not start if its estimate is above your cap. The app checks the cap again before each job.

### Models

![The model catalog with search, categories and starting prices](docs/media/catalog.webp)

- **WaveSpeed:** image and video models from the WaveSpeed catalog, with an estimated price before you run.
- **Your own GPUs:** ComfyUI running on Modal, with idle GPUs switched off automatically when the server supports it.

### Review and control

- **Mark each clip** good or bad and leave a comment.
- **Track spending** for images and video in one place.
- **Sign in by email** with a one-time code, so only the people you list get in.

## How it is built

I built the app on my own time, while producing ad creatives for work. In September 2026 I deployed it on a client's server and completed the handover.

| Part | What it does | Built with |
|---|---|---|
| Interface | Studio, Video Lab, model catalog and review | HTML, CSS, JavaScript |
| Desktop app | Runs the same interface and server on a Mac | Electron |
| Server | Jobs, queue, spending checks, sign-in | Node.js, Express |
| Hosted models | Sends jobs to image and video models | WaveSpeed API |
| Own GPUs | Runs ComfyUI workflows on H100 GPUs | ComfyUI, Modal |
| Prompt assistant | Writes prompts from images, keyframes and reviewed examples | Hermes Agent |
| Batch toolkit | Runs video batches and builds review pages | Python, FFmpeg |

Two problems I had to solve:

- **Wrong GPU costs.** The tracker reported only a third of what the GPUs really cost. I found and fixed the error, because a spending cap is useless with wrong numbers.
- **Idle GPUs.** A rented GPU costs money while it waits. I added automatic shutdown for idle ones.

## Good to know

- **Where it runs:** as a desktop app on a Mac with Apple silicon, or on a server and in the browser.
- **Language:** the app's interface is in Russian. The video and screenshots show an English demo with sample data.
- **Generation costs money.** The app works with your own WaveSpeed account or GPU server, and the provider bills you directly.
- **Your files leave your computer when you generate.** Images, video and prompts go to the provider you choose.
- **Prices in the video and screenshots are examples** from September 2026. The $0.74 clip is a single measured run on a rented H100 GPU. Providers change their prices.

## What is in this repository

This is the project page. Cloning it gives you the page, not the app.

| File or folder | What it is |
|---|---|
| `README.md` | This description |
| `LICENSE` | The terms: all rights reserved |
| `.gitignore` | Keeps macOS system files out of Git |
| `docs/index.html` | The project page |
| `docs/.nojekyll` | Tells GitHub Pages to serve the page as it is |
| `docs/media/` | The logo, banner, screenshots and demo video |

To open the page on your computer, you need Git and a browser. There is nothing to install and no keys to enter.

```sh
git clone https://github.com/ugenyng/ai-gen-studio-showcase.git
cd ai-gen-studio-showcase
open docs/index.html
```

`open` is a macOS command. On Windows use `start docs\index.html`, and on Linux use `xdg-open docs/index.html`.

## License

Copyright © 2026 Yevhenii Zubov. All rights reserved. This is not open-source software. See [LICENSE](LICENSE).

Made by [Yevhenii Zubov](https://lucianforseti.vercel.app). Questions about how it works: [Telegram](https://t.me/lucianforseti).
