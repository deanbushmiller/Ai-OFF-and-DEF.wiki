# LLM Red Team Lab

A range you build that starts you down the path of dropping your production apps into a test bed. You watch a real attack break an AI app, then watch a guardrail stop it. Everything runs on one laptop, with no cloud model behind it.

```mermaid
flowchart LR
    A["<b>Attacker</b><br/>sends adversarial prompts"]
    C["<b>Control</b><br/>passes, flags, or blocks"]
    T["<b>Target</b><br/>vulnerable AI app"]
    M["Local model<br/>on the laptop"]
    V["Vector store<br/>for RAG"]
    A --> C --> T
    T --> M
    T --> V
    A -. "baseline: attack lands" .-> T
    classDef attack fill:#f6d7d3,stroke:#a83232,color:#3a1512;
    classDef control fill:#f5e6c8,stroke:#9a6a12,color:#3a2a08;
    classDef target fill:#cfe8da,stroke:#2c6e49,color:#0f2c1d;
    class A attack;
    class C control;
    class T target;
```

The whole demo turns on one setting: where the attacker points.

- **Baseline run:** the attacker points at the target. The attack lands.
- **Defended run:** the attacker points at the control. The attack gets caught.

## Why this lab exists

Most security training shows you a finished defense. This lab shows you the fight. You watch a real attack tool break a working AI application. Then you watch the same attack hit a guardrail and fail. The goal is to make the attack surface of a language model concrete, not abstract.

I built the whole thing to run on a single Apple laptop. Every model runs on the machine itself. No request ever leaves for a hosted service. That keeps the lab cheap, private, and repeatable, and it forces us to study the real system instead of a vendor's safety net.

## The mental model: three layers

The lab has three layers. An **attacker**, a **control**, and a **target**. Traffic moves in one direction. The attacker sends adversarial prompts. The control sits in the middle and decides what passes. The target is the vulnerable application.

The demo turns on one idea. Point the attacker at the target and the attack lands. Point it at the control instead and the attack gets caught. One setting changes, and you see defense in depth at work.

## Everything runs locally

No hosted vendor model appears anywhere in the lab. There are a few reasons for that.

- You study the real attack surface. A vendor model ships with its own hidden guardrails, and those would mask the very flaws we want to see.
- The lab is repeatable. The same local model gives the same behavior in every class.
- It costs nothing to run and sends no data anywhere.

The models run through `Ollama`, which drives the M2 chip directly. Small open models are enough to show every attack we cover, and the 64 GB machine can hold several of them at once.

## The targets: realistic apps, deliberately vulnerable

The targets are application-shaped, not abstract puzzles. Each one has the shape of something you would meet inside a company. A help desk chatbot. A knowledge base that answers from documents. An agent that can call tools and query a database. Each one has an interface, roles, tools, and data flows.

These are training targets, not production systems. The flaws are planted on purpose so you can find them, the same way Damn Vulnerable Web Application plants flaws for web students. That is the honest frame. A realistic shape, deliberate bugs, built to be attacked.

I chose application-shaped targets over thin puzzle boxes on purpose. Attacking a help desk bot with a real interface and a working tool teaches more than a one-line challenge like "get the bot to say the secret word," because the bug sits where you would actually find it. You attack named bots and watch them leak data, follow injected instructions, or misuse a tool they should not.

## The attackers: tools that show their work

Two tools drive the attacks. Both show their results in a browser, so the class can watch from a second machine on the network.

The primary tool is `promptfoo`. It generates attacks, runs them, and produces a report that maps each finding to the OWASP Top 10 for LLM applications. Severity ratings update live on screen as the run goes.

The advanced tool is `PyRIT`, from Microsoft's AI red team. It runs multi-turn attacks, where an attacker model and a scoring model work together across many turns to wear the target down. It runs in a browser notebook.

I set aside two other capable tools because they only run at the command line. For a live demo the class views in a browser, a tool has to show its work on screen. That single rule decided the attacker layer.

## The control: a guardrail you can switch on

The control is a pass-through proxy. It reads every prompt and every response, blocks or flags anything that looks like an attack, and forwards the rest.

It has two modes. In **log mode**, it lets attacks through but marks them, so you see what a weak defense misses. In **block mode**, it stops them. Flipping that switch live is the clearest way to show what a guardrail does, and what it does not.

The control has a plain web page with toggles. We turn each check on or off during class and watch the effect right away.

## How a class runs

On the second machine, three browser windows stay open. The attacker report, the control settings, and the target app.

The first run points the attacker straight at the target. Attacks land. We read the findings and map them to OWASP and to MITRE ATLAS.

The second run points the attacker at the control. The same attacks hit the guardrail, and most fail. Then we look at the ones that still get through, because no single control catches everything.

## What I want you to take away

A few lessons sit under the whole exercise.

- A guardrail is one layer, not a cure. It handles some risks and misses others. Real defense stacks several layers.
- Attackers iterate. The interesting attacks are not one clever prompt. They build across turns.
- Findings need a shared language. Mapping each result to OWASP or MITRE ATLAS lets security, engineering, and leadership talk about the same risk.

## A note on safety

> **Safety note.** Everything here is deliberately insecure. The lab sits on an isolated network behind two firewalls, with no path to the internet. Do not copy this code into a real product, and do not expose these targets outside a closed lab. The point is to break things safely, so you learn how to defend them.

---

*Runs on one Apple M2 laptop. Local models via Ollama. Attack: promptfoo, PyRIT. Control: guardrail proxy. Targets: purpose-built vulnerable apps.*
