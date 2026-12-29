# Trivia night

A carrom-styled quiz game for 2 to 12 players or teams, played on one shared screen. Five quizzes of 60 questions, two Who am I? quizzes of clues (24 and 30 questions), and a buzzer round, all in `index.html`. There is no build step.

- **Play:** https://shikhar-diwali-party.onrender.com/trivia/
- **Host view:** open `?host=1#answers` on the host's phone and enter the code from the game's top bar. The answer to each question shows as soon as it is picked.

Scores and names are saved only in the browser you play in.

The answer key is hidden from players, not secured: anyone who reads this repo or the page source can find the answers.

- **Buzzer round:** after Set 2, players scan the QR code on the screen (`buzz.html`) and tap their team number. The quickest reaction wins.

## How the phones stay in sync

The game, the host's phone and the buzzers talk through two free public MQTT relays, `broker.emqx.io` and `broker.hivemq.com`. They send question positions, team numbers and reaction times, never names or answers. If neither relay can be reached, the board game and the full answer key still work, but the buzzers don't.

`mqtt.min.js` is [MQTT.js](https://github.com/mqttjs/MQTT.js) 5.10.1 and `qrcode.js` is [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4, both MIT licence.

## Hosting

Served from the `trivia` folder of this repo by the same Render static site as the Diwali invite.
