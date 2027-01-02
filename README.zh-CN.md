# Content Visual Studio 中文说明

[English](README.md) · [中文](README.zh-CN.md) · [更多开源工具](https://tuyujia.com.cn/acan/tools.html#repos)

基于哈希绑定与事实门禁的离线研究转稿件、审阅包与多端视觉契约工作台（默认拦截未核实候选材料，阻断对标样本冒充事实依据）。

## 30 秒看懂痛点

把一堆调研笔记做成口播稿、公众号长文或社交图文卡片时，最容易在“改稿和排版”环节出三类纰漏：

1. **未核实的候选摘录或对标样本滑入正稿**：调研阶段标为待核实的线索或仅作同行拆解的对标样本，在写稿时被当成已证实事实直接引用（`6ba362ec` 明确隔离需求对标样本与事实依据）。
2. **改稿意见与时间轴/配图脱钩**：口播改词、选段（Cue）决策和图文语义锚点（`data-semantic-id`）分散在不同文件，越改越对不上号。
3. **排版工具顺手越权发稿或写坏包目录**：脚本往安装目录乱写草稿缓存，甚至在未过隐私、口吻朗读（Human Voice）与字体对比度校验前就放行导出。

`content-visual-studio` 提供 **19 个职责隔离的离线 CLI**：全链路校验上游包 SHA-256，未核实路线显式锁死 `blocked` 事实门，审阅决策以只追加事件流落入显式工作区。

## 架构流程

```mermaid
flowchart LR
    A["上游研究包 / 离线候选包 (SHA-256 绑定)"] --> B{"事实与用途门禁 (拒未审候选 / 拒对标样本充证据)"}
    B -- "已核实 / 显式审阅草稿" --> C["稿件与事实卡投影 (content-studio-research / synthesis)"]
    C --> D["本地审阅包与选段历史 (content-studio-review · 只追加决策)"]
    D --> E["HTML / 微信版式与视觉排版契约校验 (content-studio-visual / visual-lock)"]
```

## 1 行真实入口命令

> 前置：`Python 3.11+`。克隆后安装，零外部兄弟仓即可跑通核心契约自检，并用内置 `fixtures/minimal-review/request.json` 生成受边界约束的本地审阅包：

```sh
git clone https://github.com/lightcoloror/content-visual-studio-oss.git && cd content-visual-studio-oss && python -m pip install -e . && content-studio-research --check-contract-only && content-studio-review build --request fixtures/minimal-review/request.json --allowed-root . --output .local/review-demo/page
```

## 适用场景与反例边界

- **适用场景**：把上游结构化研究结果（如 `question-research-poc-oss` 产物）安全投影为文章草稿、视频提纲、事实卡和本地审阅页；离线校验图文语义锚点、中文排版启发式规则与多媒介视觉锁定契约。
- **反例边界（Not a Fit）**：非联网 CMS 发布器或内置生图器；不捆绑私人写作风格包（`CONTENT_STUDIO_HUMAN_VOICE_ROOT` 缺失即 fail-closed）、字体或商业图库版权；源码留档回归清单详见英文主文档 [README.md](README.md)。

## 许可

本仓库采用 [Apache-2.0](LICENSE) 许可证，第三方声明见 [THIRD_PARTY_NOT_ICES.md](THIRD_PARTY_NOT_ICES.md)。

## 关于作者

我是[阿灿](https://tuyujia.com.cn/acan/)，一个学了 8 年中医、现在做保险经纪、业余时间用 AI 做软件的人。

如果你好奇我平时还折腾些什么，欢迎翻翻[我的开源工具箱](https://tuyujia.com.cn/acan/tools.html)。
