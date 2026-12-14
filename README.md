# jz的分身

追踪**行业大 V 的个人博客与深度访谈**的自动阅读流，主题聚焦商业分析。

只收两类内容：

- **个人博客** —— 署名个人的博客和 newsletter，不收机构号和媒体
- **采访** —— 对这些人的深度访谈，主要是访谈类播客

GitHub Actions 定时抓取，可选地用 Claude 生成中文摘要并判断是否值得细读，结果发布成网页。

**[→ 在线阅读](https://z2099714553-crypto.github.io/jz-/)**（需先按下面的步骤开启 GitHub Pages）

## 它做什么

每 3 小时跑一次：

1. `scripts/fetch.py` 抓取 `feeds.yml` 里的所有源，增量合并进 `data/posts.json`
2. `scripts/summarize.py` 给新文章生成中文摘要、要点和主题词，并判断 `worth_reading`
3. `scripts/render.py` 渲染 `docs/index.html` 和本页下方的最新列表
4. 变更提交回仓库

已经生成过的摘要永不重算 —— 每篇文章只花一次钱。

## 启用步骤

### 1. 开启 GitHub Pages

仓库 **Settings → Pages → Source** 选 **Deploy from a branch**，分支选 `main`，目录选 `/docs`。
免费版 Pages 要求仓库是 public。

### 2. 中文摘要（可选，默认关闭）

**默认不生成摘要，整套东西零成本运行** —— 抓取、去重、网页、README 全都照常，
只是每篇文章显示「摘要待生成」，英文源保持英文标题和原文摘录。

想要中文摘要就加一个 secret：**Settings → Secrets and variables → Actions → New repository secret**

| 名称 | 值 |
|---|---|
| `ANTHROPIC_API_KEY` | 在 [console.anthropic.com](https://console.anthropic.com/) 申请 |

加了之后每轮自动给新文章生成中文摘要、要点和「是否值得读」判断。
同一页面的 **Variables** 标签（不是 Secrets）可以调：

| 变量 | 默认 | 说明 |
|---|---|---|
| `SUMMARY_MODEL` | `claude-opus-5` | 换成 `claude-haiku-4-5` 成本约为 1/5 |
| `MAX_SUMMARIES_PER_RUN` | `25` | 每轮最多处理多少篇，成本的硬上限 |
| `SUMMARY_BACKEND` | 自动 | 设成 `none` 可强制关闭摘要 |

## 保留期

超过 **90 天**的文章会在每轮抓取时从 `data/posts.json` 清掉，防止库无限增长。
用仓库变量 `RETENTION_DAYS` 可以改（比如 `180` 表示留半年）。

没有发布时间的文章按抓取时间算，不会因为缺字段而永远留着。

按当前每天约 3.2 篇的更新速度，90 天保留期意味着库稳定在 **300 篇上下、约 3 MB**，
不再继续增长。

按每天约 30 篇新文章估算：Opus 5 约 $15–20/月，Haiku 4.5 约 $3–4/月。
每轮实际花费会打印在 Actions 日志里。

> **关于免费摘要**：GitHub Models 曾经是可行的免费方案（Actions 内置 token 即可调用），
> 但该服务已于 2026-07-30 彻底关停，现在请求返回 `410 github_models_retirement_brownout`。
> 相关代码已移除，不要再尝试。

### 3. 手动跑一次

**Actions → 更新阅读流 → Run workflow**。第一次会回溯最近 45 天的文章。

## 管理订阅源

编辑 `feeds.yml`。每个源必须标 `type: blog`（个人博客）或 `type: interview`（采访）。

地址有三种写法，播客推荐用后两种 —— 播客的 RSS 托管方五花八门，靠猜命中率很低，
但 Apple 的公开接口能直接给出准确地址：

```yaml
  - name: 某人的博客
    url: https://example.com/feed        # 直接写 RSS 地址
    type: blog

  - name: 某访谈节目
    apple_id: 1634356920                 # Apple Podcasts 的节目 ID,自动解析
    type: interview

  - name: 另一档节目
    apple_search: 节目名称                # 按名字搜索,取第一个结果
    type: interview
```

用 `apple_search` 时，解析到的节目名会记进 `data/health.json`，可以核对有没有匹配错节目。

停用某个源用 `enabled: false`，不用删掉 —— **停用后它此前抓到的文章也会自动从库里清掉**。

每轮抓取的结果记在 `data/health.json`，Actions 的运行摘要页会列出失败的源。连续失败 3 次以上的源会在网页顶部标出来。

中文公众号（刘润、42章经等）没有官方 RSS，需要自建 RSSHub 才能抓 —— 见 [docs/SOURCES.md](docs/SOURCES.md)。

## 本地运行

```bash
pip install -r requirements.txt
python scripts/fetch.py
ANTHROPIC_API_KEY=sk-ant-... MAX_SUMMARIES_PER_RUN=3 python scripts/summarize.py
python scripts/render.py
open docs/index.html
```

## 最新文章

<!-- POSTS:START -->
*更新于 2026-12-14 00:55 UTC*

**[Dealing with robots and existential risk (from the comments)](https://marginalrevolution.com/marginalrevolution/2026/12/dealing-with-robots-and-existential-risk-from-the-comments.html?utm_source=rss&utm_medium=rss&utm_campaign=dealing-with-robots-and-existential-risk-from-the-comments)**  
`Tyler Cowen` · 5 小时前  

**[Sunday assorted links](https://marginalrevolution.com/marginalrevolution/2026/12/sunday-assorted-links-594.html?utm_source=rss&utm_medium=rss&utm_campaign=sunday-assorted-links-594)**  
`Tyler Cowen` · 7 小时前  

**[Ridicule is a Feature](https://www.notboring.co/p/ridicule-is-a-feature)**  
`Packy McCormick` · 10 小时前  

**[A grounding conversation on what AI is not changing \| Jeff Patton](https://www.lennysnewsletter.com/p/a-grounding-conversation-on-what)**  
`Lenny Rachitsky` · 11 小时前  

**[Questions that are increasingly asked](https://marginalrevolution.com/marginalrevolution/2026/12/questions-that-are-increasingly-asked.html?utm_source=rss&utm_medium=rss&utm_campaign=questions-that-are-increasingly-asked)**  
`Tyler Cowen` · 11 小时前  

**[What I’ve been reading](https://marginalrevolution.com/marginalrevolution/2026/12/what-ive-been-reading-300.html?utm_source=rss&utm_medium=rss&utm_campaign=what-ive-been-reading-300)**  
`Tyler Cowen` · 18 小时前  

**[Glumlot is really pretty good](https://marginalrevolution.com/marginalrevolution/2026/12/glumlot-is-really-pretty-good.html?utm_source=rss&utm_medium=rss&utm_campaign=glumlot-is-really-pretty-good)**  
`Tyler Cowen` · 1 天前  

**[Nvidia’s Unwind](https://www.netinterest.co/p/nvidias-unwind)**  
`Marc Rubinstein` · 1 天前  

**[🧠 Community Wisdom: Feeling underwater after a promotion to director, recruiting B2B research participants, posting about a layoff on LinkedIn, and more](https://www.lennysnewsletter.com/p/community-wisdom-feeling-underwater)**  
`Lenny Rachitsky` · 1 天前  

**[Saturday assorted links](https://marginalrevolution.com/marginalrevolution/2026/12/saturday-assorted-links-590.html?utm_source=rss&utm_medium=rss&utm_campaign=saturday-assorted-links-590)**  
`Tyler Cowen` · 1 天前  

**[The internal OpenAI model has studied economics](https://marginalrevolution.com/marginalrevolution/2026/12/the-internal-openai-model-has-studied-economics.html?utm_source=rss&utm_medium=rss&utm_campaign=the-internal-openai-model-has-studied-economics)**  
`Tyler Cowen` · 1 天前  

**[20VC: $100M ARR in Under 12 Months: Inside Factory's Enterprise Sales Playbook \| How to Close Bigger Deals & Hire Elite Sales Reps \| The Questions Sales Reps Are Too Scared to Ask But Crucial with Marcello Gallo, CRO @ Factory](https://thetwentyminutevc.libsyn.com/20vc-100m-arr-in-under-12-months-inside-factorys-enterprise-sales-playbook-how-to-close-bigger-deals-hire-elite-sales-reps-the-questions-sales-reps-are-too-scared-to-ask-but-crucial-with-marcello-gallo-cro-factory)**  
`Harry Stebbings` · 1 天前  

**[Are multi-agent systems excessively bureaucratic?](https://marginalrevolution.com/marginalrevolution/2026/12/are-multi-agent-systems-excessively-bureaucratic.html?utm_source=rss&utm_medium=rss&utm_campaign=are-multi-agent-systems-excessively-bureaucratic)**  
`Tyler Cowen` · 1 天前  

**[I Hated GPT-6.2. GPT-6.3 Astra Changed My Mind.](https://www.lennysnewsletter.com/p/i-hated-gpt-62-gpt-63-astra-changed)**  
`Lenny Rachitsky` · 2 天前  

**[AI review of local laws (from my email)](https://marginalrevolution.com/marginalrevolution/2026/12/ai-review-of-local-laws-from-my-email.html?utm_source=rss&utm_medium=rss&utm_campaign=ai-review-of-local-laws-from-my-email)**  
`Tyler Cowen` · 2 天前  

<!-- POSTS:END -->
