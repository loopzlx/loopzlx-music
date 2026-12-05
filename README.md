# LOOPZLX Music

LOOPZLX 站内音乐托管仓库。音频通过 GitHub Pages 提供，主站播放器引用此处的绝对地址。

## 目录

```
audio/<slug>.m4a
```

- 命名：小写 + 连字符，与歌名对应（如 `next-to-you.m4a`）
- 编码：AAC 192k / 44.1kHz / 立体声，`+faststart`
- 单文件建议不超过 5MB

## 访问地址

```
https://loopzlx.github.io/loopzlx-music/audio/<slug>.m4a
```

## 加新歌

1. 文件放进 `audio/`
2. 到站点仓库 `js/app/audio-player.js` 的歌单里加一条，`src` 填上面的绝对地址

## 为什么单独建仓库

音频体积大，放在主站仓库会让每次部署都要重传几十 MB。独立仓库后，加歌不触发站点重新部署。
