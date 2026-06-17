# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This repository contains a single self-contained static HTML page (`index.html`): a calculator for New Taipei City (新北市) elementary school teacher staffing quotas and weekly teaching-hour allocation (教師員額與排課節數計算器). There is no build system, package manager, or test suite — all HTML, CSS, and JavaScript live inline in `index.html`.

## Development workflow

- There are no build/lint/test commands. Edit `index.html` directly.
- To preview changes, open `index.html` in a browser directly, or serve the directory with any static file server (e.g. `python3 -m http.server`) and visit it.
- Verify changes by loading the page and exercising the `calculate()` flow (change inputs, click "▶ 開始計算", confirm the result cards/tables/key-result banner update correctly).

## Architecture

The page is structured as three parts within `index.html`:

1. **Inputs (cards)** — two input cards: per-grade class counts (`#g1`–`#g6`), and administrative staffing/parameters (主任/組長 counts, 外加合理教師員額, 導師每週授課節數 select `#homeroom_hrs`).
2. **Results (`#results`, hidden until calculated)** — three stat cards (total classes, legal teacher quota, total available subject-teacher count), two detail tables (staffing breakdown, weekly-hours breakdown), and a key-result banner showing the average weekly teaching load per subject teacher with a warn/ok state.
3. **`calculate()`** (in the `<script>` block) — the single function driving all computation and DOM updates. It reads inputs via `v(id)`, writes outputs via `set(id, val)`, and reveals result cards with a staggered fade-in (`show`/`.visible` class, `setTimeout` cascade). It runs once on page load and again on every "開始計算" click.

Key domain formulas encoded in `calculate()` (these are the load-bearing business rules — read them before changing related UI):
- 法定教師員額 (legal teacher quota) = `round(totalClass * 1.75)`
- 法定科任教師人數 = `legalQuota - homeroom - principal - director`
- 總科任教師人數 = `subjectLegal + extra`
- 每週節數需求依年級分段加權：一二年級 ×23、三四年級 ×29、五六年級 ×32
- 已分配節數 = 主任數×2 + 組長數×8 + 導師數×`homeroomHrs`（使用者可選 12–16）
- 科任負擔節數 = 總節數需求 − 已分配節數；平均科任節數 = 科任負擔節數 / 總科任教師人數
- Threshold: average subject-teacher load > 20 節/週 triggers the "warn" banner state; otherwise "ok".

When modifying calculations, keep `v()`/`set()` ids in the HTML and script in sync — element ids are the only link between the input cards, the result displays, and `calculate()`.
