![Learning AI in Public](assets/banner.webp)

# Learning AI in Public

**A commoner's guide to learning AI: resources a non-technical person has actually used and found helpful, updated as I learn.**

English | [中文](README.zh-CN.md)

**What this is** - The companion to my video on how ordinary people learn AI. The video gives the path; this repo holds what you need at each step.

**Who it's for** - People who don't write code but want to build something with AI.

**The problem it solves** - AI news never stops, and it's hard to know what to read first or what to trust. Everything here is something I used on a real project. Follow people who actually build things, then go build.

**How to use it** - Start with "Start here" to find your stage, then dip into the toolbox below as you need it. Each entry is two sentences: what it is, and how I use it or who it's for. Where it matters, the entry ends with whether you need to write code. Things get in only once I've used them, and they leave too; the rules and the log are in [CHANGELOG.md](CHANGELOG.md).

## Contents

- [Start here](#start-here)
- [Understanding AI](#understanding-ai)
- [People Worth Following](#people-worth-following)
- [Skills & Tools](#skills--tools)
- [Communities](#communities)
- [Building Web Pages](#building-web-pages)

## Start here

Pick the stage you're at. Each step gives one or two starting points; watch or read them, then go make something. The part of the video each step matches is in brackets (to be filled in).

1. **Know what AI can and can't do** (video part _): watch [Karpathy's Deep Dive into LLMs](https://x.com/karpathy), and look up any word you don't know on [VibeHub](https://vibe-hub.org/)
2. **Start using it and make one small thing** (video part _): install [Claude Code](https://claude.com/claude-code) or [Codex](https://openai.com/codex), watch [Gary Chen's 40 minutes on Claude Code](https://www.youtube.com/watch?v=29F96QJEf6o), then grab a skill from [skills.sh](https://www.skills.sh/) and make it your own
3. **Make it look right** (video part _): see [Building Web Pages](#building-web-pages); use [Supabase](https://supabase.com/) when you need to store data
4. **Let AI do the work** (video part _): read [Understanding AI Agents](https://github.com/bojieli/ai-agent-book) first, then try [Grok Bot](https://x.com/bot) to set up a small team that works for you

## Understanding AI

Non-developers don't need to learn engineering from scratch, but we do need the key words and the basic principles. We often don't know what we don't know; fill that layer first and AI gets much easier to use.

- [Dictionary of AI Coding](https://github.com/mattpocock/dictionary-of-ai-coding) - AI coding jargon explained in plain English. One I keep coming back to
- [VibeHub](https://vibe-hub.org/) - An illustrated glossary of vibe coding terms, each going from how you'd say it to what it's called: a button changing color when your mouse moves over it is a "Hover" state. I skim a few whenever I have time to fill in my blind spots; there's also an "AI slop" guide listing tells like purple glows and emoji used as icons
- [Understanding AI Agents (深入理解 AI Agent)](https://github.com/bojieli/ai-agent-book) ⭐ Highly recommended - An open-source book by Bojie Li, with full text and PDF (in Chinese). Understand how agents work first, and using AI gets a lot smoother

## People Worth Following

A short list, on purpose: only people who actually build things and explain how. Each link goes to wherever that person is most worth reading, not necessarily GitHub.

- [Andrej Karpathy](https://x.com/karpathy) - OpenAI founding member and former head of AI at Tesla; he coined "vibe coding" in a post on X. Start with his YouTube video Deep Dive into LLMs like ChatGPT, LLMs explained for non-experts
- [Matt Pocock](https://github.com/mattpocock) - A well-known TypeScript educator now focused on teaching AI coding. His [skills](https://github.com/mattpocock/skills) are written for engineers, but the way he approaches projects is a great reference for non-developers too
- [Zara Zhang](https://github.com/zarazhangrui) - An AI tinkerer from a non-technical background, best known for [frontend-slides](https://github.com/zarazhangrui/frontend-slides) (web-based slides made by AI) and [codebase-to-course](https://github.com/zarazhangrui/codebase-to-course) (turns any codebase into an interactive course for non-technical learners). Also active on Xiaohongshu
- [Khazix - khazix-skills](https://github.com/KKKKhazix/khazix-skills) - An open-source skill collection by the author of the WeChat account "数字生命卡兹克" (Digital Life Khazix). Follow the account for the latest AI news (in Chinese)
- [Marty Cagan / SVPG](https://www.svpg.com/) - The source of much of Silicon Valley's product thinking; author of Inspired, Empowered and more. Before building anything with AI, get clear on what to build and for whom - these books cover that groundwork
- [Gary Chen](https://www.youtube.com/@garychenai) - A Chinese-language YouTube channel that explains Claude Code, Codex and skills to non-developers. Start with the 40-minute "everything you need to know about Claude Code" and the hands-on skills guide
- [课代表立正 (Lizheng)](https://www.lizheng.ai/) - Writes about how people work in the AI era and how to split work with AI (in Chinese). His public writing is packaged as [open-context](https://github.com/sunyuzheng/lizheng-open-context), which anyone can point an AI at and ask questions
- [Lauren Tan](https://x.com/poteto) - The engineer behind Grok Bot. The AI Engineer talk on handing work to a team of agents is where to start if you want to see what multi-agent collaboration actually looks like
- [Peter Yang](https://x.com/petergyang) - Practical AI tutorials and interviews for busy professionals. Same readers as this repo: not developers

## Skills & Tools

My approach: find something ready-made, download it, and adapt it. Much faster than writing from scratch.

- [Claude Code](https://claude.com/claude-code) - Anthropic's command-line AI assistant and my main tool: documents, web pages and small apps all get built in it. You need to open a terminal, not write code
- [Codex](https://openai.com/codex) - OpenAI's counterpart. I use it as a second opinion: both get the same brief and I merge the two answers
- [Grok Bot](https://x.com/bot) - An AI teammate on X that you can hand real work to. I used it to set up a small team that does research and drafting for me, following Lauren Tan's approach
- [skills.sh](https://www.skills.sh/) - A directory of popular agent skills. I browse it regularly and adapt whatever fits. No coding needed
- [ponytail](https://github.com/DietrichGebert/ponytail) - Gets AI to do more with less code. Less code, fewer bugs
- [taste-skill](https://github.com/Leonxlnx/taste-skill) - Gives AI good taste. No more generic template-looking pages
- [Supabase](https://supabase.com/) - A hassle-free backend platform that's a vibe coding staple: data, users, login and more. Has a free tier; let AI write the code
- [Mem0](https://mem0.ai/) - A memory layer for AI agents: context that persists across sessions and agents. Aimed at developers, but there's a Claude Code plugin you can just install
- [pptx2html-turbo](https://github.com/brnyxx/pptx2html-turbo) - Converts old PowerPoint files to HTML, which AI handles much better, so you can keep editing with AI afterwards. Has an online version; no coding needed
- Cloning a website, pick one:
  - [claude-skill-web-clone](https://github.com/Jane-xiaoer/claude-skill-web-clone) - A methodology: read the site's real source first, then rebuild, instead of letting AI guess
  - [ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) - A template: start cloning with one command

## Communities

Communities have a lot of material and a lot of noise, so I don't scroll them. I go in with a specific question, or let AI search them for me.

- [WaytoAGI](https://waytoagi.feishu.cn/wiki/QPe5w5g7UisbEkkow8XcDmOpn8e) - A very active Chinese AI community with tons of material, though quality varies. Let AI search it for you, or browse when you have time
- [鱼皮的 AI 知识库 (ai-guide)](https://github.com/liyupi/ai-guide) - A large open-source tutorial library for programmers (in Chinese). I read the Matt Pocock Skills and Superpowers write-ups in its tools section; the rest I look up when needed

## Building Web Pages

AI gives you the average of the internet. It's a solid baseline, but it tends to look the same everywhere - the "AI look". To make something that feels like yours, your own taste has to do the choosing and steering. And taste can be trained: look at enough good work and it grows.

The README keeps three starting points. All 17 entries, and the order I work in, are on the topic page: [Building web pages: inspiration, components and motion](topics/web-design.md).

- [Curated](https://curated.design/) - High-quality company websites, filterable by style and industry. Each one links straight to the live site
- [Notion](https://www.notion.com/) - Mostly black and white, with big headlines, hand-drawn character illustrations and product screenshots as the main visual. A model for clean, no-frills product homepages
- [Magic UI](https://magicui.design/) - Restrained motion. Once a static page is done and needs animation, hand it to AI as a reference

## A note at the end

I'm not a technical expert, and I'm still learning AI.

Along the way, people who chose to share in public gave me the ideas and the nerve to build things I once thought were beyond me. That's why this repo exists: to pass on the path I took, the tools I used, and the resources that actually helped.

There will never be a final version. It changes as I learn and build.

If you find something worth sharing, tell me in [Issues](https://github.com/zlgan-spec/learning-ai-in-public/issues). If this repo helps, a Star is welcome, and so is passing it to a friend who is also figuring out AI. To talk, find me on X: [@RrrubyGan](https://x.com/RrrubyGan).

**You don't have to be an expert to start creating, or good enough to start sharing.**

Keep learning. Keep building. Share along the way.

— Ruby

## License

Content is licensed under [CC BY 4.0](LICENSE). Please credit the source when sharing.
