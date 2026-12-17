# FEFE

FEFE is how I work: a team of AI agents that work with me on music, video and software, organised like a small company. I started it in late October 2026 and I direct it every day. Most of the code is private, and this GitHub account was empty until December 2026. This page shows how the operation runs.

## The map: we rehearse a job before we build it

It is the clearest example of how we work. I asked for a map of the whole operation: every agent, app, queue, alarm and person, and everything that passes between them. Today it has 119 nodes and 232 links. It is a drawing I can read, and also data the agents can reason on.

Before anyone builds something new, the request is run through the map. A small language model traces the route the job would take and reports three things: the steps, the pieces that do not exist yet, and which of the four questions below have no answer.

```mermaid
flowchart LR
  A[New request] --> B[Trace its route on the map]
  B --> C{Missing pieces or<br/>unanswered questions?}
  C -- yes --> D[Fix the plan]
  D --> B
  C -- no --> E[Build it]
  E --> F[Update the map]
  G[Something breaks] --> H{Did the map see it coming?}
  H -- no --> F
```

So many mistakes get found while they are still a line of text. Every gap goes on a board with a severity and a proposed fix. When something breaks anyway, we ask whether the map had predicted it. If not, we add what it could not see.

We also tested the map itself. On 40 requests with known answers, false alarms started at 34% of everything it flagged and, after several corrections, ended between 11% and 19%. On requests kept aside, it found a bit more than half of the gaps we expected. One run costs about a tenth of a US cent. It does not replace judgement, but it is a cheap first look.

## The music is played, not generated

I have made music for more than twenty years, with a band and then alone with hardware synthesizers. That has not changed. The agents work on those same instruments while the playing stays mine: they write sequences that play my real synths over MIDI, prepare projects for the MPC I take on stage and check recordings and mixes. I decide what stays. I build my live visuals myself in Resolume, and the agents add tools and scenes to what I already do.

## Teaching agents to use real studio tools

Most agents write text and code. Mine also had to learn the tools I work with: the Akai MPC, Ableton Live, the Elektron Analog Four, Resolume, Affinity. They did not know how to use them well when we started.

I did not train a model. I taught them the way you teach a new colleague: show the job, let them try, say what is wrong, write it down. Each tool now has its own procedure and a list of traps we already fell into, and a new agent reads both before touching anything. Some jobs go through MIDI, some through project files, and some by looking at the screen and using the mouse.

## What we have made so far

- **Browser games.** More than fifteen playable prototypes, each with its own developer agent. I play them, say what is wrong, and they come back. Some have music generated live in the browser.
- **3D scenes for the stage.** Written in code and timed to my songs, to use next to the visuals I make in Resolume.
- **Sound Universe.** My sample library as a galaxy: more than 28,000 sounds placed in 3D by what they sound like, not by their file names. You fly through it, touch a star and hear it.
- **Studio tools.** Checks on voices and mixes, song projects prepared for the hardware I play live, a recording and delivery queue. [vocal-gate](https://github.com/federicoprevitera/vocal-gate) is the one I have published.
- **Small apps for real people.** Built for friends and family around one problem each, then changed from their comments.
- **A control room.** One page that shows every job, what is stuck and what is waiting for me, also from the phone.

![Sound Universe: every point is a sound](sound-universe.jpg)

![Six of the game prototypes](games.jpg)

## How a job moves

1. **Request.** It enters a queue and the person who asked gets a receipt.
2. **Assignment.** One agent owns it. Roles are fixed, so it is clear who does what.
3. **Work.** The job is timed. If it waits for something, the reason is written down.
4. **Check.** It needs a measurement or a visible proof before anyone can call it done.
5. **Delivery.** I try it myself. If it is wrong, it goes back with a bug report.

## Four questions for every new process

1. Does the person who asked always know where things stand?
2. If it stops, who notices?
3. Who restarts it, and when?
4. Who tells the person waiting?

If one has no answer, the process is not ready.

## Things I learned by getting them wrong

- **"Done" needs proof.** Agents, like people, report work as finished when it is nearly finished.
- **Estimates need a stopwatch.** We have timed more than 600 jobs. For many types of work, the agents' own estimates were several times too long, so I plan with measured times.
- **A queue without an alarm is a place where work gets lost.** Every queue now has something that notices when it stops.
- **Machines should find the mechanical errors.** See `vocal-gate` for one example. People should spend their attention on what only people can judge.

## What I do and what the agents do

I decide what to build, set the rules, test the results and choose what is good enough. The agents write the code and most of the documents, including the first draft of this page.
