# DrawLab

> Draw history, statistics and openly scored prediction models for number lotteries.

**Website: [drawlab.org](https://drawlab.org)** in Polish, and [drawlab.org/en](https://drawlab.org/en/) in English

DrawLab is a free website about number lotteries. It shows the full draw history of each game, statistics and tests of randomness computed from that history, and prediction models whose results are checked in public after every draw against tickets filled in at random.

No method can change the odds of a draw. DrawLab shows what the numbers say, including when they say nothing.

## Games

Poland: Lotto, Lotto Plus, Mini Lotto, Multi Multi, Kaskada, Ekstra Pensja, Ekstra Premia and Eurojackpot.

## Features

### Draw history and statistics
Every draw of every game, with how often each number was drawn, how long ago it last came up, and which sums and pairs came up.

### Tests of randomness
Statistical tests of whether the stored draws look random. Every computed number comes with an explanation of how it was computed, using the numbers on the page.

### Models
Several ways of picking numbers: hot numbers, cold numbers, overdue numbers, numbers weighted by frequency, and machine learning. Each is compared with tickets picked purely at random. Every prediction is saved before its draw and never changed afterwards, and only predictions made before a draw are scored. We expect no model to do better than chance, and the ranking shows whether any does.

### My tickets
Save your numbers and see how many matches they would have had in every past draw. Your tickets stay in your browser. You can save them to a file and load them on another device.

### Generator
Draws a random ticket and rejects combinations that many people pick. This does not change the chance of winning, but when a prize is shared, fewer people should have the same numbers.

### Works offline
The site can be installed as an app and works without a connection, with the draws it has already loaded.

## Privacy

- No accounts, no cookies, no analytics, no ads and no third-party scripts.
- Your ticket numbers never leave your device. The server does not receive them.

The full privacy policy is at [drawlab.org/privacy](https://drawlab.org/privacy).

## Play responsibly

DrawLab is for adults only. Every draw is independent: the machine does not remember earlier results, so nothing from the past says what comes next. If gambling has become a problem for you, the Polish helpline is **801 889 880**.

DrawLab is not affiliated with Totalizator Sportowy or any other lottery operator. It sells no tickets and takes no bets. Only the results announced by the operator of a game are binding.

## Feedback

- **A bug or an idea:** open an [issue](../../issues/new/choose). Issues are public, so do not paste your ticket numbers or any personal data.
- **A security problem:** see [SECURITY.md](SECURITY.md). Do not open a public issue.
- **Anything else:** write to kontakt@drawlab.org.

## Support

DrawLab is free. If you find it useful, you can buy us a coffee at [drawlab.org/donate](https://drawlab.org/donate).

## Versions

Every release is listed in [CHANGELOG.md](CHANGELOG.md). Version numbers are MAJOR.MINOR.PATCH:

- **MAJOR:** results are no longer directly comparable with earlier ones, because the way they are scored changed or a fix changed numbers already shown. Or you may need to act: a tickets file that no longer loads, or a page address that is removed.
- **MINOR:** a new game, page or model, or a new version of a model.
- **PATCH:** fixes, texts and design, and updates of the software the site runs on.

A release with changes of more than one kind takes the highest. Every change to a model, or to how results are scored, is listed with its date.

## License

This repository holds documentation only. The website and its source code are proprietary. All rights reserved.
