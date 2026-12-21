<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-banner-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-banner-zh.svg" />
    <img src="./assets/hero-banner-zh.svg" alt="vision-guard — 从合并历史提炼、经过压力测试的项目愿景" width="100%" />
  </picture>
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</p>

<p align="center">
  <a href="https://agentskills.io"><img alt="Agent Skills" src="https://img.shields.io/badge/Agent%20Skills-package-2F6F4E?style=flat-square" /></a>
  <a href="#运行条件"><img alt="Harness" src="https://img.shields.io/badge/harness-any-52525B?style=flat-square" /></a>
  <a href="./LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-52525B?style=flat-square" /></a>
</p>

---

你的仓库其实有价值观：它们藏在你合并过的两百个 PR 里，藏在你悄悄拒掉的功能里，藏在那个你从根上而不是从症状上修掉的 bug 里。
只是它们从没被写下来——于是每个贡献者、每个编码 agent、以及未来的你，都要从头再争论一遍。

`/vision` 是一个 [Agent Skill](https://agentskills.io)：它从你**真正合并过的东西**里挖出证据，把项目愿景起草成一份**可测试的验收策略**，再用一组只有你能回答的假设情境给它做压力测试——看似诱人却偏离使命的功能、原则之间的冲突、一步步滑坡的提议。
你在交互式审阅看板上逐张裁决，每个裁决背后的理由都会写回正文，直到这份愿景**单独拿出来**就足以判断一项改动该接受还是该拒绝。

| 特性 | 说明 |
| :--- | :--- |
| **证据优先** | 每条原则都引用真实合并的 PR 或 commit，空泛的工程美德一律不写；读不到历史就停下，绝不编造你的价值观。 |
| **压力测试，而非头脑风暴** | 每份愿景 8-12 个断层线假设，正反两方都做最强论证；如果你的答案能被猜到，这个问题就会被换掉。 |
| **自带审阅看板** | 包内附带样式表和看板模板，agent 只填空、不改样式：白纸黑字的排版，最新草稿始终完整可见，假设像一叠卡片逐张发出，裁决后翻到下一张。 |
| **唯一对齐面** | 评审只看这一份愿景（`VISION.md`，或 `STRATEGY.md` 的 Vision 小节）；看板记录只是临时产物，绝不和愿景一起提交。 |
| **只动自己那一节** | 写进 `STRATEGY.md` 时只改 Vision 小节，其余内容逐字不动；别处重复的表述只提议删除或改成指针，经你同意才改。 |

产出效果可以参考 [firstmate 的 VISION.md](https://github.com/kunchenguid/firstmate/blob/main/VISION.md)——正是用这套流程写成的。
完整的 agent 约定见 [`skills/vision/SKILL.md`](./skills/vision/SKILL.md)。

---

## 工作原理

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/pipeline-flow-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/pipeline-flow-zh.svg" />
    <img src="./assets/pipeline-flow-zh.svg" alt="/vision 流程图：学习范式、选定落点、挖掘证据、起草愿景、设计假设、看板裁决，最终得到作者批准的愿景文档" width="100%" />
  </picture>
</p>

1. **Pattern 学习范式**：先掌握愿景的固定结构——身份开场（"X 存在是为了……，它只拥有一件事：……"）、3-6 个原则小节、明确的非目标，以及一对"何时该接受 / 何时该拒绝"的测试。
2. **Target 选定落点**：在默认分支根目录找 `VISION.md`，没有就用 `STRATEGY.md` 的 Vision 小节（见下文"愿景写在哪里"）。
3. **Evidence 挖掘证据**：读 README、架构、测试纪律，再通过 `gh` / `gh-axi` 浏览作者合并的 PR（拿不到 PR 时退回默认分支的 git 提交历史），整理出一张"价值观 → 证据"的私有清单。
4. **Draft 起草愿景**：每一行都要能对应到证据清单，长度控制在 40-70 行，声明式现在时，不写路线图和营销腔。
5. **What-ifs 设计假设**：针对草稿的断层线提出 8-12 个具体改动提议，每个都引用它考验的那条原则，并把正反两方都论证到最强。
6. **Review 看板裁决**：通过 `npx -y lavish-axi` 打开审阅看板，你逐张裁决；agent 把每个裁决变成草稿里一处具名修改并回复变更记录，循环直到你批准。

如果仓库**已经有愿景**，流程进入**增量模式**：现有愿景就是已批准的基线，只针对它之后出现的新证据，逐条提出可以独立接受的修改，绝不另写一份竞争文档。
如果仓库里还留着 `VISION-ANSWERS.md` 这类答案文件，起草前会先把其中的理由并入愿景，然后删除该文件及所有指向它的链接。
agent 不会替你批准，也不会把沉默当成同意。

---

## 安装

```sh
# 全局安装（推荐）
npx skills add jiangan-code/vision-guard -g
```

以 [`npx skills`](https://github.com/vercel-labs/skills) 包的形式发布，安装后在 agent 里以 `/vision` 调用。

### 运行条件

- 能读取目标仓库及其历史：可用时通过 `gh` 或 `gh-axi` 读取已合并 PR，否则退回默认分支的 git 提交历史。
- 审阅看板运行在 [lavish-axi](https://www.npmjs.com/package/lavish-axi) 上，直接通过 `npx -y lavish-axi` 启动——无需安装；只有启动本身失败时才会报告阻塞。
- 任意 harness 均可：不依赖特定宿主的 agent 工具。

---

## 快速上手

```sh
# 在你的 agent 里、目标仓库目录下
/vision

# 或者指定仓库
/vision owner/repo
```

| 调用方式 | 示例 |
| :--- | :--- |
| 斜杠命令 | `/vision`（在仓库内）或 `/vision owner/repo` |
| 自然语言 | "帮我给这个项目写一份 vision" |

当你要求编写、完善或压力测试项目愿景、贡献验收标准时，agent 应当自动调用它。

---

## 愿景写在哪里

`/vision` 只看默认分支根目录下这两个文件名，自上而下，第一个命中即决定：

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/target-picker-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/target-picker-zh.svg" />
    <img src="./assets/target-picker-zh.svg" alt="愿景落点：VISION.md 已存在则写整个文件；只有 STRATEGY.md 则写其 Vision 小节；两者都没有则新建 STRATEGY.md" width="100%" />
  </picture>
</p>

- **`VISION.md` 已存在**：整个文件就是愿景文档；如果同时有 `STRATEGY.md`，只把它当背景证据读，不编辑、也不提修改建议。
- **只有 `STRATEGY.md`**：愿景是它的 `## Vision` 小节；没有这一节就在标题块之后、第一个其他 `##` 小节之前新增，其余内容不移动。
- **两者都没有**：新建 `STRATEGY.md`，只包含 `# {project} Strategy` 标题和 Vision 小节，不加 frontmatter。

写入 `STRATEGY.md` 时，草稿的标题整体降一级（`# Vision` 变成 `## Vision`），并在小节第一行写入 `<!-- vision: author-approved YYYY-MM-DD -->` 批准标记。
写入之前，agent 会逐条列出其他小节里与愿景重复的表述，给出最小改动（删除或改成一行指针），只应用你同意的那几条。

---

## 包结构

```
skills/vision/
  SKILL.md                   # 完整的 agent 约定，自包含
  assets/
    review.css               # 审阅看板的固定样式，原样使用
    review-template.html     # 看板模板；agent 只填空，不改样式
```

---

## 本地开发

```sh
# 编辑 skill
$EDITOR skills/vision/SKILL.md

# 本地冒烟测试：确认 skill 能被发现
npx skills add ./ -l

# 从当前检出安装
npx skills add ./ -g -y
```

README 里的动图是 `assets/` 下的 SVG（含 SMIL 动画），分简体中文 / 英文和浅色 / 深色四个版本，GitHub 会按访问者的主题自动切换。

---

## 致谢

本仓库基于上游开源项目 [vision](https://github.com/kunchenguid/vision)（[MIT License](./LICENSE)）整理构建，特此向原作者致谢。
