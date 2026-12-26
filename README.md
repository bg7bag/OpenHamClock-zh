# OpenHamClock-zh — OpenHamClock 简体中文汉化

[OpenHamClock](https://github.com/accius/openhamclock) 简体中文汉化包。界面文字全量翻译，共 2,568 条，与上游 `en.json` 键一一对应，不缺条、不多条。上游自带的简体文件只有 710 个键，大半界面回退英文；本包把缺的补齐并重译。

Simplified Chinese translation for OpenHamClock: all 2,568 interface strings, key-for-key with upstream `en.json`. A Traditional Chinese file (`zh-TW.json`) is also included.

简体中文汉化：BG7BAG（https://bg7bag.com）

## 内容

- `zh.json` — 简体中文语言文件，2,568 条
- `zh-TW.json` — 繁体中文语言文件，2,568 条（见下方说明）
- `GLOSSARY.md` — 本汉化用到的业余无线电术语对照表，每条译法注明出处

CQ、QSO、DX、FT8、DMR、APRS 等业余无线电通用缩写保留英文，国内火腿日常就是这么用的。译法有出处的按出处，没有出处的在术语表里标明，不冒充定译。欢迎提 issue 指正。

## 安装（简体中文）

上游已经注册了简体中文，换一个文件就行，不用改代码：

1. 按上游说明克隆并安装 OpenHamClock：
   ```bash
   git clone https://github.com/accius/openhamclock.git
   cd openhamclock
   ```
2. 用本仓库的 `zh.json` 覆盖上游的语言文件：
   ```bash
   cp /path/to/OpenHamClock-zh/zh.json src/lang/zh.json
   ```
3. 按上游文档构建运行（`npm install` 后 `npm run dev`，或上游提供的其他方式；已经构建过的重新构建一次）。
4. 打开界面，在设置里把语言选为「简体中文」。

本包基于上游 `main` 分支 2026-12-26 前后的版本制作（`en.json` 2,568 键）。上游以后加新条目时，缺的键会自动回退英文，不会报错；本包会跟进更新。

繁体中文：仓库另附 `zh-TW.json`，上游未注册该语言，需要的人把文件放进 `src/lang/` 并在 `src/lang/i18n.js` 里注册 `zh-TW` 后即可使用。

## 术语表与出处

`GLOSSARY.md` 只收本汉化实际涉及的术语。这份翻译有一部分是我自己翻的。不确定的术语，我逐条查出处：法规、题库、已出版译著里谁曾经这么翻。查不到出处的，术语表里标暂定。不瞎猜。

Part of this translation is my own work. For terms I was not sure about, I checked where each rendering had been used before — in regulations, question banks and published translations. Where I found no source, the glossary marks it provisional. I did not guess.

使用本术语表或引用本翻译，请注明出处 BG7BAG（bg7bag.com）。
If you use this glossary or quote this translation, please credit BG7BAG (bg7bag.com).

## 致谢与协议

- OpenHamClock 作者：Chris K0CJH 及上游贡献者；原版 HamClock 作者 Elwood Downey WB0OEW。
- 本汉化是独立语言包，不修改上游主程序；装不装、用不用，由使用者自己决定。
- 协议 MIT，与上游一致，见 `LICENSE`。上游版权不变；简体中文汉化：BG7BAG。
