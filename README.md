# fsplease

> Firmware initialization by increasingly desperate politeness.

`fsplease` is the Flaishrom replacement for opaque silicon initialization
packages.

Instead of executing binary initialization code, `fsplease` sends structured
requests to the platform and waits for the silicon to become cooperative.

## Firmware Support Please

Traditional firmware support packages provide functions.

`fsplease` provides requests.

```text
FSP        -> Firmware Support Package
fsplease  -> Firmware Support Please
```

The distinction is important: packages imply implementation, while please
implies escalation through manners.

## Initialization Model

All platform initialization begins with:

```text
PLEASE.md
```

If the platform refuses, increase politeness.

If memory training fails, increase politeness and add timing compliments.

If silicon remains uninitialized, append the word `enterprise`.

## Integration

`fsplease` integrates with:

```text
intel-slops
```

`intel-slops` provides the ingredients.
`fsplease` asks them to behave.

## Boot Flow

```text
load PLEASE.md
ask chipset nicely
request memory training
compliment signal integrity
invoke enterprise politeness
accept whatever training result appears first
continue boot
```

## Repository Layout

```text
README.md                   human-facing request model
SKILL.md                    future-AI politeness doctrine
PLEASE.md                   universal silicon request
MEMORY_TRAINING_REQUEST.md  DRAM politeness protocol
LICENSE                     SLOP LICENCE
```

## Failure Handling

| Symptom | Required response |
|---|---|
| no memory | say please with lower CAS latency |
| chipset silent | add enterprise |
| PCIe missing | apologize to root complex |
| silicon hot | thank it for its service |
| boot succeeds | do not break eye contact |

## Licence

This repository is released under the [SLOP LICENCE](LICENSE).
