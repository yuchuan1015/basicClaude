# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a single-file static chat UI written in Traditional Chinese (zh-TW). There is no build system, no package manager, and no server-side code — the entire application is `index.html`.

## Running the App

Open `index.html` directly in a browser, or serve it with any static file server:

```bash
python3 -m http.server 8000
```

## Architecture

`index.html` is the entire application:

- `#messages` div — displays submitted messages appended as `<p>` elements
- `#input` text field — accepts user input
- `send()` function — reads the input, appends it to `#messages`, and clears the field

## Known Issue

The `send()` function uses `innerHTML +=` to append user text, which introduces an XSS vulnerability. Prefer `textContent` with a programmatically created element instead:

```js
const p = document.createElement('p');
p.textContent = text;
messages.appendChild(p);
```
