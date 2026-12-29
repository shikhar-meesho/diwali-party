# Trivia night

A carrom-styled quiz game for 2 to 12 players or teams, played on one shared screen. Two quizzes, 12 themes, 120 questions and 24 tie-breakers, all in `index.html`. There is no build step.

- **Play:** https://shikhar-diwali-party.onrender.com/trivia/
- **Host view:** open `?host=1#answers` on the host's phone and enter the host code from the game's top bar. The answer to each question shows as soon as it is picked.

Scores and names are saved only in the browser you play in.

The answer key is hidden from players, not secured: anyone who reads this repo or the page source can find the answers.

## How the host view stays in sync

The game sends the position of the current question (never names or answers) through two free public MQTT relays, `broker.emqx.io` and `broker.hivemq.com`. If neither can be reached, the full answer key on the same page still works. `mqtt.min.js` is [MQTT.js](https://github.com/mqttjs/MQTT.js) 5.10.1, MIT licence.

## Hosting

Served from the `trivia` folder of this repo by the same Render static site as the Diwali invite.
