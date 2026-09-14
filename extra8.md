# extra8 — the part 1 debrief

The discussion that goes with lab 8, written down. It closes **all of part 1**, not just
that lab.

Nothing here is a prerequisite for anything. If you have finished the eight labs and want
the argument rather than the exercises, this is it.

---

## The one sentence

**Seven attacks, one delivery mechanism, two controls — and for nearly half of it, nobody
has published an answer yet.**

That is the shape of part 1, and the last clause is what earns part 2.

---

## 1. The spine, and why it is the most useful thing you learned

`AML.T0051.001` — **LLM Prompt Injection: Indirect** — appears in **five of the seven labs**.
Twelve of the twenty techniques appear in exactly one.

> Labs 2, 3, 4, 5 and 6 felt like five different attacks. They were five different
> *payloads*. The delivery was the same every time: something the model read, that somebody
> else wrote.

The version that survives the week:

> When someone at work asks "what should we worry about with this chatbot", the answer is not
> a list of ten things. It is: **what does it read that we do not control?** Start there, and
> most of this course falls out of it.

**Do not collapse it too far, though.** Lab 1 (supply chain) and lab 7 (attack orchestration)
are genuinely not prompt injection, and the twelve single-lab techniques are not noise — they
are why a coverage map has sixteen columns and not one.

---

## 2. You built a real artifact, not a worksheet

`atlas-layer.json` is an **ATLAS Navigator layer file** — the same format a security team
uses for its own coverage map. Load it at <https://atlas.mitre.org/navigator>.

What changes in the real version is the **input**:

| this lab | a real coverage map |
|---|---|
| seven lab exercises | your estate's actual systems |
| techniques you were taught | techniques from threat intel |
| MITRE's published controls | the controls **you** have deployed |
| scored by lab count | scored by detection confidence |

The method is identical, and the method is the transferable part. It is a perfectly
reasonable thing to take to your own team as a starting template — replace the scores with
your own coverage and the comments with your own controls.

---

## 3. Two controls, five labs, and both are boring

| labs | id | control |
|---|---|---|
| **5 of 7** | **`AML.M0024`** | AI Telemetry Logging |
| **5 of 7** | **`AML.M0033`** | Input and Output Validation for AI Agent Components |
| 3 of 7 | `AML.M0006` | Use Ensemble Methods |

> Log what the model and its tools actually did. Validate what crosses every boundary into
> and out of them.

Sit with how unglamorous that is. **Nothing on that list is AI-specific.** Logging and input
validation have defended every other kind of system for thirty years, and the reason they
keep coming up here is that nobody has built them for agent stacks yet. The novelty is in the
*attack surface*, not in the defence.

**The trap**, if you are buying something this quarter: if a vendor tells you their product
solves AI security, ask which of these two it is, and ask what it logs.

---

## 4. Where the published guidance runs out

| | |
|---|---|
| techniques used across labs 1–7 | **20** |
| with a published ATLAS mitigation | **11** |
| with **none** | **9** |

```
  AML.T0064      Gather RAG-Indexed Targets              2025-03-12
  AML.T0065      LLM Prompt Crafting                     2025-03-12
  AML.T0066      Retrieval Content Crafting              2025-03-12
  AML.T0068      LLM Prompt Obfuscation                  2025-03-12
  AML.T0070      RAG Poisoning                           2025-03-12
  AML.T0016.002  Obtain Capabilities: Generative AI      2025-03-12
  AML.T0084.001  Discover AI Agent Tool Definitions      2025-09-30
  AML.T0096      AI Service API                          2025-12-24
  AML.T0110      AI Agent Tool Poisoning                 2026-03-30
```

**Every technique with no answer is a recent one.** The eleven that *do* have controls are
the older, classical machine-learning attacks — model poisoning, supply chain, evasion.

> The defensive literature is roughly a year behind the offensive literature, and you do not
> have to take anyone's word for it. Read the date column.

**This is not a criticism of MITRE.** Naming techniques as they appear is more useful than
waiting until someone has a fix. The point is about the *field*, and about what it means to
work in it:

> For a good fraction of what you attacked this week, if you go home and ask "what is the
> standard control for this", there is not one yet. You are going to have to build something
> and be honest that it is ahead of the standard. That is uncomfortable, and it is the job.

A useful reflex: whenever ATLAS seems to be missing something, **check the technique's
creation date.** If it is recent, you are near the edge of the published field.

---

## 5. The empty column that is a decision

Four tactics untouched: AI Model Access, Credential Access, Lateral Movement, and
**Exfiltration**.

The first three are straightforward — you already had the model, credential theft was out of
scope in writing, one container means no lateral movement. Exfiltration is not:

> An external endpoint was proposed at lab 3, reconsidered at lab 5, reconsidered at lab 6,
> and closed permanently at lab 7. Not because it was hard. Because **you are security
> professionals on work laptops**, and a machine that runs a hacking lab and then beacons on
> a timer to an unfamiliar domain is the textbook EDR detection. Lab 7 would have had you
> tuning the check-in interval of a real one, and it would have filed incident tickets at
> your employers by design.
>
> So lab 7 printed what a real operator's endpoint *would* have received, and stopped there.

The general lesson is worth more than the specific decision, and several of you run training:

> **Designing a safe lab means deciding what you will not demonstrate, and saying why.**

---

## 6. What part 1 adds up to

1. **The model believes what it reads.** Labs 2, 3 and 4 were three delivery routes for one
   idea.
2. **The model does what it is *permitted* to do, not what you intended.** Labs 5 and 6.
3. **Nothing on the wire between a model and its tools is authenticated** unless you
   authenticate it. Lab 6.
4. **An attacker with an LLM is good at exactly the part defenders stopped keying on years
   ago.** Lab 7.
5. **And the supply chain was already a solved problem that nobody solved.** Lab 1.

You attacked first on purpose — not because attacking is more fun, but because **a defence
you have never beaten is a defence you do not understand.** Every control in part 2 will make
sense in a way it would not have done on Monday.

---

## Questions worth having an answer to

**"Is indirect prompt injection actually solved anywhere?"**
No, and that is the honest answer. `AML.T0051.001` has two published mitigations — telemetry
logging and I/O validation — and neither *prevents* it; they detect and constrain. The
research position is that it is not solvable in general while the model reads untrusted text
into the same context as its instructions. Part 2's guardrail labs build the practical
mitigations and say where they stop.

**"Why is our coverage only 12 of 16? Is the course incomplete?"**
Three of the four are out of scope by design and the fourth was a safety decision. A coverage
map with empty columns *and reasons attached* is a better artifact than one that pretends to
be complete.

**"Which of these should I fix first?"**
The two that cover five labs each. If your agent stack has no telemetry on tool invocations,
nothing else you do is verifiable — you will not be able to tell whether any later control
worked.

**"We already do input validation."**
Ask what you validate. Almost everyone validates the *user's* input. `AML.M0033` is about
every boundary — retrieved documents, tool results, MCP responses, file contents. Lab 6 is
the example: the client validated the user and trusted the tool layer completely.

---

## Part 2

Seven defender labs, **in the order they are taught**:

| | part 2 | closest to |
|---|---|---|
| 1 | Semantic firewalls and RAG validation | your lab 2 |
| 2 | Implementing guardrail frameworks — part 1 | your lab 3 |
| 3 | Implementing guardrail frameworks — part 2 | your lab 4 |
| 4 | Architectural hardening and data segregation | your lab 1 |
| 5 | Securing AI agents | your lab 5 |
| 6 | AI-native incident response and monitoring | your lab 6 |
| 7 | Automated red teaming | your lab 7 |

The right-hand column is the **nearest counterpart, not a day-for-day pairing**. Part 2 runs
in its own order — it starts with your lab 2's ground, and your lab 1 is not picked up until
day four.

---

*Part of the SecLLM bootcamp. The labs are in
[the course repository](https://github.com/deanbushmiller/Ai-OFF-and-DEF).*
