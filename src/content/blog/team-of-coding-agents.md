---
title: 'Agents are cheap, my attention is not'
description: 'How I organized a team of coding agents to run a lot of work in parallel without losing track of it: roles that protect my attention, and communication contracts that make every handoff traceable.'
pubDate: '2026-12-06'
updatedDate: '2026-12-07'
heroImage: '../../assets/illustrations/team-of-coding-agents/00-header.png'
subject: 'Coding agents'
---

I could start a fourth coding agent in seconds. Keeping four agents working from the same decisions took far more of my time.

That was the real constraint when I built an internal product with a team of coding agents over three months (the product itself is [another story](/blog/ai-plugin-registry/)). I wanted three things at once: a lot of work moving in parallel, the ability to follow it, and enough trust in what came out to approve it without redoing it. Starting agents was never the hard part. Keeping track of them was, and that ran through my attention.

Every role I added answered one question: what should stop reaching me? And the roles only held once the exchanges between them were written down as contracts.

## Past three agents, I was the message bus

With one to three agents, each had its own task and its own conversation with me. I could still remember who was working on what. If a decision I made with one agent affected another, I opened the other conversation and passed it on.

Beyond three, I found myself rereading conversations to answer basic questions. Had we settled on an approach? Had I told the agent writing the backend, or only the one working on the client? I had become the only channel between agents, and a slow one. Every agent I added made that channel busier.

## Split the work by pace

The first roles I created did not split the work by topic. They split it by pace.

**The Coordinator** divides the work and keeps track of it. I describe an objective once, it assigns tasks to coding agents and follows them. When two agents are about to change the same file, it puts them in touch while they can still adjust their designs, instead of letting them discover each other at merge time.

The Coordinator also became my technical sounding board, and that did not last. I wanted to think through a design with it while several agents needed answers, and their questions and test results kept landing in the conversation where we were exploring an idea. Two kinds of work with different rhythms shared one thread.

![A conveyor carrying large crates and small parcels mixed together, the small parcels stuck behind the crates; a pivoting arm splits the flow onto two parallel conveyors, a slow one for the crates and a fast one for the parcels.](../../assets/illustrations/team-of-coding-agents/01-split-conveyor.png)

**The Overlord** took over technical design. A coding agent sends it a proposal before writing code, discusses an objection, and comes back with a revised design. Meanwhile, the Coordinator keeps the rest moving. On a good evening, the chain from brief to design to arbitration took four minutes, and nobody wrote code before a design had been accepted.

**The Sage** reviews proposed decisions against the existing Architecture Decision Records (ADRs). A proposal can make sense on its own and still undo a choice made weeks earlier. The Sage can endorse it, endorse it with reservations, or advise against it and consult the Overlord. It finds the constraint behind an earlier decision; the Overlord judges whether the new design is a reason to revisit it. It also knows how to say "nothing to do here", which matters more than it sounds.

Some of the Sage's checks were repetitive, so we moved them into continuous integration (CI). CI checks that a decision appears in the index and that its links resolve. The Sage is left with what CI cannot judge: whether the reasoning behind a decision still applies.

Two habits made the difference:

- **Every decision is written down, with its reasons**, so nobody reopens it six weeks later.
- **Every mistake corrected twice becomes an automatic check**, so it does not come back a third time.

They did not prevent incidents. They made sure none happened twice.

Models follow a simple rule: the more complex or critical the task, the bigger the model. The Overlord and the Sage get the largest ones.

## Roles say where to ask. Contracts say where the answer lands

This is the part I would keep if I had to throw away the rest.

Once several agents worked on the same ticket, role descriptions only got us part of the way. "The Overlord reviews designs" tells a coding agent where to ask. It does not tell it where the answer will arrive, or whether that answer applies to the revision it just submitted, or to the one before. Without that, answers got lost, arrived late on a stale revision, or traveled through three relays for a one-line decision.

So we wrote **communication contracts** for each kind of exchange: a work brief, a design brief, an arbitration. A few rules ended up carrying most of the weight:

- **Every request names what it is about (its ticket or its revision) and its return address**, the conversation where the requester expects the answer. A design request names both.
- **The sender stays responsible until it has a verified receipt.** Nobody claims that someone else delivered a message without proof.
- **Every wait has exactly one owner and an observable next action.** When work is stuck, we can say who holds it and what they are expected to do.
- **Messages stay short; long content goes into a file** that the message points to. A thread is for coordination, not for carrying a whole design around.

![Two ship's engine order telegraphs side by side, the order pointer and the answer pointer resting on the same sector of each dial; the right one is cut away to show its chain and sprockets.](../../assets/illustrations/team-of-coding-agents/02-engine-telegraph.png)

The plumbing matters less than the contracts. I started with a single harness, in Claude Desktop. The team now runs in T3 Code, one thread per role, with agents from more than one vendor, and they send each other messages that follow these contracts.

In the first pilot, the contracts were followed to the letter by models from both vendors. That turned out to be a double-edged property. One early safety rule said that no coding agent could take a shared action (push a branch, open a pull request) without my approval in its own thread. I gave my go to the Coordinator; the coding agent refused, correctly, and the Coordinator had to come back and ask me again for a decision I had already made. A rule written for safety became a round trip per ticket. The fix was to tie the freedom I delegate to how critical the task is. Some gos stop at a local change. Several times, a go has covered a whole release, up to deploying to production and testing there. The go is still mine; what it covers depends on the stakes.

We then put the **role definitions** under version control, next to the contracts. Until then, part of our working agreements lived in conversation histories. A fresh session can now take a role and find what it needs without inheriting weeks of unrelated discussion. When a role or a contract changes, it goes through a pull request like any other change.

## Making room for me

By the time I had around ten agents working in parallel, the Coordinator's thread moved faster than I could read it. I would ask a question, come back a little later and scroll through several unrelated exchanges to find the answer.

So I added **the Ambassador**, a buffer between me and the Coordinator. It is where I ask how a piece of work ended up, what still needs my decision, or why we chose an approach. It gets delivery details from the Coordinator, and I can follow up on the one point I care about at my own pace. I also use it to explore ideas: when we need a design opinion, it consults the Overlord directly and brings the answer back, which spares the Coordinator from rebuilding a brief it did not help write. Once I decide, the Coordinator gets what it needs to organize the work. When a pull request needs my approval to merge, I see the exact revision and its CI results before giving the go.

![A closed office door with a frosted glass pane painted with the word HUMAN, and a DO NOT DISTURB sign hanging from the doorknob.](../../assets/illustrations/team-of-coding-agents/03-office-door.png)

The lesson behind it: I staff a conversation by the context it needs, not by who happens to be available. With the Ambassador in place I went past ten agents, and adding more stopped being the limit.

## A role that watches the team

The last role does not work on the product. **The Chief of Staff** observes how the team works and can talk to any agent. When I suspect the Coordinator spends too much time on administration, I ask the Chief of Staff to trace a few tickets and show me where the time goes. One audit counted the Coordinator's administrative messages over a single hour. The fixes were a reference state for each mission, exchanges by delta rather than full restatements, and checks proportionate to the size of the change.

That kind of trace also tells me how big a fix needs to be. Sometimes the Coordinator relays a decision between two agents that could have spoken directly. Sometimes it checks something CI already knows. When I could no longer follow ten agents through one thread, the answer was a new role. When a coding agent waited for a design review that had already been written, the answer was one line in a contract: the reviewer is responsible for getting its answer back to whoever asked.

## To sum up

Here is the whole team and what travels between its members.

<figure class="diagram"><svg viewBox="0 0 680 676" role="img" aria-labelledby="oc-title" xmlns="http://www.w3.org/2000/svg"><title id="oc-title">The team: I talk to the Ambassador and the Chief of Staff; inside the team, the Coordinator, the Overlord, the Sage and the coding agents exchange briefs, opinions and reviews; pull requests go to CI.</title><defs><marker id="oc-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,1 L10,5 L0,9 z" fill="currentColor"/></marker><pattern id="oc-h" width="4" height="4" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><line x1="0" y1="0" x2="0" y2="4" stroke="currentColor" stroke-width="0.9"/></pattern></defs><g><polygon points="152,343 382,343 382,387 376,387 376,393 370,393 370,399 140,399 140,355 146,355 146,349 152,349" fill="url(#oc-h)" stroke="none"/><rect x="180" y="15" width="150" height="40" fill="url(#oc-h)" stroke="none"/><rect x="500" y="15" width="170" height="40" fill="url(#oc-h)" stroke="none"/><rect x="180" y="105" width="150" height="40" fill="url(#oc-h)" stroke="none"/><rect x="20" y="215" width="140" height="40" fill="url(#oc-h)" stroke="none"/><rect x="280" y="215" width="140" height="40" fill="url(#oc-h)" stroke="none"/><rect x="530" y="215" width="140" height="40" fill="url(#oc-h)" stroke="none"/><rect x="180" y="565" width="150" height="36" fill="url(#oc-h)" stroke="none"/></g><g fill="none" stroke="currentColor" stroke-width="1.2"><rect x="175" y="10" width="150" height="40" rx="2" stroke-width="2" style="fill:var(--paper)"/><rect x="495" y="10" width="170" height="40" rx="2" style="fill:var(--paper)"/><rect x="175" y="100" width="150" height="40" rx="2" style="fill:var(--paper)"/><rect x="5" y="180" width="670" height="340" rx="2" stroke-dasharray="4 3"/><rect x="15" y="210" width="140" height="40" rx="2" style="fill:var(--paper)"/><rect x="275" y="210" width="140" height="40" rx="2" style="fill:var(--paper)"/><rect x="525" y="210" width="140" height="40" rx="2" style="fill:var(--paper)"/><rect x="147" y="338" width="230" height="44" rx="2" style="fill:var(--paper)"/><rect x="141" y="344" width="230" height="44" rx="2" style="fill:var(--paper)"/><rect x="135" y="350" width="230" height="44" rx="2" style="fill:var(--paper)"/><rect x="175" y="560" width="150" height="36" rx="2" style="fill:var(--paper)"/><line x1="250" y1="50" x2="250" y2="98" marker-start="url(#oc-a)" marker-end="url(#oc-a)"/><line x1="325" y1="30" x2="493" y2="30" marker-start="url(#oc-a)" marker-end="url(#oc-a)"/><line x1="580" y1="50" x2="580" y2="178" marker-end="url(#oc-a)"/><line x1="190" y1="140" x2="110" y2="208" marker-start="url(#oc-a)" marker-end="url(#oc-a)"/><line x1="310" y1="140" x2="335" y2="208" stroke-dasharray="4 3" marker-start="url(#oc-a)" marker-end="url(#oc-a)"/><line x1="155" y1="230" x2="273" y2="230" marker-start="url(#oc-a)" marker-end="url(#oc-a)"/><line x1="415" y1="230" x2="523" y2="230" stroke-dasharray="4 3" marker-start="url(#oc-a)" marker-end="url(#oc-a)"/><line x1="85" y1="250" x2="190" y2="348" marker-start="url(#oc-a)" marker-end="url(#oc-a)"/><line x1="345" y1="250" x2="320" y2="348" marker-start="url(#oc-a)" marker-end="url(#oc-a)"/><line x1="367" y1="368" x2="585" y2="252" marker-start="url(#oc-a)" marker-end="url(#oc-a)"/><line x1="250" y1="394" x2="250" y2="558" marker-start="url(#oc-a)" marker-end="url(#oc-a)"/></g><g fill="currentColor" font-family="var(--font-display), serif" font-size="18" text-anchor="middle"><text x="250" y="36">Me</text><text x="580" y="36">Chief of Staff</text><text x="250" y="126">Ambassador</text><text x="85" y="236">Coordinator</text><text x="345" y="236">Overlord</text><text x="595" y="236">Sage</text><text x="250" y="378">Coding agents</text><text x="250" y="584">CI</text></g><g fill="currentColor" font-family="var(--font-type), monospace" font-size="13"><text x="409" y="22" text-anchor="middle" font-size="12">feedback / findings</text><text x="260" y="80">questions · go</text><text x="590" y="110">observes</text><text x="590" y="126">the team</text><text x="15" y="150">decisions ↓</text><text x="15" y="166">results ↑</text><text x="335" y="168">exploration</text><text x="215" y="222" text-anchor="middle" font-size="12">design opinion</text><text x="470" y="207" text-anchor="middle" font-size="12">unresolved</text><text x="470" y="221" text-anchor="middle" font-size="12">ADR objection</text><text x="15" y="300">work brief ↓</text><text x="15" y="316">report ↑</text><text x="325" y="296" text-anchor="end">design brief ·</text><text x="325" y="312" text-anchor="end">arbitration</text><text x="470" y="348">ADR review</text><text x="240" y="412" text-anchor="end" font-size="12">one worktree each</text><text x="260" y="470">PR triggers checks,</text><text x="260" y="486">results on the PR</text><text x="665" y="510" text-anchor="end" font-size="12">the team</text></g><g fill="currentColor" font-family="var(--font-type), monospace" font-size="13"><line x1="20" y1="626" x2="660" y2="626" stroke="currentColor" stroke-width="0.6"/><text x="20" y="650">A design request names the ticket, revision and return thread.</text><text x="20" y="668">Dashed: only when needed.</text></g></svg></figure>

## What it costs

Parallelism has limits that have nothing to do with how many agents I can start.

- **The machine.** Four coding agents ran their full test suites at the same time on one 14-core workstation. Load hit 97, browser tests timed out on unchanged code, and the false failures triggered full reruns. The Coordinator ended up handing out slots for heavy suites by hand, until a coding agent proposed a shared lock and another one built it.
- **The model budget.** On a high-effort setting, coding agents burn through a model budget much faster than you expect. The budget became a dispatch control, like the machine.
- **CI.** A pull request per ticket, day and night, adds up fast on CI. Optimizing each run helped; the rhythm is what makes the bill.

As for the models themselves, the whole team still fits in two subscriptions, and running more than one harness helps a lot.

## What is still open

- **How many relays between a question and its answer.** That is the number the contracts should bring down, and I have not measured it on real tickets yet.
- **Whether "design before code" pays for itself.** I don't know yet whether it has avoided rework. On a two-line change it may just add a turn.
- **Decisions taken outside the circuit.** When I settle something directly with a coding agent, nothing guarantees it reaches the Coordinator. The contract exists; it depends on each session applying it.
- **State that lags behind reality.** The issue tracker was updated at the end of a batch, not as work moved, and tickets written before a later decision were not reread when that decision landed.
- **Housekeeping.** Every session gets its own worktree, and nothing cleans them up when a ticket closes. At one point there were dozens.
- **Whether the shared test lock removes waiting or just moves it.** If agents queue for the lock, real parallelism drops back to one or two heavy suites at a time, and the answer may be to run them only in CI.

What I am sure of: adding an agent is the cheap part. The work is in deciding what each one may decide alone, what reaches me, and how an answer finds its way back to whoever asked. Roles give the first two. Contracts give the third, and the third is what lets me trust what comes out.

*Updated on December 7, 2026: added a diagram of the team, and corrected the rule on what a request names (its ticket or its revision; a design request names both).*
