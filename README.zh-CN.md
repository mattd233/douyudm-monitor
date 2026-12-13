# douyudm-monitor

[English](README.md) | 中文

> 已停止维护。到 2023 年下半年，斗鱼已经有了官方的付费留言「高能弹幕」，这里自制的 SC 用不上了。

一个 Node.js 服务，监听[斗鱼](https://www.douyu.com)直播间的弹幕和礼物。当初是给一个主播的直播间写的，补了两个斗鱼那时还没有的功能：

- SC：观众 10 分钟内送的礼物满 30 元，就可以发 `#sc <内容>`，留言会醒目地显示在直播画面上。
- 点歌：钻粉发 `#点歌 <歌名>`，歌会加进当天的歌单。

## 工作原理

连接斗鱼弹幕服务器的部分交给 [douyudm](https://www.npmjs.com/package/douyudm) 库。这个服务把收到的付费礼物记进 PostgreSQL。观众发 `#sc` 时，把这位观众最近送的礼物加起来，够 30 元就存下这条留言。一份礼物只能换一条留言。[streaming-overlay](https://github.com/mattd233/streaming-overlay) 读同一个数据库，把结果显示到直播画面上。

## 其他用途

SC 和点歌只是 `src/main.js` 里的两个事件处理函数。换掉房间号和处理逻辑，同一套监听可以拿来做别的弹幕监控：存弹幕、关键词提醒、礼物统计、弹幕指令。

## 运行

```bash
yarn
psql -d douyu -f db_setup.pgsql
yarn start
```

房间号写在 `src/main.js`，数据库配置在 `src/databaseHandler.js`。
