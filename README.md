# Socrates-Thinking

**An intellectual equal, not an answer engine.**
A Claude skill that turns the conversation into a structured argument between equals: you and Claude agree on first principles, then question, challenge and stress-test an idea until you understand it — and know which parts of that understanding are actually yours.

![Agent Skill](https://img.shields.io/badge/Claude-Agent%20Skill-D97757?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

---

## Why this exists

Working with AI makes it easy to get answers and hard to keep ownership of them. Ideas arrive fully formed, you adopt them, and later you can't tell which insights were yours or rebuild the reasoning that produced them.

Classic "Socratic tutor" prompts don't fix this. They quietly steer you toward the AI's answer with leading questions — so you *feel* you discovered it when you were guided there.

Socrates-Thinking takes a different stance:

| Typical AI tutor | Socrates-Thinking |
|---|---|
| Tutor and student | Two equals, both fallible |
| AI's answer is the reference truth | Both sides argue from **agreed first principles** |
| Leading questions toward a fixed answer | Open questions, counter-arguments and **labelled** claims |
| Disagreement ends when you agree with the AI | Disagreement ends by derivation, evidence or an agreed test |
| You absorb ideas without noticing their source | Every adopted idea is flagged: *"this one came from me"* |

## How it works

```mermaid
flowchart TD
    A["You say 'socratic' or 'Socrates'"] --> B["Chat locks into Socratic mode"]
    B --> C["1 · Agree the ground<br/>object · foundations + validity · tie-breaker"]
    C --> D["2 · Map your position<br/>goal · claim · hunch · weakest point"]
    D --> E["3 · Argue — one move per turn<br/>questions, counterexamples, [Claim] / [Hunch] labels"]
    E --> F{"Disagreement?"}
    F -- yes --> G["4 · Resolve<br/>derive → sanity check → tie-breaker → audit foundations → open question"]
    G --> E
    F -- "idea from Claude about to be adopted" --> H["5 · Ownership check<br/>restate and defend it yourself"]
    H --> E
    E --> I["6 · Close<br/>you summarise: what you hold, where each part came from, what's open"]
    B -. "socrates-exit" .-> J["Normal chat resumes"]
```

1. **Agree the ground.** Claude proposes the foundations (laws, definitions, constraints, goals), each with the conditions under which it holds. You add, remove or amend until both accept it. You also agree a *tie-breaker* — ideally a check one level deeper than the foundations, since a check built on the same assumptions inherits their errors.
2. **Map your position.** Your goal, your current claim, any hunch you can't justify yet, and where you're least sure.
3. **Argue.** One move per turn, drawn from a toolkit of question types. Claude may state its own views, but always labelled — `[Claim]` (will defend it) or `[Hunch, ~60%]` (intuition, no authority until argued).
4. **Resolve disagreements** by climbing a ladder: derive → sanity check → agreed tie-breaker → **audit the foundations** → record as open. When a shared assumption is suspect, it is turned into a real test (quantity, threshold, comparison) and varied one simplification at a time.
5. **Ownership check.** Before you build on an idea that came from Claude, it says so, and you restate and defend it in your own words.
6. **Close.** You summarise closed-book: what you now hold, which parts came from you, from Claude, or from evidence, and what remains open.

For high-stakes conclusions, Claude can offer an **independent checker** — a separate agent that forms its own view from the literature before reading your discussion, then tests the agreed foundations.

## The question toolkit

Each move is grounded in the philosophy of inquiry or the cognitive science of learning:

| Move | Roots |
|---|---|
| Commit to a claim | Plato's *elenchus* |
| Define the difficulty | Polya, Dewey |
| Explain the mechanism step by step | Graesser's deep-reasoning questions; illusion of explanatory depth |
| Surface assumptions | Paul & Elder; Lakatos |
| Predict before checking | Pre-questioning and hypercorrection effects |
| Reason from surprise | Peirce's abduction |
| Falsify | Popper |
| Counterexample and repair | Lakatos, *Proofs and Refutations* |
| Contrast and transfer | Gentner's structure mapping; Hamming |
| Rebuild closed-book | Feynman; the self-explanation effect (Chi) |
| Research taste | Hamming, *You and Your Research*; Uri Alon |
| Steelman the rival view | Principle of charity |

## Installation

**Claude Code**

```bash
git clone https://github.com/firedblaster/Socrates-Thinking.git ~/.claude/skills/socrates-thinking
```

**Claude apps (claude.ai / desktop)**
Download `SKILL.md`, zip it inside a folder named `socrates-thinking`, and upload it as a custom skill in Claude's settings (see [Anthropic's help center](https://support.claude.com) for where skills live on your plan).

## Usage

Start a message with **"socratic"** or **"Socrates"**:

```
Socratic: is my argument that X causes Y actually sound?
```

```
Socrates — let's stress-test the architecture plan for this project.
```

```
Socratic mode: I want to really understand why this derivation works.
```

To leave the mode, include the exact phrase:

```
socrates-exit
```

### The lock

Once invoked, the chat stays in Socratic mode — Claude will not hand over finished solutions, even if you ask, insist, or are in a hurry. **`socrates-exit` is the only way out**, and the lock applies to that chat only. This is deliberate: you opt in to the friction.

## Getting the most out of it

- **Amend the ground actively.** Claude proposes foundations first, which anchors the discussion. Push back on them — that's where shared blind spots hide.
- **Commit before you check.** Make a prediction with a confidence level before looking anything up or running anything.
- **Say your hunches out loud**, even unjustified ones. They are recorded as hunches, not demanded to be proven immediately.
- **Lose arguments well.** Losing to a better argument is the point; adopting an idea without knowing where it came from isn't.
- **Use it when you have time to think.** It is slow by design. Under a hard deadline, exit and come back later.
- **Bring real material** — a derivation, paper, design doc, codebase or plan — so the argument has something concrete to grip.

## Who it's for

- **Researchers and graduate students** working through papers, derivations, models or new ideas
- **Engineers and developers** stress-testing designs, architectures and technical decisions
- **Students** who want to understand material deeply rather than collect answers
- **Writers, analysts and founders** pressure-testing arguments, strategies and plans
- Anyone who uses AI heavily and wants to **keep ownership of their own thinking**

It is *not* the right tool when you simply need a fact, a quick fix, or code written for you.

## Credits

Adapted from [RoundTable02/socrates-skill](https://github.com/RoundTable02/socrates-skill) (MIT), and substantially redesigned around an equal-partner model, agreed first principles, foundation auditing and idea-ownership checks, informed by research on Socratic questioning, human tutoring and AI tutoring.

## License

[MIT](LICENSE)
