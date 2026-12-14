# Socrates-Thinking

**A thinking partner that argues with you instead of answering for you.**

Socrates-Thinking is a Claude skill for going deep on an idea without handing your thinking to the AI. You and Claude first agree on the principles you both accept. Then you question, challenge and test the idea from that shared ground until you understand it, and until you know which parts of that understanding are yours.

![Agent Skill](https://img.shields.io/badge/Claude-Agent%20Skill-D97757?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

---

## Why it exists

AI makes answers cheap and ownership expensive. An idea arrives fully formed, you build on it, and weeks later you cannot say which insights were yours or rebuild the reasoning behind them.

Socratic tutor prompts usually make this worse, not better. Their questions lead toward an answer the AI already holds, so you feel you discovered an idea that you were in fact steered to. Socrates-Thinking replaces the tutor with an equal:

| A typical AI tutor | Socrates-Thinking |
|---|---|
| Tutor and student | Two equals, both fallible |
| The AI's answer is the reference truth | Both sides argue from **agreed first principles** |
| Leading questions toward a fixed answer | Open questions, counter-arguments and **labelled** claims |
| A disagreement ends when you agree with the AI | A disagreement ends by derivation, evidence or an agreed test |
| Ideas are absorbed without noticing their source | Every borrowed idea is flagged: *"this one came from me"* |

## Who it is for

The skill suits anyone who uses AI heavily and wants to keep ownership of their thinking, in particular:

- **Researchers and graduate students** working through papers, derivations, models or new ideas
- **Engineers and developers** testing designs, architectures and technical decisions
- **Students** who want to understand material, not collect answers
- **Writers, analysts and founders** pressure-testing arguments, strategies and plans

It is the wrong tool when you need a fact, a quick fix, or code written for you.

## How it works

```mermaid
flowchart TD
    A["You say 'socratic' or 'Socrates'"] --> B["Chat locks into Socratic mode"]
    B --> C["1 · Agree the ground<br/>object · foundations + validity · tie-breaker"]
    C --> D["2 · Map your position<br/>goal · claim · hunch · weakest point"]
    D --> E["3 · Argue, one move per turn<br/>questions, counterexamples, [Claim] / [Hunch] labels"]
    E --> F{"Disagreement?"}
    F -- yes --> G["4 · Resolve<br/>derive → sanity check → tie-breaker → audit foundations → open question"]
    G --> E
    F -- "idea from Claude about to be adopted" --> H["5 · Ownership check<br/>restate and defend it yourself"]
    H --> E
    E --> I["6 · Close<br/>you summarise what you hold, where each part came from, what is open"]
    B -. "socrates-exit" .-> J["Normal chat resumes"]
```

1. **Agree the ground.** Claude proposes the foundations (laws, definitions, constraints, goals) and the conditions under which each holds. You add, remove or amend items until both sides accept them. You also agree a tie-breaker, ideally a check from one level deeper than the foundations, because a check built on the same assumptions inherits their errors.
2. **Map your position.** You state your goal, your current claim, any hunch you cannot yet justify, and where you are least sure.
3. **Argue.** Each turn makes one move from a toolkit of question types. Claude may give its own view, but labels it: `[Claim]` for a position it will defend, `[Hunch, ~60%]` for an intuition that carries no authority until argued.
4. **Resolve disagreements.** A dispute climbs a ladder: derive, run a sanity check, apply the agreed tie-breaker, audit the foundations, and only then record it as open. A suspect assumption becomes a test with a quantity, a threshold and a comparison, and simplifications are varied one at a time to find the one that fails.
5. **Check ownership.** Before you build on an idea that came from Claude, Claude says so, and you restate and defend the idea in your own words.
6. **Close.** You summarise from memory: what you now hold, which parts came from you, from Claude or from evidence, and what remains open.

For a conclusion you will build on heavily, Claude can also offer an **independent checker**: a separate agent that forms its own view from the literature before it reads your discussion, then tests the foundations you agreed.

## The question toolkit

Each move comes from the philosophy of inquiry or the cognitive science of learning:

| Move | Roots |
|---|---|
| Commit to a claim | Plato's *elenchus* |
| Define the difficulty | Polya, Dewey |
| Explain the mechanism step by step | Graesser's deep-reasoning questions; the illusion of explanatory depth |
| Surface assumptions | Paul & Elder; Lakatos |
| Predict before checking | Pre-questioning and hypercorrection effects |
| Reason from surprise | Peirce's abduction |
| Falsify | Popper |
| Counterexample and repair | Lakatos, *Proofs and Refutations* |
| Contrast and transfer | Gentner's structure mapping; Hamming |
| Rebuild from memory | Feynman; the self-explanation effect (Chi) |
| Research taste | Hamming, *You and Your Research*; Uri Alon |
| Steelman the rival view | The principle of charity |

## Installation

**Claude Code**

```bash
git clone https://github.com/firedblaster/Socrates-Thinking.git ~/.claude/skills/socrates-thinking
```

**Claude apps (claude.ai and desktop)**

Download `SKILL.md`, zip it inside a folder named `socrates-thinking`, and upload it as a custom skill in Claude's settings. [Anthropic's help center](https://support.claude.com) explains where skills live on your plan.

## Usage

Start a message with **"socratic"** or **"Socrates"**:

```
Socratic: is my argument that X causes Y sound?
```

```
Socrates, let's stress-test the architecture plan for this project.
```

```
Socratic mode: I want to understand why this derivation works.
```

To leave the mode, include the exact phrase:

```
socrates-exit
```

### The lock

Once invoked, the chat stays in Socratic mode. Claude will not hand over a finished solution, even if you ask, insist or run short of time; `socrates-exit` is the only way out, and the lock covers that chat alone. The friction is the point, and you opt in to it.

## Getting the most out of it

- **Amend the ground.** Claude proposes the foundations first, which anchors the discussion, so push back on them. Shared blind spots hide there.
- **Commit before you check.** Give a prediction and a confidence level before you look anything up or run anything.
- **Say your hunches aloud,** even unjustified ones. They are recorded as hunches, and nobody asks you to prove them on the spot.
- **Lose arguments well.** Losing to a better argument is useful; adopting an idea without knowing its source is not.
- **Use it when you have time to think.** The skill is slow by design. Under a hard deadline, exit and return later.
- **Bring real material.** A derivation, paper, design document, codebase or plan gives the argument something concrete to grip.

## Credits

Adapted from [RoundTable02/socrates-skill](https://github.com/RoundTable02/socrates-skill) (MIT) and redesigned around an equal-partner model, agreed first principles, foundation audits and ownership checks. The redesign draws on research into Socratic questioning, human tutoring and AI tutoring.

## License

[MIT](LICENSE)
