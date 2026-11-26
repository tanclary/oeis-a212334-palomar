# OEIS A212334: Proofs of Peter Bala's Supercongruence Conjectures

Lean 4 proofs of both open supercongruence conjectures of **Peter Bala** (2021–2022) on
[OEIS A212334](https://oeis.org/A212334), matching the statements in
[`FormalConjectures/OEIS/212334.lean`](https://github.com/google-deepmind/formal-conjectures/blob/5cbd509e2a2adf4c1ae47d2599e44ae26c36362b/FormalConjectures/OEIS/212334.lean)
from [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures).

For $n \ge 1$,
$$a(n) = \sum_{k=0}^{n-1} \binom{n}{k}\binom{n-1}{k}\binom{n+k-1}{k}^2, \qquad a(0) = 1.$$

- **`OeisA212334.conjecture_1`** (Peter Bala, Dec 12, 2021): for every prime $p \ge 5$,
  $$a(p) \equiv 1 \pmod{p^5}.$$
- **`OeisA212334.conjecture_2`** (Peter Bala, Oct 13, 2022): for every prime $p \ge 5$ and $r \ge 2$,
  $$a(p^r) \equiv a(p^{r-1}) \pmod{p^{3r+3}}.$$

## Layout

- `OeisA212334/Challenge.lean`: verbatim copy of `a`, `conjecture_1`, and `conjecture_2` (with `sorry`).
- `OeisA212334/Solution.lean`: complete `sorry`-free proofs using only `[propext, Classical.choice, Quot.sound]`.
- `comparator.json`: Lean Comparator configuration checking `Solution` against `Challenge`.
- `formalization.yaml`: Palomar Registry metadata.

## Build & Verify

```bash
lake exe cache get
lake --wfail build
```

## License

Apache License 2.0 (`LICENSE`).
