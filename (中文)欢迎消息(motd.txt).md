# 欢迎消息 (MOTD)

TShock 提供了比默认 Terraria 体验更好的，可配置的"欢迎消息"(MOTD) 系统。"欢迎消息"会在用户运行 `/motd` 命令或首次加入服务器时显示给用户。您可以通过调整 `tshock` 配置文件夹中的 `motd.txt` 文件（位于 `config.json` 附近）来配置此功能。您也可以在服务器运行时使用 `/reload` 命令重新加载此配置文件。

默认的欢迎消息是这样的：

```text
Welcome to [c/ffff00:%map%] on [c/7ddff8:T][c/81dbf6:S][c/86d7f4:h][c/8ad3f3:o][c/8ecef1:c][c/93caef:k] for [c/55d284:T][c/62d27a:e][c/6fd16f:r][c/7cd165:r][c/89d15a:a][c/95d150:r][c/a4d145:i][c/b1d03b:a].
[c/FFFFFF:Online players (%onlineplayers%/%serverslots%):] [c/FFFF00:%players%]
Type [c/55D284:%specifier%][c/62D27A:h][c/6FD16F:e][c/7CD165:l][c/89D15A:p] for a list of commands.
```

以下标记可在 MOTD 中使用：

* `%map%` - 当前地图的名称
* `%onlineplayers%` - 当前在线玩家数量
* `%players%` - 当前在线玩家的逗号分隔列表
* `%serverslots%` - 服务器上的槽位数量
* `%specifier%` - 命令标识符（例如 `/` 或 `.`）

此外，支持 Terraria 颜色代码。这些是括号中的 RGB 颜色。例如，`[c/FF0000:Red]` 将以红色显示单词"Red"。[Terraria 聊天标签](https://terraria.wiki.gg/wiki/Chat#Tags) 是客户端渲染的，这意味着即便后续添加了更多标签，也无需明确的 TShock 支持。
