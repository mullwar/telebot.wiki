You can add modifier to process data, before passing to event.

```
bot.mod('message', data => {
  let msg = data.msg;
  if (msg.text) {
    msg.text = '📢 ' + msg.text;
  }
  return data;
});
```

This code adds emoji to every `text` message.

## TeleBot modifiers:

- **message** - process every message (including `InlineQuery`, `ChosenInlineResult` and `CallbackQuery`)
- **update** - process update data (bunch of messages)

---

**Read next:** [Modules](https://github.com/kosmodrey/telebot/wiki/Modules)
