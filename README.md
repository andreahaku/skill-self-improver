# Skill Self-Improver

A Claude Code skill that autonomously improves other skills by running them against binary eval assertions in a continuous loop — making one change at a time, measuring the impact, keeping what works, and reverting what doesn't.

## How It Works

The core idea is simple: give an AI system something to improve and one clear way to measure if it got better. Then let it loop.

```
┌─────────────────────────────────────────────┐
│                                             │
│   Read SKILL.md                             │
│       ↓                                     │
│   Make ONE change                           │
│       ↓                                     │
│   Run skill N times with test prompts       │
│       ↓                                     │
│   Evaluate outputs against binary evals     │
│       ↓                                     │
│   Calculate pass rate                       │
│       ↓                                     │
│   Score improved? ──Yes──→ Git commit       │
│       │                        │            │
│       No                       │            │
│       ↓                        │            │
│   Git reset, try               │            │
│   different change             │            │
│       │                        │            │
│       └────────────────────────┘            │
│       ↓                                     │
│   Repeat until target score or plateau      │
│                                             │
└─────────────────────────────────────────────┘
```

### The Three Ingredients

1. **An objective metric** — the eval pass rate (passed assertions / total assertions). Not "feels better" — an actual number.
2. **A measurement tool** — a set of binary (true/false) assertions defined in `eval.json`. Each assertion is something like "Is the word count under 300?" or "Does the first line stand alone?" — no subjective judgment.
3. **Something to change** — the skill's `SKILL.md` file. The loop mutates the instructions one change at a time to improve the score.

### Binary Assertions

The key insight is that all assertions must be **binary** — true or false, yes or no. This is critical because:

- AI outputs are noisy distributions, not deterministic results
- Subjective scales (rate 1-7) compound variance at every step
- Binary checks give you a clean signal: did this change help or not?

```
Good: "Is the output free of em-dashes?"           → true/false
Good: "Is the total word count under 300?"          → true/false
Good: "Does the first line stand alone?"            → true/false

Bad:  "Does it have a compelling subject line?"     → subjective
Bad:  "Rate the tone on a scale of 1-7"             → noisy
```

### Eval Format

Evals are defined in an `eval.json` file inside the target skill's `eval/` directory:

```json
{
  "skill_name": "my-skill",
  "tests": [
    {
      "id": "test-1",
      "prompt": "Write a LinkedIn post about why simple automations beat complex ones",
      "expected_output_description": "A LinkedIn post following brand structure rules",
      "assertions": [
        { "id": "a1", "description": "Does the first line appear as a standalone sentence?", "type": "binary" },
        { "id": "a2", "description": "Does it contain at least one specific number or statistic?", "type": "binary" },
        { "id": "a3", "description": "Is the final line NOT a question?", "type": "binary" },
        { "id": "a4", "description": "Is the total word count under 300?", "type": "binary" }
      ]
    }
  ]
}
```

If no `eval.json` exists, the skill will analyze the target SKILL.md and generate one for you (with confirmation before proceeding).

## Installation

1. Clone this repo:
   ```bash
   git clone https://github.com/andreahaku/skill-self-improver.git
   ```

2. Symlink into your Claude Code skills directory:
   ```bash
   ln -s /path/to/skill-self-improver ~/.claude/skills/skill-self-improver
   ```

## Usage

Invoke from Claude Code with any of these:

```
/skill-self-improver my-skill-name
/skill-self-improver my-skill-name --runs 10 --target-score 95
/skill-self-improver my-skill-name --generate-evals
```

Or use natural language:
- "improve my copywriting skill"
- "run auto-research on the diagram-generator skill"
- "optimize the pr skill"
- "make my proposal skill better"

### Parameters

| Parameter | Default | Description |
|---|---|---|
| `<skill-name>` | (required) | The target skill to improve |
| `--runs N` | 5 | Number of times to run each test per iteration |
| `--target-score N` | 100 | Stop when pass rate reaches this % |
| `--generate-evals` | false | Force (re)generation of eval.json |

### What Happens

1. **Locates** the target skill and reads its SKILL.md
2. **Loads or generates** an `eval.json` with binary assertions
3. **Runs the baseline** — scores the skill as-is (iteration 0)
4. **Enters the loop** — makes one change, re-runs all tests, compares scores
5. **Keeps or reverts** each change based on whether the score improved
6. **Logs everything** to `eval/results.jsonl`
7. **Stops** when it hits the target score or plateaus (10 iterations with no improvement)
8. **Produces a final report** with all changes, scores, and failed experiments

The loop runs autonomously — no human input needed. Let it run overnight if you want.

## File Structure

```
skill-self-improver/
├── SKILL.md                    # The skill instructions
├── README.md                   # This file
└── references/
    └── eval-guide.md           # Guide for writing good eval assertions
```

When the skill runs on a target, it creates:

```
target-skill/
├── SKILL.md                    # Modified by the improvement loop
└── eval/
    ├── eval.json               # Binary assertions (created or loaded)
    └── results.jsonl           # Log of every iteration
```

## Limitations

This loop is great for **structural and format** improvements:
- Word counts, forbidden patterns, required elements
- Output format (sections, headings, code blocks)
- Process adherence (following steps, referencing files)

It does **not** handle:
- Tone of voice and creative quality
- Whether reference files are used *meaningfully* (vs. just mentioned)
- Overall subjective usefulness

Those still need human review.

## Tips

- **Start with 15-30 assertions** across 3-5 test prompts. Too few gives weak signal, too many leads to gaming.
- **Don't make assertions too strict** — "must be exactly 5 bullet points" will be gamed. "Contains bullet points" is better.
- **One change at a time** — the loop does this automatically. It's the scientific method: isolate variables, measure, decide.
- **The results log is valuable** — even if the skill doesn't reach 100%, the log of what was tried and what worked is useful context for future improvement runs.

## Inspiration

This skill is based on the [auto-research](https://github.com/karpathy/nanoGPT) methodology by Andrej Karpathy, which demonstrates autonomous optimization through iterative experimentation. The original work applied this pattern to ML training scripts; this skill adapts the same loop to Claude Code skill prompts — replacing training metrics with binary eval pass rates and code changes with prompt mutations.

## License

MIT
