# Interval

Can two spaces change what you recall? A pocket experiment compares nine digits in one line with three groups of three.

[Open Interval](https://winterlabs.srv1165436.hstgr.cloud/interval/) · [Watch the 46-second film](https://winterlabs.srv1165436.hstgr.cloud/interval/watch.html) · [Read the project notes](projects/interval/README.md)

[![Interval film poster](projects/interval/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/interval/watch.html)

Built for [NeuroQuest - Exploring the Science of the Mind](https://neuro-quest.devpost.com/). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/interval/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/interval/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py interval
```

To test the hosted app and film playback, run `python test/flows.py interval --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/interval/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/projects/interval/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/motion/interval) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/interval.mp4) or read the [captions](projects/interval/captions.vtt). The film’s SHA-256 digest is `3c7876730ef2d04b27011da46e40af156f24d705db7c86cb4bd7e9e1135cde15`.
