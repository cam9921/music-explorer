# Music Explorer — Bug Log

> Active and fixed bugs, **plus the traps log.** Consult before touching any previously-buggy area; patterns that caused a bug once tend to recur.

## Bug entries

Each bug gets an entry **before** its fix task runs; flip it to Fixed only **after** verification.

**Entry format:**
```
### BUG-NNN — one-line symptom   [Active | Fixed YYYY-MM-DD]

**Reported:** how it surfaced
**Root cause:** the actual cause, once known (not the symptom)
**Fix:** what changed; link the spec/task
**Trap (if any):** pointer to a TRAP-NNN below if this bug revealed a reusable trap
```

## Active

*(none)*

## Fixed

*(none)*

## Traps

A **trap** is a failure mode that will fool a future agent. Most often it is the "**green everywhere, broken where nobody looks**" kind: typecheck, lint, tests and build all pass, and the thing is still wrong. Traps are recorded here once, canonically, so a close-out entry can *point* to a trap instead of restating it.

A trap differs from a bug. A bug is "this specific thing broke". A trap is "here is a *class* of thing that looks fine to every automated check and isn't, and here is how to actually catch it".

**Entry format:**
```
### TRAP-NNN — one-line description of the deceptive failure

What happened / what the thing looks like.

**Why every guard misses it.** Walk the chain: typecheck → lint → tests → build,
and name where the failure actually surfaces (usually only when the real thing
runs, where nobody was looking).

**The tell.** The concrete check that DOES catch it. This is the payload.
```

Start a new trap each time a "green everywhere" failure teaches one. The strongest early lesson, from the template: **a grep that returns nothing is evidence about the grep, not about the code.** Prove the grep can match something you know is there before trusting its silence.

*(no traps recorded yet)*
