# 取色对照

主题色不是凭感觉调的，全部取自站点自己的「红」皮肤 `template/default/style/t1/style.css`（样式表头部标注为 `[name]红[/name]`，`[iconbgcolor]#BA350F[/iconbgcolor]`）。

## 站点原色 → 主题变量

| 用途 | 站点原值 | 浅色变量 | 暗色变量 |
|---|---|---|---|
| 页面底色 | `html { background:#FAF6ED }` | `--wc-chat-bg: #F8F1E4` | `--wc-chat-bg: #221B17` |
| 导航条 / 主按钮 | `#nv { background:#C00 }`、`.pgsbtn` | `--wc-accent: #C00000` | `--wc-accent: #D9483A` |
| 导航选中 / hover | `#nv li.a:#800`、`:hover:#600` | `--wc-accent-hover: #8A0000` | `--wc-accent-hover: #EE6353` |
| 浅色块 | `{SPECIALBG}:#FFECEC` | `--wc-accent-soft: #FFECEC` | `--wc-accent-soft: rgba(217,72,58,.2)` |
| 标题 / 图标砖红 | `#qmenu, .fl .bm_h h2 a: #BA350F` | `--wc-accent-2: #BA350F` | `--wc-accent-2: #E08A63` |
| 选中行 | `#uhd, #fjump_menu li.a a: #FFF9F9` | `--wc-list-active: #FFE7E2` | `--wc-list-active: #4A211B` |
| 分隔线 | `{SPECIALBORDER}:#FCC`、中性 `#CDCDCD` | `--wc-border: #EDE0CC` | `--wc-border: #32261E` |
| 正文 | `#000 / #333` | `--wc-text: #221A16` | `--wc-text: #EDE3D8` |
| 次要文字 | `#666` | `--wc-text-2: #5A4A40` | `--wc-text-2: #B3A294` |
| 弱化文字 | `#999` | `--wc-text-3: #7E6C5E` | `--wc-text-3: #8A7867` |

## 有意偏离站点的地方

1. **分隔线不用 `#FCC`**。站点把它用在小块描边（`.bmn`、`.pg a`）上没问题，但铺成整屏的栏间分隔会满眼粉线。改用同色系的暖中性 `#EDE0CC`，只保留粉调倾向。
2. **选中行不用实心红**。企业微信的选中会话是整块实心蓝，直接换成实心 `#C00` 在密集列表里像一排告警。改为站点自己的「浅底 + 深字」语言：`#FFE7E2` 底 + `#8A0000` 字，左侧一条 `#C00000` 竖线做锚点。
3. **暗色不是简单反色**。红在深底上会显脏，所以暗色的红整体提亮（`#D9483A`），并把中性色换成暖褐（`#221B17` / `#2E2520`），避免和红色打架。

## 明度阶梯

浅色下三栏从深到浅：导轨 `#F2E4CF` → 列表 `#FBF6EC` → 聊天 `#F8F1E4`，卡片与气泡纯白。这样白色气泡能浮在米黄画布上，而不是糊成一片白。

暗色下：导轨 `#191310` → 列表 `#1F1815` → 聊天 `#221B17` → 气泡 `#2E2520` → 卡片 `#26201B`，越靠内容越亮。

## 对比度实测

用 Edge 无头渲染后读 `getComputedStyle` 计算（WCAG 相对亮度）：

| 组合 | 对比度 |
|---|---|
| 正文 `#221A16` / 聊天气泡 `#FFFFFF` | 17.1 |
| 正文 / 列表底 `#FBF6EC` | 15.9 |
| 选中行文字 `#8A0000` / `#FFE7E2` | 8.6 |
| 主按钮白字 / `#C00000` | 6.5 |
| 侧栏选中 `#C00000` / `#FFECEC` | 5.7 |
| 暗色正文 `#EDE3D8` / 气泡 `#2E2520` | 12.2 |
| 暗色选中行 `#FFF1EA` / `#4A211B` | 12.5 |
| 暗色链接 `#F0796A` / 卡片 `#26201B` | 5.8 |

均高于 WCAG AA 的 4.5:1（正文）。
