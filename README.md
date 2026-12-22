# Lotto commitments

Timestamped hash commitments for a pre-registered number-guessing experiment on the Israeli Lotto.

## Protocol

- Six columns per draw, six numbers from 1 to 37 in each column. The strong number is excluded from scoring.
- Columns follow a 21-slot template: 15 bridge numbers, one for each pair of columns, and 6 private numbers, one per column. Every pair of columns shares exactly one number, no number appears in more than two columns, and 21 distinct numbers are used.
- A draw succeeds if at least two columns each match at least three of the six drawn numbers.
- Exact success probability per draw: 5,855/332,112 = 1.7630%.
- Preliminary stage: 86 official draws, target 8 successes (about 1 in 6,854 by chance).
- Final stage: 44 draws, target 8 successes (about 1 in 1,065,544 by chance).
- The official series begins with Official Draw #1 on Saturday, 26 December 2026. Progress at the start: 0/86 draws, 0/8 successes.

## Commitment rule

Before each official draw, only the SHA-256 hash of the commitment file and an external RFC 3161 timestamp are published here, with no numbers. After the draw, the JSON commitment file is published so anyone can verify the hash and timestamp.
