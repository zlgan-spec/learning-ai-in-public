# Tried and True AI

English | [中文](README.zh-CN.md)

I come from a non-technical background. Everything here is a public resource I've **actually used and found helpful** while building projects with AI. AI news never stops. My rule is fewer, better sources: follow people who actually build things, then go build - don't let scrolling eat the time for doing.

Each entry is two sentences: what it is, and how I use it or who it's for. Where it matters, the entry ends with whether you need to write code.

The list keeps growing. Star the repo to follow along, and feel free to recommend your favorites in [Issues](https://github.com/zlgan-spec/tried-and-true-ai/issues).

## Contents

- [People Worth Following](#people-worth-following)
- [Understanding AI](#understanding-ai)
- [Skills & Tools](#skills--tools)
- [Communities](#communities)
- [Web Design Inspiration](#web-design-inspiration)
- [UI Components & Motion](#ui-components--motion)

## People Worth Following

A short list, on purpose: only people who actually build things and explain how. Each link goes to wherever that person is most worth reading, not necessarily GitHub.

- [Andrej Karpathy](https://x.com/karpathy) - OpenAI founding member and former head of AI at Tesla; he coined "vibe coding" in a post on X. Start with his YouTube video Deep Dive into LLMs like ChatGPT, LLMs explained for non-experts
- [Matt Pocock](https://github.com/mattpocock) - A well-known TypeScript educator now focused on teaching AI coding. His [skills](https://github.com/mattpocock/skills) are written for engineers, but the way he approaches projects is a great reference for non-developers too
- [Zara Zhang](https://github.com/zarazhangrui) - An AI tinkerer from a non-technical background, best known for [frontend-slides](https://github.com/zarazhangrui/frontend-slides) (web-based slides made by AI) and [codebase-to-course](https://github.com/zarazhangrui/codebase-to-course) (turns any codebase into an interactive course for non-technical learners). Also active on Xiaohongshu
- [Khazix - khazix-skills](https://github.com/KKKKhazix/khazix-skills) - An open-source skill collection by the author of the WeChat account "数字生命卡兹克" (Digital Life Khazix). Follow the account for the latest AI news (in Chinese)
- [Marty Cagan / SVPG](https://www.svpg.com/) - The source of much of Silicon Valley's product thinking; author of Inspired, Empowered and more. Before building anything with AI, get clear on what to build and for whom - these books cover that groundwork

## Understanding AI

Non-developers don't need to learn engineering from scratch, but we do need the key words and the basic principles. We often don't know what we don't know; fill that layer first and AI gets much easier to use.

- [Dictionary of AI Coding](https://github.com/mattpocock/dictionary-of-ai-coding) - AI coding jargon explained in plain English. One I keep coming back to
- [VibeHub](https://vibe-hub.org/) - An illustrated glossary of vibe coding terms, each going from how you'd say it to what it's called: a button changing color when your mouse moves over it is a "Hover" state. I skim a few whenever I have time to fill in my blind spots; there's also an "AI slop" guide listing tells like purple glows and emoji used as icons
- [Understanding AI Agents (深入理解 AI Agent)](https://github.com/bojieli/ai-agent-book) ⭐ Highly recommended - An open-source book by Bojie Li, with full text and PDF (in Chinese). Understand how agents work first, and using AI gets a lot smoother

## Skills & Tools

My approach: find something ready-made, download it, and adapt it. Much faster than writing from scratch.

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

## Web Design Inspiration

AI gives you the average of the internet. It's a solid baseline, but it tends to look the same everywhere - the "AI look". To make something that feels like yours, your own taste has to do the choosing and steering. And taste can be trained: look at enough good work and it grows. Here's what I look at, and often hand straight to AI as references.

Once the PRD is settled and I move on to visuals, my order is: get the overall style → break down the page structure → note the details that can actually be built → start vibe coding.

**Find inspiration**

- [Dribbble](https://dribbble.com/) - A huge library of visual design. I often just paste a link and ask AI to use it as a reference
- [Awwwards](https://www.awwwards.com/) - Award-winning websites
- [Land-book](https://land-book.com/) - Landing page design gallery
- [SaaS Landing Page](https://saaslandingpage.com/) - SaaS landing pages only
- [Supahero](https://supahero.io/) - Website hero section gallery
- [Curated](https://curated.design/) - High-quality company websites, filterable by style and industry. Each one links straight to the live site

**Ready to use**

- [v0 Templates](https://v0.app/templates) - All kinds of web templates
- [MotionSites](https://motionsites.ai/) - Ready-made website prompts. Paste one into AI and get an animated site

**Sites I use as models**

- [Anthropic - Path to Hope](https://www.anthropic.com/path-to-hope) - An official site. A safe one to learn from
- [Notion](https://www.notion.com/) - Mostly black and white, with big headlines, hand-drawn character illustrations and product screenshots as the main visual. A model for clean, no-frills product homepages

## UI Components & Motion

Motion comes last: finish the static page first, then add it sparingly, only on first load, key actions and state changes. I hand all of these to AI as references rather than writing them by hand.

- [React Bits](https://reactbits.dev/) - 200+ ready-made animated components with code. Combine them like building blocks
- [Aceternity UI](https://ui.aceternity.com/) - Not just single components, but whole sections you can snap together into a page
- [Magic UI](https://magicui.design/) - Restrained motion. Once a static page is done and needs animation, hand it to AI as a reference
- [oriform](https://www.oriform.art/) - A gallery of front-end effects, small but high quality. Copy with one click
- [Codrops](https://tympanus.net/codrops/) - A web interaction inspiration library; every demo explains the idea and comes with source code. Learn from the approach rather than copying it all wholesale
- [sticker-forge](https://github.com/CatsJuice/sticker-forge) - Peelable sticker effects. I love it and use it in my own work
- [Rough Notation](https://roughnotation.com/) - Hand-drawn underline and circle animations. Describing this to AI rarely works well, so just use this
- [Voxel Icon](https://voxel-icon.vercel.app/) - 3D voxel icons. Comes with a skill that generates matching ones

## License

Content is licensed under [CC BY 4.0](LICENSE). Please credit the source when sharing.
