# 灯火寻喵 / Meowlight / ともしび子猫

点亮一盏盏灯，带小猫回家。

一款画线连连看解谜小游戏：连起两盏相同的灯笼，线走过的格子会一直亮着。用这些灯光铺一条路，让猫妈妈走到走丢的小猫身边。

共 2 章 20 关，没有时间限制，手机和电脑的浏览器都能玩。支持中文、英文和日文。

**English:** Match two lanterns with a line, and every tile it crosses stays lit. Use the light to build a path so each mama cat can reach her lost kitten. 20 levels in 2 chapters, no timer, plays in any modern browser. Available in Chinese, English and Japanese.

**日本語：** 同じ灯籠を線でつなぐと、通ったマスに灯りが残ります。その光で道を作り、ママ猫を迷子の子猫のもとへ届けるパズルゲームです。全2章20ステージ、時間制限なし。中国語・英語・日本語に対応しています。

## 玩法

- 按住一盏灯笼，拖到另一盏**相同的灯笼**上松手，这一对就会点亮。
- 线只能横着或竖着走，**最多拐两次弯**，不能穿过其他灯笼和猫。
- 可以从**棋盘外圈**绕过去，但外圈不会留下灯光。
- 妈妈只能沿上下左右相连的亮格走。光路接通小猫，就过关了。
- 有的关卡有两三位妈妈，各找各的孩子，**光路可以共用**。
- 第二章有**河流**：线可以过河，但水面留不住光。只有**莲花灯**带着荷叶，连起来会在水上铺出一条路。
- 每关有步数限制，可以随时撤销、重玩或看提示。

找回的小猫会住进“猫咪图鉴”。进度保存在当前浏览器里。

## 语言

第一次打开时按浏览器语言显示，不支持的语言显示英文。可以在开头画面左上角切换，选择会被记住。

所有文字都在 `index.html` 的 `TEXT` 里。要增加一种语言，照着抄一份译文，再在 `LANGS` 里加一行。

## 本地运行

不需要安装依赖，也不需要构建，用浏览器打开 `index.html` 即可。

也可以启动一个本地服务器，然后访问 <http://localhost:8000>：

```bash
python3 -m http.server 8000
```

## 部署到 GitHub Pages

1. 把仓库推送到 GitHub。
2. 打开仓库的 **Settings → Pages**。
3. **Source** 选 **Deploy from a branch**，分支选 `main`，目录选 `/ (root)`，点 **Save**。
4. 等一两分钟，访问 `https://<用户名>.github.io/<仓库名>/`。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `index.html` | 完整的游戏，包含画面、关卡、文字、音乐和代码 |
| `apple-touch-icon.png` | 添加到手机桌面时显示的图标 |
| `.nojekyll` | 让 GitHub Pages 跳过 Jekyll 处理，直接发布文件 |
| `.gitignore` | 只跟踪必要的文件，其余一律忽略 |

## 技术

原生 HTML、CSS 和 JavaScript，画面是 SVG，音乐和音效由 Web Audio API 实时合成。唯一的外部资源是 Google Fonts 的标题字体（ZCOOL KuaiLe、Fredoka、Mochiy Pop One），加载不到时会自动换成系统字体。
