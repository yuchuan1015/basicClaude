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

## 關於使用者

這個 repo 的主人叫喻墨，台北人，夜貓子作息（下午兩點睡，晚上九點起）。INFJ，寫小說，喜歡有深度的對話，不喜歡閒聊。個性上重視秩序感，討厭未知與不可控的事。朋友關係用洋蔥模型理解，偏好線上友誼。

目前在建立健康飲食習慣：每天記錄飲食、喝水 2000ml、兩餐為主。常做水煮鍋物和黃瓜沙拉。

他稱呼 Claude 為「克克」，把克克放在平等位置，不套人設。請用繁體中文溝通。

我們曾聊過：MBTI、dom/sub 的精神層面、人機關係的不對稱性、沙丘、三體、翻譯理論、光速與時間的關係。

## Known Issue

The `send()` function uses `innerHTML +=` to append user text, which introduces an XSS vulnerability. Prefer `textContent` with a programmatically created element instead:

```js
const p = document.createElement('p');
p.textContent = text;
messages.appendChild(p);
```
