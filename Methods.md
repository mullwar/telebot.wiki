## TeleBot methods:

#### `on(<events>, <function>)`

Handles events.

#### `event(<event>, <data>)`

Invokes the event handlers.

#### `mod(<name>, <fn>)`

Add data modifier.

#### `runMod(<names>, <data>)`

Run data modifiers.

#### `keyboard([array of arrays], {resize, once, selective})`

Creates `ReplyKeyboardMarkup` keyboard `markup` object.

#### `button(<location|contact>, <text>)`

Creates `KeyboardButton` button.

#### `inlineButton(<text>, {url|callback|inline})`

Creates `InlineKeyboardButton` button object.

#### `answerList(<inline_query_id>)`

Creates `answerInlineQuery` answer list object.

#### `connect()`

Start pulling updates.

#### `disconnect(<message>)`

Stop pulling updates.

## Telegram methods:

TeleBot use standard [Telegram Bot API](https://core.telegram.org/bots/api#available-methods) method names.

#### `getMe()`

A simple method for testing your bot's auth token.

#### `answerQuery(<answerList>)`

Use this method to send `answerList` to an inline query.

#### `getFile(<file_id>)`

Use this method to get basic info about a file and prepare it for downloading.

#### `sendMessage(<chat_id>, <text>, {reply, markup, notify})`

Use this method to send text messages.

#### `forwardMessage(<chat_id>, <from_chat_id>, <message_id>, {notify})`

Use this method to forward messages of any kind.

#### `sendPhoto(<chat_id>, <file_id|path|url|buffer|stream>, {caption, fileName, reply, markup, notify})`

Use this method to send photos.

#### `sendAudio(<chat_id>, <file_id|path|url|buffer|stream>, {fileName, reply, markup, notify})`

Use this method to send audio files, if you want Telegram clients to display the file as a playable voice message.

#### `sendDocument(<chat_id>, <file_id|path|url|buffer|stream>, {caption, fileName, reply, markup, notify})`

Use this method to send general files.

#### `sendSticker(<chat_id>, <file_id|path|url|buffer|stream>, {fileName, reply, markup, notify})`

Use this method to send `.webp` stickers.

#### `sendVideo(<chat_id>, <file_id|path|url|buffer|stream>, {caption, fileName, reply, markup, notify})`

Use this method to send video files, Telegram clients support `mp4` videos (other formats may be sent as `Document`).

#### `sendVoice(<chat_id>, <file_id|path|url|buffer|stream>, {fileName, reply, markup, notify})`

Use this method to send audio files, if you want Telegram clients to display the file as a playable voice message.

#### `sendLocation(<chat_id>, [<latitude>, <longitude>], {reply, markup, notify})`

Use this method to send point on the map.

#### `sendVenue(<chat_id>, [<latitude>, <longitude>], <title>, <address>, {foursquare, reply, markup, notify})`

Use this method to send information about a venue.

#### `sendContact(<chat_id>, <number>, <firstName>, <lastName>, { reply, markup, notify})`

Use this method to send phone contacts.

#### `sendAction(<chat_id>, <action>)`

Use this method when you need to tell the user that something is happening on the bot's side.

#### `getUserProfilePhotos` as `getUserPhoto(<chat_id>, {offset, limit})`

Use this method to get a list of profile pictures for a user.

#### `getFile(<file_id>)`

Use this method to get basic info about a file and prepare it for downloading.

#### `kickChatMember` as `kick(<chatId>, <user_id>)`

Use this method to kick a user from a group or a supergroup.

#### `unbanChatMember` as `unban(<chatId>, <user_id>)`

Use this method to unban a previously kicked user in a supergroup.

#### `editMessageText` as `editMessage({chat & message|inline}, <text>)`

Use this method to edit text messages sent by the bot or via the bot (for inline bots).

#### `editMessageCaption` as `editCaption({chat & message|inline}, <caption>)`

Use this method to edit captions of messages sent by the bot or via the bot (for inline bots).

#### `editMessageReplyMarkup` as `editMarkup({chat & message|inline}, <markup>)`

Use this method to edit only the reply markup of messages sent by the bot or via the bot (for inline bots).

#### `answerCallbackQuery` as `answerCallback(<callback_query_id>, <text>, <show_alert>)`

Use this method to send answers to callback queries sent from inline keyboards.

#### `setWebhook(<url>, <certificate>)`

Use this method to specify a url and receive incoming updates via an outgoing webhook.