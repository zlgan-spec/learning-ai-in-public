![Learning AI in Public](assets/banner.webp)

# Learning AI in Public

**普通人的 AI 学习指南：一个非技术背景的人实际用过、确实有帮助的资源，随我的学习持续更新。**

[English](README.md) | 中文

**这是什么** - 「普通人如何学习 AI」视频的配套资源。视频讲路径，这里放每一步要用的东西。

**给谁看** - 不会写代码、但想用 AI 做出点东西的人。

**解决什么问题** - AI 资讯多到刷不完，不知道先看什么、哪些靠谱。这里每条都是我在真实项目里用过的，只跟真正在做东西的人，看完就去动手。

**怎么用** - 先看「先看什么」找到自己的阶段，再按需翻下面的工具箱。每条两句：它是什么，我怎么用或适合谁；要不要会写代码，条目末尾会注明。用过才收，会进也会出，进出的规则和记录在 [CHANGELOG.md](CHANGELOG.md)。

## 目录

- [先看什么](#先看什么)
- [搞懂 AI](#搞懂-ai)
- [值得关注的人](#值得关注的人)
- [Skill 与工具](#skill-与工具)
- [社区](#社区)
- [做网页](#做网页)

## 先看什么

按你现在所处的阶段挑，每步只给一两个起点，看完就去动手。括号里是视频对应的章节（待填）。

1. **先知道 AI 能做什么、不能做什么**（视频第 _ 节）：看 [Karpathy 的 Deep Dive into LLMs](https://x.com/karpathy)，碰到不懂的词翻 [VibeHub](https://vibe-hub.org/)
2. **把 AI 用起来，先做一个小东西**（视频第 _ 节）：装一个 [Claude Code](https://claude.com/claude-code) 或 [Codex](https://openai.com/codex)，先看 [Gary Chen 讲 Claude Code 的 40 分钟](https://www.youtube.com/watch?v=29F96QJEf6o)，然后去 [skills.sh](https://www.skills.sh/) 拿一个现成的 skill 改成自己的
3. **让它做得像样**（视频第 _ 节）：做网页看[做网页](#做网页)那一栏，要存数据用 [Supabase](https://supabase.com/)
4. **让 AI 替你干活**（视频第 _ 节）：先读[《深入理解 AI Agent》](https://github.com/bojieli/ai-agent-book)懂原理，再试 [Grok Bot](https://x.com/bot) 搭一个替你做事的小团队

## 搞懂 AI

非研发不用从 0 系统学技术，但关键的词和原理得懂。很多时候我们不知道自己不知道什么，先补这一层，才能用好 AI。

- [Dictionary of AI Coding](https://github.com/mattpocock/dictionary-of-ai-coding) - 用大白话解释 AI 编程黑话。我会反复翻
- [VibeHub](https://vibe-hub.org/) - 图解 vibe coding 常用术语，每个词从"你会怎么说"讲到"它叫什么"，比如鼠标移上去按钮变色，叫 Hover。我有空就翻几个补盲区；另有一页「AI 味」清单，列了紫色发光、emoji 当图标这类 AI 页面的通病
- [深入理解 AI Agent](https://github.com/bojieli/ai-agent-book) ⭐ 强烈推荐 - 李博杰的开源书，含全文和 PDF。先懂 agent 的原理，再用 AI 会顺很多

## 值得关注的人

名单很短，只放真正在做东西、而且会把做法讲出来的人。链接给的是这个人最值得看的平台，不一定是 GitHub。

- [Andrej Karpathy](https://x.com/karpathy) - OpenAI 创始成员、前特斯拉 AI 负责人，"vibe coding"这个词就是他在 X 上提的。入门看他 YouTube 上的 Deep Dive into LLMs like ChatGPT，大模型讲给普通人听
- [Matt Pocock](https://github.com/mattpocock) - TypeScript 名师，现在专注 AI 编程教学。他的 [skills](https://github.com/mattpocock/skills) 虽然写给工程师，但做项目的思路对非研发很有参考价值
- [Zara Zhang](https://github.com/zarazhangrui) - 非技术背景的 AI 玩家，代表作 [frontend-slides](https://github.com/zarazhangrui/frontend-slides)（让 AI 做网页 PPT）和 [codebase-to-course](https://github.com/zarazhangrui/codebase-to-course)（把代码仓库变成给非技术同学看的互动课程）。小红书也有更新
- [卡兹克 khazix-skills](https://github.com/KKKKhazix/khazix-skills) - 公众号「数字生命卡兹克」作者开源的 skill 合集。追 AI 最新动态看他的公众号
- [Marty Cagan / SVPG](https://www.svpg.com/) - 硅谷产品方法论的源头，《启示录》《赋能》等书的作者。用 AI 做东西之前先想清楚做什么、给谁做，这套书补的就是这层基本功
- [Gary Chen](https://www.youtube.com/@garychenai) - 中文 YouTube 频道，把 Claude Code、Codex、skill 这些讲给非研发听。先看《关于 Claude Code 你需要知道的所有观念》和《Skill 实战教学》两支
- [课代表立正](https://www.lizheng.ai/) - 讲 AI 时代人怎么工作、怎么和 AI 分工。他把自己的公开内容做成了 [open-context](https://github.com/sunyuzheng/lizheng-open-context)，任何人都能拿去问
- [Lauren Tan](https://x.com/poteto) - Grok Bot 的开发者，AI Engineer 大会那场演讲讲的是怎么把工作交给 agent 团队。想知道多 agent 协作是怎么回事，从这场开始
- [Peter Yang](https://x.com/petergyang) - 写给忙碌职场人的实用 AI 教程和访谈，读者和这个仓库一样是非研发

## Skill 与工具

我的用法是先找现成的，下载后改成自己的版本，比从 0 写快。

- [Claude Code](https://claude.com/claude-code) - Anthropic 的命令行 AI 助手，我的主力工具，文档、网页、小工具都在里面做。要会打开终端，不用会写代码
- [Codex](https://openai.com/codex) - OpenAI 的同类工具。我拿它当第二意见：同一个方案让两边各出一份再合并
- [Grok Bot](https://x.com/bot) - X 上的 AI 队友，能分派真实工作。我用它搭了一个替我做调研和写稿的小团队，流程照 Lauren Tan 的做法
- [skills.sh](https://www.skills.sh/) - 热门 agent skill 目录。我会定期逛逛，看到合适的就拿来改。不用写代码
- [ponytail](https://github.com/DietrichGebert/ponytail) - 让 AI 用更少的代码做出更好的效果。少写代码就少出错
- [taste-skill](https://github.com/Leonxlnx/taste-skill) - 给 AI 装上"审美"。别再生成千篇一律的模板页面
- [Supabase](https://supabase.com/) - vibe coding 常用的省心后端平台，数据、用户、登录这些都能做。有免费额度，代码让 AI 写
- [Mem0](https://mem0.ai/) - 给 AI agent 加一层记忆，跨会话、跨 agent 都记得你。主要面向研发，Claude Code 有现成插件可以直接装
- [pptx2html-turbo](https://github.com/brnyxx/pptx2html-turbo) - 把旧 PPT 转成 HTML，HTML 对 AI 更友好，转完就能让 AI 接着改。有在线版，不用写代码
- 克隆网页二选一：
  - [claude-skill-web-clone](https://github.com/Jane-xiaoer/claude-skill-web-clone) - 方法论型，先读网页真实源码再复刻，不靠 AI 瞎猜
  - [ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) - 模板型，一条命令开始克隆

## 社区

社区信息多但杂，我不刷。有具体问题才去，或者让 AI 帮我在里面找。

- [WaytoAGI](https://waytoagi.feishu.cn/wiki/QPe5w5g7UisbEkkow8XcDmOpn8e) - 很活跃的中文 AI 社区，资料多但质量参差。适合让 AI 帮你检索推荐，或者有空上去逛逛
- [鱼皮的 AI 知识库](https://github.com/liyupi/ai-guide) - 面向程序员的开源教程库，内容很多。我看的是「工具实战」里 Matt Pocock Skills 和 Superpowers 两篇，其他按需查

## 做网页

AI 给的是互联网的平均值，能及格，但容易千篇一律、带 AI 味。想做出有自己风格的东西，得靠你的审美来挑、来定方向。审美是可以练的，多看好东西就会慢慢长出来。

这一栏首页只留三个起点，全部 17 条和我做视觉的顺序在专题页：[做网页：灵感、组件与动效](topics/web-design.zh-CN.md)。

- [Curated](https://curated.design/) - 高质量官网合集，可按风格和行业筛选。点进去就是真实在线的网站
- [Notion](https://www.notion.com/) - 黑白为主、大字标题、手绘小人插画，用产品截图当主视觉。想做简洁不花哨的产品首页，照它学
- [Magic UI](https://magicui.design/) - 动效很克制。静态页面做完、要加动效时丢给 AI 参考

## 写在最后

我不是技术专家，也还在不断学习 AI。

一路上，我从很多愿意公开分享的人那里获得了启发，也因此有机会做出一些过去以为自己做不了的东西。这也是我创建这个仓库的初衷：把自己走过的路、用过的工具、真正受益的资源分享出来。

这个仓库不会有最终版本，它会随着我的学习和实践不断演进。

如果你发现了值得分享的资源，欢迎通过 [Issues](https://github.com/zlgan-spec/learning-ai-in-public/issues) 告诉我。如果这个仓库对你有帮助，也欢迎 Star，或者分享给同样在探索 AI 的朋友。想聊聊的话，在 X 上找我：[@RrrubyGan](https://x.com/RrrubyGan)。

**不必成为专家才开始创造，也不必等到足够优秀才开始分享。**

Keep learning. Keep building. Share along the way.

— Ruby

## 许可

内容采用 [CC BY 4.0](LICENSE) 许可，转载请注明出处。
