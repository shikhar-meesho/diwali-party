# Trivia night

A carrom-styled quiz game for 2 to 12 players or teams, played on one shared screen. Five quizzes of 70 questions, three New Year quizzes of 65 questions, with a two-question Double trouble round and ×2/×3 multipliers (two per player per game), in popular formats (emoji, odd one out, name 3 and more), and a buzzer round, all in `index.html`. There is no build step.

- **Play:** https://shikhar-diwali-party.onrender.com/trivia/
- **Host view:** open `?host=1#answers` on the host's phone and enter the code from the game's top bar. The phone shows each answer and works as a remote: pick coins, mark answers, pass, undo, correct scores and run the buzzer round.

Scores and names are saved only in the browser you play in.

The answer key is hidden from players, not secured: anyone who reads this repo or the page source can find the answers.

- **Buzzer round:** after Set 2, players scan the QR code on the screen (`buzz.html`) and tap their team number. The quickest reaction wins.

## How the phones stay in sync

The game, the host's phone and the buzzers talk through two free public MQTT relays, `broker.emqx.io` and `broker.hivemq.com`. They send question positions, scores, settings, button presses, team numbers and reaction times, never names or answers. Anyone who knows the five-letter code can use the host view. If neither relay can be reached, the board game and the full answer key still work, but the buzzers don't.

`mqtt.min.js` is [MQTT.js](https://github.com/mqttjs/MQTT.js) 5.10.1 and `qrcode.js` is [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4, both MIT licence.

## Hosting

Served from the `trivia` folder of this repo by the same Render static site as the Diwali invite.
