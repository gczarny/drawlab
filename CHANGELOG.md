# Changelog

All notable changes to DrawLab are documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and version numbers are explained in the [README](README.md#versions).

## [1.0.1] - 2026-12-24

### Fixed

- Draw updates are checked more strictly. A draw dated before the one stored before it is refused, and a new draw that a source sends in a broken form is noticed at once instead of staying missing until a later check.
- A file of the app that could not be found is no longer kept by the browser for a year.
- The gap test of randomness now expects at least five gaps in its last cell too. This matters only for a game that draws more than half of its numbers. No game on the site does, so no result changes.

## [1.0.0] - 2026-12-23

The first public release.

### Added

- Draw history of Lotto, Lotto Plus, Mini Lotto, Multi Multi, Kaskada, Ekstra Pensja, Ekstra Premia and Eurojackpot, updated after every draw.
- Statistics of each game: how often each number was drawn, how long ago it last came up, sums and pairs.
- Tests of randomness of the stored draws, each with an explanation of how it was computed.
- Prediction models (hot, cold, overdue, weighted by frequency, machine learning), compared with random tickets. Predictions are saved before their draw and scored after it.
- My tickets: tickets saved in the browser, compared with every past draw, and saved to a file or loaded from one.
- Generator of random tickets that avoids combinations many people pick.
- Installable app that works offline.
- Privacy policy and terms of use.
