<p>
  <img src="logo.png" alt="ORCHESTRA" width="200">
</p>

# A guardrail for how you work with AI.

Orchestra spots when you're frustrated, overwhelmed or stuck, and works out how the AI should respond.

<br>

<a href="#01-install"><img src="assets/readme/try-orchestra.svg" alt="Try Orchestra" height="64"></a>

<sub>v5.0.2 · Needs Python 3.10 or newer.</sub>

<br>

> [!WARNING]
> **The Claude Code hook doesn't work yet.** `orchestra install-hook` says it worked, but Claude Code never runs it. Use the command line or Python for now. [Why](#04-limits)

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Install](#01-install)** | Install it and set your state |
| **[02 How it works](#02-how-it-works)** | See how it decides |
| **[03 Python](#03-python)** | Use it from Python |
| **[04 Limits](#04-limits)** | Know what doesn't work yet |
| **[05 Reference](#05-reference)** | Read the design and the license |

<img src="assets/readme/section-1.svg" alt="Section 1 of 5" width="100%" height="80">

## 01 Install

```bash
pip install cognitive-orchestra
```

<br>

**Tell it how you're doing**

```bash
orchestra set -b YELLOW -e low
orchestra status
```

`-b` is burnout: `GREEN`, `YELLOW`, `ORANGE` or `RED`. `-e` is energy. This shows in the status and dashboard, but [messages don't use it yet](#04-limits).

<br>

**Open the dashboard**

```bash
orchestra
```

**[More setup, including your shell prompt](docs/QUICKSTART.md)**. Skip its `install-hook` step for now.

<img src="assets/readme/section-2.svg" alt="Section 2 of 5" width="100%" height="80">

## 02 How it works

```mermaid
flowchart TD
    accTitle: How Orchestra decides
    accDescr: You write a message. Orchestra reads the signals, picks one of seven responses, and sets a safe depth. Your app passes that to the AI.
    A["You write<br/>a message"] --> B["Signals<br/>read"]
    B --> C["Response<br/>chosen"]
    C --> D["Depth<br/>capped"]
    D --> E["Your app tells<br/>the AI"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C,D software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is Orchestra. Gray is you and your app.</sub>

<br>

**The first match wins,** and your wellbeing comes before the task.

| If you seem | It asks the AI for |
|:---|:---|
| **1. Frustrated or overwhelmed** | Empathy first |
| **2. Stuck** | Smaller pieces |
| **3. Depleted** | Easy wins and rest |
| **4. Off track** | A gentle nudge back |
| **5. Finished** | A moment to mark the win |
| **6. Exploring** | Good questions |
| **7. Focused** | Nothing extra |

<br>

**It looks for plain words,** such as "frustrated", "stuck" or "done". Being tired is different: it comes from your saved state, not from what you write.

**Low energy limits depth.** When your saved state is depleted or red, it asks for the lightest answer, even if you ask for more.

<img src="assets/readme/section-3.svg" alt="Section 3 of 5" width="100%" height="80">

## 03 Python

```python
from orchestra import create_orchestrator

orchestrator = create_orchestrator()
result = orchestrator.process_message("help me implement this feature")

print(result.routing.expert)  # Expert.DIRECT
print(result.to_anchor())     # [EXEC:6bb68d|direct|Cortex|30000ft|standard]
```

The same message in the same state gives the same answer every time.

<img src="assets/readme/section-4.svg" alt="Section 4 of 5" width="100%" height="80">

## 04 Limits

| Limit | Why |
|:---|:---|
| **The Claude Code hook never runs** | It's written to `~/.claude/hooks/hooks.json`. Claude Code reads hooks from `settings.json` |
| **It would skip your message** | The hook looks for `user_prompt`. Claude Code sends `prompt` |
| **`orchestra set` isn't used** | It saves in capitals, and the part that reads messages expects lower case, so it starts from green |
| **"I'm exhausted" changes nothing** | Tiredness in a message is noticed but not acted on |

<br>

**[Report a problem](https://github.com/JosephOIbrahim/Orchestra/issues)**

<img src="assets/readme/section-5.svg" alt="Section 5 of 5" width="100%" height="80">

## 05 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | Every phase, command, state and folder |
| **[Architecture](docs/ARCHITECTURE.md)** | How the parts fit together |
| **[Philosophy](PHILOSOPHY.md)** | Why it puts people first |
| **[Citations](CITATIONS.md)** | The research behind it |
| **[Contributing](CONTRIBUTING.md)** | How to help |
| **[Changelog](CHANGELOG.md)** | What changed in each version |

<br>

### License

[MIT](LICENSE).

### Credits

[USD](https://graphics.pixar.com/usd/) for how state is layered, and [Thinking Machines](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/) for work on repeatable results.
