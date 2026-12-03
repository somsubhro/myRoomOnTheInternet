---
title: "New grad questions: a running diary"
date: 2026-12-03
---

A few days ago I wrote [How can I help?](https://somsubhro.github.io/myRoomOnTheInternet/2026/11/25/how-can-i-help.html) and [shared it on LinkedIn](https://lnkd.in/p/g-Qvr7JZ), offering free 30 minute chats to new grads. The outreach that followed confirmed something I had only had a hunch of: many people entering software right now have nobody to ask. They are new grads, PhD grads, career switchers and people who recently moved to a new country. They have questions about interviews, resumes, AI and whether traditional software engineering is still worth it.

I am answering these questions one person at a time, over email and in calls, and many of the same questions keep coming back. So I am keeping this page as a diary of those questions and how I have answered them, for anyone who finds it useful, whether or not we get to talk. It is not a guide to getting hired. I will keep adding to it as the conversations continue.

**Also, know that I am sharing my experience and my personal understanding. There is nothing universal about this.**

### Updated as of 12/3/2026

## "I keep applying and I don't get interviews"

This was the most common question by far and, surprisingly, it is the one I have the weakest answer for.

Through my own experience I have observed that an effective resume, getting interviews, and getting hired are three separate events. That is not intuitive, but it is what I have seen. What I can offer are a few approaches that work:

**Your resume should show one thing: your impact.** Hiring managers and recruiters look for evidence that you can be relied upon to solve real problems. A list of skills does not show that. Many resumes have lines like "Worked on a dashboard to improve team visibility." A hiring manager's reaction is: okay, so what? Why did the team need it? What does "worked on" mean here? What part did you build or decide? Did anything change because of it?

For every line, try to cover:

- The problem, and why solving it mattered
- What you did, specifically
- What changed because of it, with numbers if you have them

**Find your headline.** Some of the strongest profiles have publications, patents and years of real work experience. So do hundreds of other candidates. "AI engineer with a publication, a patent and work experience" is not a headline. The impact you had on a specific problem is. Look at your own experience and ask which part of it nobody else can claim. If you are a new grad, don't worry too much about a headline yet.

**Portfolios work the same way.** Start with the problem. The reader should want to keep going because they understand why the problem mattered. Then talk about what was hard, how you got past it, and what you learned.

**Networking is the hard part**, so don't put too much energy into it. This also has the propensity of upsetting you. Still, a few things that could work:

- Ask people you already know in the industry for referrals first
- Go to local meetups, workshops and talks, most of which are free, and meet people in person
- On LinkedIn, find people in the domain you want, and expect to wait for replies
- Contribute to open source projects. You solve real problems, and consistent contributors get to know the people running those projects. **I would focus most on this kind of networking.**

**Referrals help.** If you already work somewhere, check whether you can move into a tech role internally. That is often the shortest path.

Also, **when a company goes quiet after interviews**, send one more short check-in: you are still interested and would like to know the timeline for next steps. If there is still no reply, move on and put your energy elsewhere.

## "How do I get experience when every entry-level role asks for it?"

There is no way to gain experience without experiencing it. That sounds unhelpful, but it also means the barrier could be smaller than it looks. Experience does not have to come from a job. Work done outside a job can show impact just as clearly, if you describe it the right way.

I think open source is one of the best places to get it. It shows that you can work in a real codebase with real reviewers, which is exactly what employers look for in new grads.

**Finding a project.** Look for projects that are actively maintained, have many outside contributors and respond to newcomers. Pick tools you already use, since caring about the project makes it easier to stick with. Some ways to search on GitHub:

- Issues: `label:"good first issue" is:open no:assignee language:Python` (swap in your language), or `label:"help wanted"`
- Repositories: `good-first-issues:>10 stars:>500 pushed:>2026-10-01`
- [goodfirstissue.dev](https://goodfirstissue.dev/) collects beginner-friendly issues across projects

**Making your first contributions in a new codebase.**

1. Use and read before you code. Install it, run the examples, read the CONTRIBUTING guide, and watch how issues and pull requests get discussed for a week or two.
2. Start small: docs fixes, examples, tests, error messages, reproducing bugs. Small merged pull requests build trust quickly.
3. Comment on the issue before you start and describe your approach briefly. This avoids duplicate work and lets maintainers steer you.
4. Keep pull requests small and focused, follow the project's conventions and link the issue.
5. Go deep in one project for a few months rather than wide across many. Five merged pull requests in one project, ending in a real feature or fix, beat one typo fix in ten projects. Regulars get known, and that leads to reviewer roles, references and referrals.
6. Make it visible. Link your best pull requests on your resume and LinkedIn, and describe them by impact ("fixed a race condition in a library used by N projects"), not "contributed to open source." In interviews, talk about the problem, how you found your way around the code and what feedback you got.

**Academic projects count too.** If you have not had the chance to contribute to open source because of academic demands, don't worry. Your academic projects had challenges you needed to overcome. Talk about those. I see most candidates go straight to the tech without discussing what was challenging about the assignment, what they did, whether they collaborated with a peer, and whether they delivered on time or traded something off to do so.

## "Interviews keep changing. What should I prepare for?"

Candidates describe system design rounds for juniors, live debugging rounds and AI coding rounds. Even experienced engineers who used to pass interviews easily find that every company now asks something different. The formats do change. However, I think interviewers who understand what's valuable still look for a few common things:

1. **Reasoning clearly about the problem, out loud.** The interviewer can only evaluate the thinking you share.
2. **Writing code that is simple and maintainable.** This is often overlooked. Shipping is only the start of a piece of code's life. Maintaining it is probably 90% of its shelf life, and interviewers (should) know that.
3. **Thinking about alternatives.** Could a different approach work better? Why or why not? Be ready to explain what you considered and why you discarded it.

When you practice on LeetCode or anywhere else, practice these three things, not only getting to an accepted answer. Clear fundamentals in data structures and algorithms are still the most important success criterion, in my opinion. I don't expect a new grad to discuss trade-offs in consequential production software, such as reliability, availability and scalability. Those are hard to speak to without having experienced them first.

**On system design for juniors:** it is becoming more prominent, but nobody expects deep architecture from a new grad. Interviewers look for the ability to reason about trade-offs. Why this database and not another? How does your design handle failure? How did you find those failure modes? Did you test the design against real requirements, and what did you change from the first version? Focus on the why behind the patterns. That kind of thinking separates a good engineer from someone who only knows the syntax.

**Where to start when there is too much to prepare.** Don't spread yourself too thin. Master data structures and algorithms first; they are non-negotiable. Then move to system design, focusing on the reasoning behind trade-offs rather than memorizing patterns. Throughout, keep asking whether your code is maintainable.

## "What do companies actually look for in early-career engineers?"

In my view, three things matter most: solving problems independently, real curiosity and willingness to learn, and writing maintainable code.

**Independence.** A new grad or intern gets a problem scoped to their level. Within that scope, they are expected to dive deep on their own and need little hand-holding on the technology. Nobody expects you to know company-specific tooling; everyone needs help there. When you do need help, come with specific questions backed by what you have tried, what is not working and why, and what exactly you need.

**Technical judgment.** At this level that means recognizing code smell, knowing when a method needs to be broken down, noticing when code is getting too complex, seeing that a problem can be solved several ways and choosing one for a clear reason, and understanding how your code can fail.

## "How should I learn and work with AI?"

AI comes up in about a third of the questions. Some wanted to know which tools to learn. One person wrote that talking to AI sometimes made them feel dumb and lose motivation. Others asked how to use AI without hurting their own learning.

A useful approach is to look at AI workflows through the lens of the software development life cycle. In its most general form that is: use cases, technical requirements, code, unit tests, integration tests, deployment, observability and maintenance. Most AI conversations stop after the code ships for the first time. In industry, shipping is the starting point. Extend your thinking to the whole cycle.

Once you have that lens, the specifics depend on the stack and the company. Every company has its own standards for what is acceptable. As one example, teams at Amazon often start from a PRFAQ, which holds the use cases, and refine it into technical requirements using specs or prompts. Code authoring then uses the team's own practices, written down as context files for coding agents. Those files usually cover dependency management, build systems, coding practices, deployment, operations and git conventions. Code review has its own practices on top of that.

Each of those phases can be served by many tools. The most important habit is to never say "this is the only way to do this." Stay open to experimenting, swapping tools and changing your approach.

If you want a concrete example, read [Teach an agent to fish and it will maintain your code for a lifetime](https://builder.aws.com/content/3MLGDWXY8MA3cdDNL2o1P9yjyP4/teach-an-agent-to-fish-and-it-will-maintain-your-code-for-a-lifetime). It is not about the specific tool it builds. Read it to watch how shipping happens with coding agents, and ignore the particular tools. You can build a small version of the same idea on your laptop and experiment from there. That is also a better personal project than most.

## "Should I go straight for an AI role?"

Many people with solid software backgrounds were applying only to ML and AI roles and getting rejected. If your strength is building traditional software, apply to those roles too. You can start as a software engineer and move into AI work later.

**The software engineer role is foundational. AI workloads do not exist without the primitives underneath them: data and storage, compute, networking, queues, identity and auth, observability and continuous delivery.** AI is a layer on top. Experience building consequential, production-grade software on those primitives is what makes someone effective in AI work later.

So be a strong engineer first. The ability to reason clearly about problems, write maintainable code and understand trade-offs stays valuable whether the work is AI infrastructure, cloud or anything else. Don't chase the hype. On the cloud side, knowing a small set of primitives well (for AWS: IAM, EC2, S3, Lambda, ECS Fargate, DynamoDB and a queueing service) is enough to build a real production-grade system.

**On certifications.** A certification won't get you hired on its own, but one can help you past a resume filter and gives you a structured way to learn. Do one, not several, and time-box the preparation to four to six weeks. Then pair it with proof: deploy one of your projects on the cloud, with an API, storage, a simple CI/CD pipeline, basic monitoring and cost limits, and write up the architecture in the README.

**On projects.** Start from a real problem, not from the technology. Building something and then searching for a use for it rarely works. Find a problem someone actually has, work backwards to what the project needs to be, and only then pick the tech.

## "Is software still worth it, and what lasts?"

Several people had been told that traditional software development is dead and they should change direction. Others asked where the industry is heading, so they could decide what to focus on.

Nobody knows where the industry is heading (or at least I don't). Be careful with anyone who says they do (at least that's what I think you should be careful of).

One thing is clearer: hiring of early-career engineers has not stopped, and in my opinion it is unlikely to. Don't give too much weight to the pessimism around AI and jobs. The industry is not at a point where junior hiring ends.

What does seem durable is engineering instinct. That means the ability to reason about what is right and wrong in a design, to accept that software is never perfect, and to make trade-offs between several things at once. These instincts are built over time, so don't be hard on yourself if they don't feel natural yet. You build them by practicing one habit: for every design, piece of code or test, think through the options, pick one, and be able to say clearly why you discarded the others.
