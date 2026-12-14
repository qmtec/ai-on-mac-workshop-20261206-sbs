# AI on Mac 工作坊 · 2026-12 学生作品下载

2026-12-14「AI on Mac · 跑通你的 AI 工作流程」线下工作坊的学生作品归档，共 **25 件**，按三个实践方向分类。

作品源码、介绍和截图均由参与工作坊的学生完成，这里提供每个作品的完整下载包，供教学展示与交流使用。

## 下载

进入 **Releases** 页面下载：

<https://github.com/qmtec/ai-on-mac-workshop-20261206-sbs/releases/tag/works-2026-12>

每个作品一个 zip，文件名与作品一一对应：

```text
a-fitmate.zip                 FitMate · 健身小助手
a-yicheng.zip                 一程 · 旅行预算规划
a-shiwuwu.zip                 十五五规划 · 学习平台
a-tangyin.zip                 唐音小筑 · 唐诗三百首
a-naiawa.zip                  奶蛙大调查 · 奶蛙宇宙立案处
a-minsheng.zip                民生小观察 · 上海社区笔记
a-zhiwen.zip                  知温智测 · 天气穿搭助手

b-67-restaurant.zip           67餐厅 · 汉堡经营
b-about-nicole.zip            About Nicole · NIKI
b-sbs-creative.zip            青春造物 · 上海商学院校园文创平台
b-travel-routes.zip           全国旅游路线攻略
b-mountain-ranch.zip          山地牧场 · 微缩场景
b-planet-archive.zip          星球展示集 · COSMOS ARCHIVE
b-stock-monitor.zip           盯盘监控工作台 · A股/港股
b-bamboo-dash.zip             竹林侠影 · Wuxia Dash

c-check-ootd.zip              Check OOTD · AI 智能穿搭助手
c-worldbuilding-toolbox.zip   世界观设计工具箱
c-whats-for-dinner.zip        今日吃什么 · 智能饮食推荐
c-sideplan-online.zip         副线online · 课余计划
c-minesweeper.zip             扫雷大冒险
c-travel-community.zip        旅游攻略 · 旅行社区
c-reading-assistant.zip       智能阅读助手
c-department-store.zip        百货大楼服装经营
c-movie-assistant.zip         观影助手 · 今晚看什么
c-canteen-queue.zip           食堂智能叫号
```

## 三个方向

- **A 资料变智库**（7 件）：把一堆资料收进一个能问答、能标出处的地方
- **B 作品分享站**（8 件）：把手上的东西做成一个能发链接的网站
- **C 兴趣工具箱**（10 件）：一个能解决具体问题的本地工具

## 每个 zip 里有什么

```text
作品名/
├─ 作品介绍.md      作品说明与 200 字以内介绍
├─ 作品说明.txt     打开方式与分类说明
├─ 截图/            官网展示用的截图
└─ 作品源码/        各作品自己的文件结构
```

## 打开方式

### A 资料变智库

双击 `启动.command`。

- 第一次被 macOS 拦截时：右键 →「打开」
- 黑色终端窗口是本地服务，不要关闭；浏览器会自动打开页面
- 第一次提问需要在页面弹窗里填写 API Key，截图时使用的临时 Key 已清空
- 需要 macOS + Python 运行环境，zip 内已包含 `system/runtime`

### B 作品分享站

双击 `index.html`，或在浏览器中打开。

- 纯静态页面，不需要安装依赖
- 部分作品使用 Three.js / Canvas，建议使用较新的 Chrome、Safari 或 Edge

### C 兴趣工具箱

双击 `Start.app`。

- 第一次被 macOS 拦截时：右键 →「打开」，或在「系统设置 → 隐私与安全性」中放行
- `Start.app`、`web/`、`data/` 必须放在同一个文件夹里
- 数据保存在本机 `data/app.db`，不上传

## 说明

- B 组「上海商学院校园文创平台」中的校园、团队、成员头像为 AI 生成的示意素材，用于补齐原站失效外链；正式对外使用前请替换为学校与团队授权的实拍照片。
- 所有作品仅供工作坊教学展示与交流使用，版权归各作品作者所有；如需转载、商用或二次改编，请联系作者或活动组织方。
- 部分作品使用千问 / DashScope API，运行前需要自行准备可用的 API Key。

## 相关

- 活动介绍与作品截图：由活动组织方另行维护的展示页
- 作品清单与截图索引：`作品资料/catalog.json`（在活动归档中）

---

活动：AI on Mac · 跑通你的 AI 工作流程  
时间：2026-12-14  
组织：qmtec
