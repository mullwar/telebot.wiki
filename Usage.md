Import `telebot` module and create a new bot object:

```js
const TeleBot = require('telebot');

const bot = new TeleBot({
  token: '-PASTEYOURTELEGRAMBOTAPITOKENHERE-',
  sleep: 1000, // How often check updates (in ms)
  timeout: 0, // Update pulling timeout (0 - short polling)
  limit: 100, // Limits the number of updates to be retrieved
  retryTimeout: 5000 // Reconnecting timeout (in ms)
});
```

*Replace `token` value to your [Telegram Bot API](https://core.telegram.org/bots#botfather) token key.*

To start getting updates, use ```bot.connect()```.

```js
bot.on('text', msg => {
  let fromId = msg.from.id;
  let messageId = msg.message_id;
  let firstName = msg.from.first_name;
  return bot.sendMessage(fromId, `Welcome, ${ firstName }!`, { reply: messageId });
});

bot.connect();
```

This code will send a "welcome" to every users `text` type message as a reply.

***[See more examples!](https://github.com/kosmodrey/telebot/tree/dev/examples)***

---

**Read next:** [Events](https://github.com/kosmodrey/telebot/wiki/Events)
