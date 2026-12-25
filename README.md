# 桃源 · 豁然开朗

沿溪、舍舟、入山，在一片真正连续的三维田园中，走进陶渊明的《桃花源记》。

全文二十幕，可跟着朗诵一路游历；也可以只在五境之间自由走看。四季、天时、天气都按真实时间渲染，也可以手动切换。

封面提供「循文入境」和「自由观景」两个入口。阅读进度保存在当前浏览器，回访时可以接着上次的章节继续。导览中可拖动全文进度条，点「篇目」选幕或翻看手札，点左上角的题字返回封面。

## 线上地址

| | |
|---|---|
| 正式站 | <https://taohuayuanji.thewang.net/> |
| GitHub Pages 镜像 | <https://wifecooky.github.io/taohuayuanji/> |

两处都跟随 `main` 分支：

- 正式站由 **Cloudflare Pages** 的 git 集成托管，push 到 `main` 即自动构建上线。**配置在 Cloudflare 那一侧，仓库里没有对应文件**——别因为找不到 workflow 就以为没有部署。
- 镜像是 GitHub Pages，直接发 `main` 的根目录（legacy build，无构建步骤）。

## 本地运行

站点通过 HTTP 读取 `models/` 下的 glb。朗诵从录音第 36 秒起播，跳章和续读也需要音频定位。可用支持 HTTP Range 的静态服务器预览。

```sh
npx http-server@14.1.1 . -a 127.0.0.1 -p 8765 -c-1 --no-dotfiles -d false
# 然后打开 http://127.0.0.1:8765/index.html
```

静态文件可直接部署，无需构建。若朗诵只有前奏或进度条停在零秒，请检查本地服务器对 MP3 分段请求是否返回 `206 Partial Content`。

## URL 参数

| 参数 | 取值 | 缺省 |
|---|---|---|
| `season` | `spring` `summer` `autumn` `winter` | 按当前真实季节 |
| `hour` | `0`–`24` 的小数，如 `17.5` | 按当前真实时刻 |
| `sky` | `clear` `fog` `rain` `snow`（`snow` 只在落雪的季节生效，否则退回 `clear`） | `clear` |
| `shot` | `0`–`4`，对应缘溪行 / 桃林尽处 / 豁然开朗 / 阡陌人家 / 桑竹远山 | `2` |

例：`?season=winter&hour=6.5&sky=snow&shot=1`

## 目录

```
index.html   整个站点——HTML、CSS、three.js r140、全部场景代码
assets/      横屏与竖屏封面、题字字体子集及许可
vendor/      GLTFLoader.js、ez-tree.umd.js
models/      33 个 glb 植被与道具
audio/       溪水、林间鸟鸣、全文朗诵
```

## 第三方

- [three.js](https://threejs.org/) r140（MIT）——压缩后内联在 `index.html` 里；`GLTFLoader` 单独放在 `vendor/`
- [ez-tree](https://github.com/dgreenheck/ez-tree) — MIT，© 2024 Daniel Greenheck，见 `vendor/ez-tree.LICENSE`
- [Kenney Nature Kit](https://kenney.nl/assets/nature-kit) — CC0。glb 在运行时被重新着色成本页配色的平面着色几何体；文件缺失时道具会退化成体素占位，不会崩。
- [Ma Shan Zheng](https://github.com/googlefonts/mashanzheng) — 题字用字，许可见 [SIL OFL 1.1](assets/OFL-MaShanZheng.txt)。
