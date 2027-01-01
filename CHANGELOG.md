# Changelog

All notable changes to DrawLab are documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and version numbers are explained in the [README](README.md#versions).

## [1.3.0] - 2027-01-01

### Added

- An English version of the site at drawlab.org/en/. A link in the header of every page opens the same page in the other language; the site does not remember the choice and does not follow the language of the browser. Dates and numbers on the English pages follow British usage. The privacy policy and the terms in English are translations, and the Polish versions bind. An installed app opens in Polish, and the same link switches it to English.

## [1.2.2] - 2026-12-31

### Fixed

- The generator of rarely picked combinations offers only Lotto, Mini Lotto and Eurojackpot, the games in which the prize of the highest tier is divided among the winners. In the other games the prizes are set amounts, so a combination that few people choose changes almost nothing there. The page says so.

## [1.2.1] - 2026-12-30

### Changed

- The catalog of games says for every game whether the prize of its highest tier is divided among the winners or is a set amount, as the operator's rules in force today say. The generator of rarely picked tickets will use it in the next release.

## [1.2.0] - 2026-12-30

### Added

- The files with the predictions of the models name the versions of NumPy and scikit-learn the models ran with, so anyone can repeat a run with them. A model keeps its version, and its live results, when these libraries are upgraded. Files published before stay as they were, and their hashes still match.

### Changed

- The test of the models against the past follows one plan, the same for every game and every model: a warm-up of 200 draws, then every later draw, training again every 50 draws, and 5 tickets for each draw. A test with other settings is never published. The models page shows the test against the past once it has been run with this plan.

## [1.1.0] - 2026-12-29

### Added

- The site offers to install itself as an app the first time the browser keeps it on the device. In Chrome, Edge and Samsung Internet the button opens the browser's own install dialog; on an iPhone or an iPad it shows how to add the site to the home screen. A button in the footer offers the same at any time. An installed app shows neither, and the offer replaces the notice that the site works offline.

### Changed

- When the sums of a game span a wide range, the chart of sums groups them into at most 40 bars, so each bar can be pointed at on a phone. The table under the chart still lists every sum, and pointing at a bar no longer draws the whole chart again.
- One name for the value that chance gives, "wartość oczekiwana" (expected value), on every page, and one word for a number that was drawn. The generator is now called "Generator rzadko wybieranych kombinacji": it picks combinations that few people choose, not combinations that are drawn less often.

### Fixed

- A p-value below 0.001 gets a sentence of its own on the randomness page, and the formula of the models ranking writes it as "< 0.001" instead of in words.

## [1.0.2] - 2026-12-28

### Fixed

- An app left open, such as one installed on a phone, now looks for a new version of the site every hour and when you come back to it. When data arrives in a newer format than the open version knows, the site offers its new version instead of asking for a reload that brought the old one again.
- The installed app asks the browser once more to keep its data, which browsers grant more readily to installed apps. The tickets page now says when Safari may delete the data of a site.
- Something that failed to load is loaded again when the connection comes back or the page is opened again, not only after the whole site is reloaded. A refresh that fails keeps what is already on screen.
- Saving the first ticket no longer waits for the browser's answer about keeping the data, and the answer is shown as soon as it comes.
- Loading tickets from a file checks the size of the file and the rules of each game before anything is added, and a file that cannot be read gets its own message. Editing a ticket names the numbers that its game no longer has, and saves the ticket without them.
- After a ticket is removed, generated tickets are saved or the preview of a file is closed, the keyboard focus moves to a sensible place, and confirmations are read out by screen readers.
- A very small number expected by chance is no longer shown as 0.0, and the settings of the models are written in a readable form.
- The ranking of the models names the version of a model that appears twice.
- The menu marks the home page as the current page only on the home page itself.
- A file of saved tickets stays available long enough for Safari to save it.

### Changed

- The browser keeps only the newest draws file of each game, and a limited number of prediction files, on the device.
- Draw histories are read faster, and the tickets page reads the saved tickets once after a change instead of several times.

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
