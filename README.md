# Boojho to Jaanein

![Boojho to Jaanein](preview.png)

A Pakistani forehead guessing game for your phone. Hold the phone to your forehead while your friends give you clues. Tilt down if you get it, tilt up to pass.

There are 2,191 cards in 14 categories: cricket, history and legends, food and drink, places, famous names, dramas, films and TV, music, everyday life, brands and ads, sayings and memes, childhood and school, shaadi and festivals, Naseebo Lal and the stage, and Andar ki baat. "Everything" mixes them all.

## How it works

- Rounds last 60 seconds, 90 seconds or 2 minutes.
- Answer by tilting the phone or by tapping. On a laptop, use the arrow keys.
- A card that has come up stays hidden for 24 hours. You can reset one category or all of them at any time.
- Played cards and settings are saved only on your own phone.

## Running it

The whole game is one page, `index.html`, with nothing to install or build. Put these files on any static web host. Tilt needs an `https://` address, and iPhones ask for permission to use motion the first time.

To add it to an iPhone Home Screen, open the page in Safari, tap Share, then Add to Home Screen.

## Changing the cards

The cards are in `index.html`, in the list that starts with `const decks=[`. Each category is one line, with cards separated by `|`.
