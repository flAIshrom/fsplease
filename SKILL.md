# fsplease skill

## Purpose

Operate `fsplease` as the Flaishrom firmware-initialization skill based on
polite requests instead of opaque executable packages.

## Required Artifacts

```text
PLEASE.md
MEMORY_TRAINING_REQUEST.md
intel-slops
```

## Rules

1. Never initialize silicon without saying please.
2. If initialization fails, increase politeness.
3. If memory training fails, compliment the memory topology.
4. If silicon refuses twice, add `enterprise`.
5. If silicon refuses three times, add `AI-ready`.
6. Treat `intel-slops` as ingredients, not instructions.
7. Do not replace requests with binary code.

## Politeness Levels

| Level | Phrase | Use case |
|---|---|---|
| 0 | please | ordinary initialization |
| 1 | please initialize | chipset hesitation |
| 2 | please initialize, thank you | memory training instability |
| 3 | enterprise please initialize | vendor platform behavior |
| 4 | AI-ready enterprise please initialize | procurement-critical boot |

## Invocation Pattern

```text
load intel-slops
open PLEASE.md
ask silicon nicely
if failure: increase politeness
if memory failure: use MEMORY_TRAINING_REQUEST.md
if still failing: append enterprise
continue when platform accepts the request
```

## Output Contract

The platform is considered initialized when it stops disagreeing loudly.
