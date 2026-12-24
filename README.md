# 星芽学堂 · 童年小游戏学习乐园

把 12 款童年街机小游戏改造成手机竖屏教育小游戏，覆盖语文、数学、英语、地理、历史、生物、科学 7 个学科、50 个题库。纯静态 ES Modules，无构建步骤，打开即玩。

**在线体验：** https://xingya-academy.surge.sh/

## 独立游戏页面

每款游戏都有独立网址，打开即进入对应游戏，页内可切换学科题库并返回首页：

| 游戏 | 独立页面 |
| --- | --- |
| 青蛙过河 | https://xingya-academy.surge.sh/games/frog.html |
| 打地鼠 | https://xingya-academy.surge.sh/games/mole.html |
| 吃豆人 | https://xingya-academy.surge.sh/games/pacman.html |
| 小蜜蜂 | https://xingya-academy.surge.sh/games/bee.html |
| 打砖块 | https://xingya-academy.surge.sh/games/brick.html |
| 泡泡龙 | https://xingya-academy.surge.sh/games/bubble.html |
| 拼字方块 | https://xingya-academy.surge.sh/games/tetris.html |
| 贪吃蛇 | https://xingya-academy.surge.sh/games/snake.html |
| 连连看 | https://xingya-academy.surge.sh/games/match.html |
| 祖玛 | https://xingya-academy.surge.sh/games/zuma.html |
| 下100层 | https://xingya-academy.surge.sh/games/down.html |
| 知识扫雷 | https://xingya-academy.surge.sh/games/mines.html |

## 12 款游戏

| 游戏 | 玩法改造 | 代表题库 |
| --- | --- | --- |
| 青蛙过河 | 点写着正确答案的浮木，小青蛙跳一格 | 英语单词、成语补全、口算、国家首都 |
| 打地鼠 | 只敲符合题目要求的字 / 单词 / 算式 / 元素 | 偏旁识字、算式、类别单词、化学元素 |
| 吃豆人 | 吃掉写着正确答案的豆子，躲开幽灵 | 生物分类、地理、历史、科学常识 |
| 小蜜蜂 | 只打属于指定类别的敌机 | 生物分类、朝代归类、地理、英语 |
| 打砖块 | 球打中正确「答案」砖，消掉对应题目砖 | 古诗上下句、英语、科学、历史 |
| 泡泡龙 | 发射正确答案颜色的泡泡，三个正确答案相连消除 | 近义词、单词释义、数学 |
| 拼字方块 | 让带字母 / 偏旁 / 数字的方块拼成目标行或列 | 单词拼写、偏旁组字、算式 |
| 贪吃蛇 | 按正确顺序吃豆（如 秦 → 汉 → 唐） | 历史时间线、字母表、科学步骤、诗句 |
| 连连看 | 题目卡与答案卡配对连线 | 诗人称号、历史、地理、英语、科学 |
| 祖玛 | 瞄准写着正确答案的球，在轨道滚到终点前击中 | 数学、英语、语文 |
| 下100层 | 左右移动落到写着正确答案的平台 | 文学常识、数学、英语、科学、地理 |
| 知识扫雷 | 标出所有「不是质数 / 不符合条件」的雷 | 质数、生物、地理、历史、科学、英语、语文 |

## 功能

- 首页游戏选择、12 个独立游戏页面、每款游戏多学科题库切换、玩法说明与最佳成绩
- 得分、连击、生命 / 计时、进度条、关卡切换
- 答错弹出正确答案与一句话解析，可继续挑战
- 过关结算（星级、得分、准确率、最高连击）、学习报告、学科练习分布
- 触控优先：按钮、拖拽、滑动；同时支持键盘
- 统一视觉与音效，纯前端本地存储学习记录

## 本地运行

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署

- 已部署到 Surge：https://xingya-academy.surge.sh/
- 代码同步在 GitHub：`wangde2021-collab/xingya-academy`
- `.github/workflows/pages.yml` 可在仓库开启 Pages（Settings → Pages → Source 选 GitHub Actions）后自动部署到 GitHub Pages。
