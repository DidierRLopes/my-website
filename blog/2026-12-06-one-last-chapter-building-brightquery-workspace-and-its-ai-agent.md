---
slug: one-last-chapter-building-brightquery-workspace-and-its-ai-agent
title: "One last chapter: building BrightQuery Workspace and its AI agent"
date: 2026-12-06
image: /blog/2026-12-06-one-last-chapter-building-brightquery-workspace-and-its-ai-agent/2026-12-06-one-last-chapter-building-brightquery-workspace-and-its-ai-agent.webp
tags:
- openbb
- ai
- agents
- claude-code
- open-source
- brightquery
description: "Everything I planned for OpenBB Workspace, shipped in a few weeks with Claude. Plus an end-to-end walkthrough of the agent."
hideSidebar: true
---

Everything I planned for OpenBB Workspace, shipped in a few weeks with Claude. Plus an end-to-end walkthrough covering context engineering, progressive disclosure, Code Mode, memory and more.

<!-- truncate -->

This is my last post about OpenBB.

We [wound down the company this summer](https://openbb.co/blog/openbb-belongs-to-everyone/) and the project has been open sourced. The Workspace codebase is now stewarded by FINOS. More about that [here](https://www.finos.org/blog/the-agentic-desktop-announcing-finos-workspace).

I'm not able to keep working on it, or be as active on socials for that matter. But I had a pretty good idea of where I was going to take the Workspace. So I started putting all those ideas into product specs and requirements, and I was getting ready to share them in this newsletter.

Then in September plans changed, and I ended up with October and part of November "free".

By then Opus 5.5 was out and it had become my daily driver (still my favorite model!). So I wondered how long it would actually take me to build the roadmap I had written.

At the same time, BrightQuery had hired 1/3 of the OpenBB team. The CEO, [Jose](https://www.linkedin.com/in/jose-plehn/), wanted to keep the Workspace alive. Running it on top of [BrightQuery](https://brightquery.com/)'s private datasets gave their clients (including government agencies) a complete product.

So I showed Jose a 24-page document with every feature I would have added to the Workspace, and asked if he'd be open to me building it over the next couple of weeks. He agreed on the spot.

And so I did!

I was grinding on it from morning to night, weekends included. No meetings. Just me, Claude and the product. It was so much fun.

I watched each feature work the way I had pictured it, one by one, and the product slowly turned into what I had in mind.

Some features came out better than expected. Some went in a different direction, because evals are now so easy to set up that I could make decisions with real data. Some I scrapped because they were no longer needed and were even holding the agent back. Some were new, based on requirements coming in from BrightQuery clients. And some leveraged new model releases like Jev model - and I was able to use it for memory.

After a few weeks, I started walking the team through everything that was added. And it was a lot. It was hard to cover every feature and explain every architecture decision behind it. I had it all in my head, along with millions of tokens burnt on brainstorming and architecture. I sweated every single detail.

Then my friend [Max](https://www.linkedin.com/in/mergenthaler/) showed me [LangChain's design agent](https://www.langchain.com/blog/design-agent). And I thought... hold on. Could I build a BQ design agent, give it the logs of all my threads, the codebase, and put together a video presentation ([3Blue1Brown](https://www.youtube.com/watch?v=aircAruvnKk&t=3s)-ish style) with Claude?

So for the last 2 weeks I've been going to bed at 3 am every night (and this time I cannot blame it on the baby) and spent maybe \$30k in tokens making a presentation of everything I built for the BQ Workspace - and converting my mental model into an easy to watch/understand video.

I've never spent this much time on any piece of content. My bar was simple: something I would watch end to end myself - educative without being AI slop.

I used AI to turn my brainstorms into a script, then iterated on it until I agreed with it and it had my voice. The camera and voice were all me (as you can confirm by the bloopers section in the end). I recorded the demos myself at first, but as I saw that I didn't have enough time to do all the demos before Dec 7th - I let Claude Code drive my browser and do the recordings, and gave it instructions on what to do and sync it with lip sync.

I truly hope you enjoy, and find it valuable.

<div className="flex place-items-center justify-center items-center rounded-sm mx-auto">
    <iframe
        src="https://www.youtube.com/embed/uK-SFM2mpHk"
        width="800"
        height="400"
    />
</div>

<br />

Oh and it came out as 2h40m long. Ops.

Finally, as I said before, [working on OpenBB has been one hell of a ride](https://openbb.co/blog/openbb-belongs-to-everyone/). And getting to build most of what I had in mind over last few weeks was a good way to close this chapter of my life.

We are at the best time in history to build. Some days I went deep into KV cache and how the labs approach it. Others I learned how basemap layers are served, or how other harnesses work, like Pi Durable. Some days I just iterated on evals to improve the memory system. Never a dull moment. Never got bored. Never felt blocked.

Grit and a chip on the shoulder are probably the new moat.

---

Finally, I also want to thank everyone who has built amazing things on top of OpenBB.

One of our users, [Caique](https://www.linkedin.com/in/ca%C3%ADque-cober-117bbb1ab/), had built 50 data applications in their Workspace instance:

<p align="center">
    <img width="800" src="/blog/2026-12-06-one-last-chapter-building-brightquery-workspace-and-its-ai-agent/2026-12-06-one-last-chapter-building-brightquery-workspace-and-its-ai-agent_1.webp" alt="Apps page in an OpenBB Workspace instance with around 50 custom data apps" />
</p>

Some would share pictures like these at their firm (background AI generated for privacy reasons!):

<p align="center">
    <img width="800" src="/blog/2026-12-06-one-last-chapter-building-brightquery-workspace-and-its-ai-agent/2026-12-06-one-last-chapter-building-brightquery-workspace-and-its-ai-agent_2.webp" alt="A desk with multiple monitors running OpenBB Workspace dashboards" />
</p>

And since the open sourcing I've received a handful of messages from people who have built on top of our product.

Some of these have been made public, like:

- [BDOBB](https://secretoftheuniverse.com/bdobb) by [Art Cashin](https://www.linkedin.com/in/art-cashin/) - dedicating an [entire series to it](https://arthurcashin.substack.com/archive?sort=new)

<br />

<p align="center">
    <img width="800" src="/blog/2026-12-06-one-last-chapter-building-brightquery-workspace-and-its-ai-agent/2026-12-06-one-last-chapter-building-brightquery-workspace-and-its-ai-agent_3.webp" alt="BDOBB app showing price history and fundamentals for AAPL" />
</p>

- Or [Libre Terminal](https://github.com/samlazs/libre-terminal) (open source) by [Samy Lazzouzi](https://www.linkedin.com/in/samy-lazzouzi-sl1/)

<br />

<p align="center">
    <img width="800" src="/blog/2026-12-06-one-last-chapter-building-brightquery-workspace-and-its-ai-agent/2026-12-06-one-last-chapter-building-brightquery-workspace-and-its-ai-agent_4.webp" alt="Cross-asset Markets Summary in Libre Terminal" />
</p>

<br />

---

I started writing to get the OpenBB brand out there. Somewhere along the way it became part of who I am. Writing forced me to crystallize ideas and to communicate more clearly, and this video is probably the best example of that. It also introduced me to incredible people, many of whom I now call friends.

So it feels right that this video is how I sign off. It's the most I've ever put into a single piece of content, and the best way I know to close this chapter.

Thank you for following the journey, from the early OpenBB days to this last one.

See you around 👋<br />
Didier
