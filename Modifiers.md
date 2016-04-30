You can add modifier to process data before passing it to event.

```js
bot.mod('text', data => {
  let msg = data.msg;
  msg.text = `📢 ${ msg.text }`;
  return data;
});
```

This code adds emoji to every `text` message.

## TeleBot modifiers:

- **property** - mod from properties
- **updateList** - list of updates in one request
- **update** - every update
- **message** - process any type of message
- **\<type\>** - specific type of message (*text, voice, document, photo, sticker, video, contact, location* or *venue*)

---

**Read next:** [Modules](https://github.com/kosmodrey/telebot/wiki/Modules)
