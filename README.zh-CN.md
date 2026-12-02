<p align="right"><sub><a href="./README.md">English</a> | 简体中文</sub></p>

<img src="assets/knowme.svg" width="40" height="40" alt="知我">

# 知我 · KnowMe

论文选读与翻译工具。本仓库维护官网和使用文档。

[官网](https://hackerchenzhuo.github.io/knowme-research-ai/) · [使用指南](https://hackerchenzhuo.github.io/knowme-research-ai/#guide) · [反馈与建议](https://github.com/hackerchenzhuo/knowme-research-ai/issues)

| 工具 | 用途 | 安装 |
|---|---|---|
| 知我论文雷达 | 按研究方向整理 arXiv 论文，查看证据，安排阅读优先级 | [Chrome 商店](https://chromewebstore.google.com/detail/aneomkhamcijmfmeeegocbknklflilof) |
| AI 翻译 | 划词或快捷唤起翻译，保留 Markdown 结构与个人译法 | [Chrome 商店](https://chromewebstore.google.com/detail/ggbnigoglmfkdfmjggiifmfoinncblgm) |

## 论文雷达

论文增长越来越快，先读与自己研究方向相关、更值得读的论文。

<p><img src="assets/radar-paper-arxiv-growth.png" width="100%" alt="论文图 1：(a) 2010 年至 2026 年 10 月 arXiv 全部论文与计算机主类（CS）论文的月投稿量，以及到 2030 年的模型延续线与三模型区间；(b) 2020–22 年拟合年增长 9.53%、2023–25 年 25.16%，2026 年 1–10 月实测同比增长 36.5%，以及 2025 与 2026 年 6–10 月的 CS 月投稿量。"></p>

*2026 年 1–10 月，arXiv 计算机主类投稿比 2025 年同期增长 36.5%（论文图 1）；虚线为模型延续，不是实测。*

- 选择研究专题，或自定义 arXiv 类目、英文关键词、日期范围和排除项。
- 结合相关性、时效与个人偏好安排选读顺序，展开查看作者与机构线索、评分构成和来源。
- 按论文标识合并重复记录，保留版本信息；检索缓存、收藏与设置保存在所选本地数据源：浏览器存储，或已连接的本地论文库。
- 在 arXiv 和 Google Scholar 页面查看已收录论文的标注，继续查找相关工作。

首次使用可先选 1–3 个专题，执行一次联网更新，再查看证据并收藏。之后可用「仅用缓存」重复筛选已保存的资料；获取新论文时再联网更新。常规检索与排序无需模型 API Key。

## AI 翻译

选中文字或使用快捷键唤起翻译，保留 Markdown 结构，并沿用个人术语与译法。安装后配置自己的模型连接即可使用；模型服务可能计费。

两款工具均可免费安装。更换设备或浏览器前，可先导出需要保留的数据；具体操作见[使用指南](https://hackerchenzhuo.github.io/knowme-research-ai/#guide)。

## 更新

论文雷达最新版本为 **1.4.3**，可安装版本以 Chrome 商店为准。1.4.3 让一作在 30 天内的相近论文合起来算一次阅读选择（作者信用加成与总分都按篇数分摊，最多按 3 篇计；只有最早一篇用于计算合作信用），并在「排除主题」里支持自定义关键词。评分以作者信用加权研究相关性，只有与本人身份绑定的作者计入信用，同名而未核实者不计分。1.4.2 识别换了单位的知名作者：论文所列单位与名录不同时，若署名中有两位共同作者也出现在此人更早的已核验论文上，按同一人计入作者信用；机构核验读取更多论文版式并补核当前页的论文；卡片新增「arXiv」按钮，机构标签不再显示 Tier。1.4.1 为机构技术报告单独定规则：集体署名的报告（如“Kimi Team”）中，名录所列单位与该机构一致的作者按已核验计入作者信用，单位不一致的同名者仍不计分；这类署名是机构名单，不再按署名位置和人数折算信用，至少按资深作者计。1.4.0 的作者信用来源加入 AMiner AI 2000（2026）与 CSRankings 头部 60 个 AI 院系的高产教员（最低一级；教员表在本机下载，不随扩展分发）；主题匹配区分论文自身贡献与顺带提及（单次顺带提及计 3/4，否定不计）；合作信用由已绑定作者传给合作者、最多两轮，按署名位置分享，只以封顶的小份额计入评分（单靠合作信用最多 ×1.21），署名中按作者信用由浅到深着色。论文的预声明检验显示，合作信用的预测力没有超过按活跃度匹配的随机种子，因此它仍是封顶的设计选择，而非已验证的信号。机构技术报告获得加成，时效衰减更慢；按研究方向刻画的机构画像在评分旁展示，不计入评分。独立 CLI 1.2.9 可从官网下载，具体用法见下方文档。

[更新记录](./CHANGELOG.md) · [论文雷达隐私](https://hackerchenzhuo.github.io/knowme-research-ai/radar-privacy.html) · [AI 翻译隐私](https://hackerchenzhuo.github.io/knowme-research-ai/privacy.html)


## CLI 与研究工具接入

[下载 KnowMe CLI 1.2.9（ZIP，801 KiB）](https://hackerchenzhuo.github.io/knowme-research-ai/assets/downloads/knowme-cli-1.2.9.zip)。需要 **Node.js 22.13 或更新版本**，无需 npm 安装；Chrome 扩展安装不会安装终端命令。

<p><img src="assets/radar-paper-research-loop.png" width="100%" alt="论文图 16：左侧是知我提供的内容，包括阅读方向与日期范围、标题摘要与标识、作者路径及其来源、机构语境；中间以 JSONL 交给智能体或研究者，完成检索、规划、运行与修订；右侧按参考价值、可复现性、时间与成本评估结果；虚线表示未来由评估结果回馈作者语境。"></p>

*知我在研究循环中的位置（论文图 16）：提供限定范围的证据与来源链接，由智能体或研究者决定规划、运行与修订；从评估结果回馈的虚线是未来工作。*

解压后可用附带的明确合成样例验证排名和 JSONL 输出。此包包含离线排名 CLI 与 JSONL 转 RAG 文档示例；不包含图导出或引用更新命令。环境要求与快速示例见[官网 CLI 说明](https://hackerchenzhuo.github.io/knowme-research-ai/en/radar/#cli)，完整操作见[英文 CLI 文档](README.en.md#local-cli)。

分数用于辅助阅读顺序，应结合来源与缺失证据状态查看。常驻服务复用图的测速不能直接套用于每次新启动的 CLI。
