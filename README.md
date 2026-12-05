# 金铲铲 S19 阵容站

一个**纯静态、零依赖**的单页站点：把思维导图变成了可点的网站，每个阵容都带英雄头像。
数据全部从 `data.js` 渲染，**换版本只改一个文件**。

```
site/
├── index.html            结构 + 样式 + 渲染逻辑（不用动）
├── data.js               ★ 所有阵容数据、版本号、更新日志
├── tft-s19-standalone.html  离线单文件版（build.py 自动生成）
├── tools/
│   ├── build.py          生成单文件版并同步到手机
│   ├── check.sh          看游戏版本 vs 本站版本 vs 服务器状态
│   ├── ensure.sh         拉起本地 8899 服务器
│   └── deploy_github.py  推到 GitHub Pages（api.github.com）
└── README.md             本文件
```

## 打开

- 手机上：用文件管理器点 `index.html`（Chrome / 夸克 / Edge 都能开）
- 电脑上：双击 `index.html`
- 局域网：在 `site/` 目录里跑 `python3 -m http.server 8000`，手机访问 `http://电脑IP:8000`

首屏会去 `ddragon.leagueoflegends.com` 取一次版本号，用来拼头像地址；
取不到就用文字牌（首字＋角色边框颜色）替代，**不影响阅读**。

## 更新到新版本（重点）

只改 `data.js`：

1. `patch` → 新版本名，`updated` → 日期
2. `changelog` 数组**顶部**加一条 `{ d:"日期", v:"v1.1", t:"改了什么" }`
3. `comps` 里改棋子 / 装备 / 节奏 / 注意点；新增阵容直接往数组里加一个对象
4. 保存 → 刷新页面，`index.html` 不用碰

英雄头像靠 `units[].en`（英文名）拼 URL：
`https://ddragon.leagueoflegends.com/cdn/<最新版本>/img/champion/<en>.png`
没有官方图的金铲铲原创弈子（如可酷伯、史密奇、拉露恩、男爵）把 `en` 写成 `null`，会自动显示文字牌。

角色字段 `r`：`C` 主C（金）`T` 主坦（蓝）`S` 副C（紫）`F` 功能（灰）。

## 自动检查与更新（已配置）

- 每天 12:30（手机时区），本机自动化任务会运行一次维护：
  1. `tools/check.sh` 对比「游戏最新版本」与 `data.js` 里的 `gameVersion`
  2. 有新版本 → 更新 data.js → `tools/build.py` 重建 → 同步到手机 → `tools/deploy_github.py` 推到公网 → 手机通知
  3. `tools/ensure.sh` 确认 127.0.0.1:8899 在线，挂了自动拉起
- 页面本身也会在每次打开时自动对比版本，过期就显示红条提示（不依赖服务器）
- 手动维护：改 `data.js` 后跑 `python3 tools/build.py`，再跑 `python3 tools/deploy_github.py`

## 长期访问地址

- **公网（推荐）**：https://chenqipu.github.io/tft-s19/
- 手机本机：http://127.0.0.1:8899
- 同一 WiFi 的电脑/平板：http://<手机IP>:8899
- 完全离线：`/sdcard/Download/DSH-Go/tft-s19-standalone.html`（单文件，含全部数据）

## GitHub 发布说明

- 仓库：https://github.com/ChenQiPu/tft-s19 （公开仓库）
- 推送走 `api.github.com` 的 Git Data API，不依赖 git push / github.com 直连
- token 存在本机 `~/.dsh/github-tft.token`（600 权限），仅本机使用，不会进仓库

## 发布到公网

把整个 `site/` 文件夹上传即可，任意静态托管都行：

- GitHub Pages：新建仓库 → 上传 `site/` 里的文件 → Settings → Pages → 选分支根目录
- Vercel / Netlify：直接拖文件夹进去
- Gitee Pages / 自己的 nginx：丢进去就能跑

## 想自动跟着版本更新？

静态站自己能做的有限，但可以加一条流水线：

1. 定时拉 Riot 的 TFT 数据（`raw.communitydragon.org/latest/cdragon/tft/zh_cn.json`）对比棋子/羁绊变化
2. 变了就提示我改 `data.js` 的对应段落（或半自动生成 diff）
3. 提交后 GitHub Pages 自动重新发布

这一步需要终端权限（跑脚本 / git push），当前会话里没开。
