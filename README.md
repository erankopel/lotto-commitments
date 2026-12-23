# Lotto commitments

Timestamped hash commitments for a pre-registered number-guessing experiment on the Israeli Lotto.

## Protocol

- Six columns per draw, six numbers from 1 to 37 in each column. The strong number is fixed at 1 in every column for the whole series, as already submitted for Official Draw #1, and is excluded from scoring.
- Columns follow a 21-slot template: 15 bridge numbers, one for each pair of columns, and 6 private numbers, one per column. Every pair of columns shares exactly one number, no number appears in more than two columns, and 21 distinct numbers are used.
- A draw succeeds if at least two columns each match at least three of the six drawn numbers.
- Exact success probability per draw: 5,855/332,112 = 1.7630%.
- Preliminary stage: 86 official draws, target 8 successes (about 1 in 6,854 by chance).
- Final stage: 44 draws, target 8 successes (about 1 in 1,065,544 by chance).
- The official series begins with Official Draw #1 on Saturday, 26 December 2026. Progress at the start: 0/86 draws, 0/8 successes.

## Exit points (preliminary stage)

Two draws per week, Tuesday and Saturday. Official Draw #1 is Saturday, 26 December 2026, and draw #86 is Tuesday, 19 October 2027. Dates assume no postponed draws.

- After 20 draws (Tuesday, 2 March 2027): stop if 0 successes.
- After 30 draws (Tuesday, 6 April 2027): stop if fewer than 2 successes.
- After 43 draws (Saturday, 22 May 2027): stop if fewer than 3 successes.
- After 60 draws (Tuesday, 20 July 2027): stop if fewer than 4 successes.
- After 70 draws (Tuesday, 24 August 2027): stop if fewer than 5 successes.
- After 75 draws (Saturday, 11 September 2027): stop if fewer than 6 successes.
- Absolute exit: the 79th non-success makes 8 successes impossible.
- Early success exit: stop immediately upon reaching 8 successes, even before draw 86.

The checkpoints spread the required pace of 8 successes in 86 draws evenly across the period. Stopping for futility only reduces the chance of passing; it does not inflate it.

## Commitment rule

Before each official draw, only the SHA-256 hash of the commitment file and an external RFC 3161 timestamp are published here, with no numbers. After the draw, the JSON commitment file is published so anyone can verify the hash and timestamp.
