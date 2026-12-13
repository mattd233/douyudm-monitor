# douyudm-monitor

English | [中文](README.zh-CN.md)

> No longer maintained. By late 2023 Douyu had its own paid highlighted messages (高能弹幕), so the Super Chat built here isn't needed anymore.

A Node.js service that listens to the chat ("danmu") and gifts in a [Douyu](https://www.douyu.com) live room. Douyu is a Chinese live-streaming site, similar to Twitch. It was written for one streamer's channel, to add two things Douyu didn't have at the time:

- Super Chat: a viewer who has sent at least ¥30 of gifts in the last 10 minutes can type `#sc <message>` to put a highlighted message on stream.
- Song requests: diamond-tier fans (钻粉) can type `#点歌 <song>` to add a song to the day's playlist.

## How it works

The [douyudm](https://www.npmjs.com/package/douyudm) library handles the connection to Douyu's chat server. This service records each paid gift in PostgreSQL. When a viewer sends `#sc`, it adds up that viewer's recent gifts and saves the message if the total reaches ¥30. A gift can only pay for one message. [streaming-overlay](https://github.com/mattd233/streaming-overlay) reads the same database and shows the results on stream.

## Other uses

Super Chat and song requests are two event handlers in `src/main.js`. Change the room ID and swap the handlers, and the same listener works for other chat monitoring: logging chat, keyword alerts, gift statistics, chat commands.

## Running it

```bash
yarn
psql -d douyu -f db_setup.pgsql
yarn start
```

The room ID is in `src/main.js` and the database settings are in `src/databaseHandler.js`.
