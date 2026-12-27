# 音频 / Audio

这个文件夹现在放着七首已经接好的录音：第一幕的小镇主题曲 + 六处点歌位的歌曲。
它们已经在 `src/config.js` 的 `TOWN_THEME` 与 `SONGS` 里配置好，重新 `pnpm build` 后即可播放。

The seven recordings wired into the scene live here (one town theme + six song spots).
`src/config.js` points at them; a failed load still falls back to the built-in synth DEMO.

## 曲目与来源 / tracks & sources

| 用途 | 文件 | 曲目 / 歌手 | 来源 |
| --- | --- | --- | --- |
| 第一幕主题（循环） | `town-theme-merry-christmas.mp3` | Merry Christmas (Instrumental) — Background Music Lab | 网易云音乐 id `3321340028`，92 s |
| 01 旋转木马 | `01-carousel-cardigan.mp3` | Cardigan — Nancy Kwai（歸綽嶢） | Bilibili 公开音频 `BV1rfDLYjEDc`，3:52 |
| 02 窗边卡座 | `02-window-yuki-no-hana.mp3` | 雪花 / 雪の華 — 中島美嘉 | 网易云音乐 id `29715440`，专辑 *TEARS (ALL SINGLES BEST)* |
| 03 炉边沙发 | `03-fire-city-of-stars.mp3` | City of Stars — Ryan Gosling / Emma Stone | 网易云音乐 id `1931538473`，专辑 *Jazz Chill* |
| 04 钢琴旁 | `04-piano-merry-christmas-mr-lawrence.mp3` | Merry Christmas Mr. Lawrence — 坂本龍一 | 网易云音乐 id `492999917`，专辑 *1996 (Re-Mastered)* |
| 05 吧台 | `05-bar-see-you-again.mp3` | See You Again — Wiz Khalifa / Charlie Puth | 网易云音乐 id `513531601`，专辑 *Nostalgic Love Songs* |
| 06 唱片角 | `06-records-wish-pool-greek-girl-live.mp3` | 许愿池的希腊少女（国乐无双第 1 期 Live）— 王菀之 | Bilibili 公开现场 `BV1FbbZ66EVn`，裁出 0:00–4:12 |

说明：

- 网易云上 Cardigan（Nancy Kwai）与王菀之《许愿池的希腊少女》国乐无双现场版为 VIP 曲目，
  匿名访问只能拿到试听 / 404，无法下载完整版；因此这两首暂时取自 Bilibili 的公开完整版录音
  （Cardigan 约 68 kbps AAC 源，现场版同为低码率公开录像音轨）。
  如果你希望改成网易云 / QQ 音乐的原版，把登录后导出的文件覆盖同名文件即可，无需改代码。
- 其余五首来自网易云音乐可直接匿名获取的版本；其中 City of Stars、See You Again 在网易云以合辑形式收录，
  坂本龍一为 1996 Re-Mastered 版。曲名、歌手与专辑以网易云元数据为准。
- 全部文件用 ffmpeg 统一转成 44.1 kHz 立体声 MP3 192 kbps，并做了响度归一化：
  小镇主题约 −19 LUFS，六首歌约 −15 LUFS；王菀之现场版前后静音已裁掉（只保留演唱段）。

## 位置对照 / spot map

| 序号 | 位置 | 所在场景 | 配置 key | 文件 |
| --- | --- | --- | --- | --- |
| 主题 | 雪夜小镇全景 | 第一幕 · 自动循环 | `TOWN_THEME` | `town-theme-merry-christmas.mp3` |
| 01 | 旋转木马 | 第一幕 · 雪夜小镇广场右前方 | `carousel` | `01-carousel-cardigan.mp3` |
| 02 | 窗边卡座 | 第二幕 · 咖啡厅左后拱窗 | `window` | `02-window-yuki-no-hana.mp3` |
| 03 | 炉边沙发 | 第二幕 · 咖啡厅右侧壁炉 | `fire` | `03-fire-city-of-stars.mp3` |
| 04 | 钢琴旁 | 第二幕 · 咖啡厅左中三角钢琴 | `piano` | `04-piano-merry-christmas-mr-lawrence.mp3` |
| 05 | 吧台 | 第二幕 · 咖啡厅右后吧台 | `bar` | `05-bar-see-you-again.mp3` |
| 06 | 唱片角 | 第二幕 · 咖啡厅右前留声机 | `records` | `06-records-wish-pool-greek-girl-live.mp3` |

> 第一幕未点歌时循环小镇主题曲；点木马（或在木马旁按 `E` 骑上去）时让位给 Cardigan，
> 停止 / 下马后再回到主题曲。推门进入咖啡厅会停掉主题曲，回到小镇后重新响起。

## 换成你的歌 / replace a track

1. 覆盖同名文件，或修改 `src/config.js` 中对应条目的 `src`（相对 `public/`，不要写 `public/`）。
2. 格式：浏览器可解码的 mp3 / m4a / wav / ogg 均可；`src` 留空或加载失败会回退到内置合成 DEMO。
3. 开发模式 `pnpm dev` 自动热更新；静态预览需要重新 `pnpm build`，刷新 <http://127.0.0.1:5178/>。
