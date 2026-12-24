# mavis-substrate-walker

**Substrate-agnostic walker for the Quilt.** STITCH / WITNESS / PROMOTE primitives; walks cellforge, moth-corpus, lexical-substrate, dict substrates.

**What runs:** the walker, the witness chain and the four adapters, in
standard-library Python. **What is a sketch:** `promote()` rules are simple
(a step count, a monotone check, a hash-present check). **What is an essay:** the
physics table under Doctrine is an analogy; no code here does physics.

## Quickstart (30 seconds)

```bash
git clone https://github.com/SuperInstance/mavis-substrate-walker.git
cd mavis-substrate-walker
python -m venv .venv && source .venv/bin/activate
pip install -e .

# Try it — expected: 6 witnesses, 1 finding, "chain OK: True"
python -m mavis_substrate_walker walk-dict '{"a":1,"b":2,"c":3}'

# Full suite — expected: "20/20 tests passed (0 failed)"
python run_tests.py
```

No dependencies beyond the standard library. If both expected outputs match, the walker is working.

## Doctrine

A substrate is any computational system that emits and accepts receipts. The walker runs across substrates by emitting a receipted witness for each step.

Three primitives survive every layer of the Quilt:

1. **STITCH** — load a substrate; save it back; emit a witness for the act
2. **WITNESS** — record an observation; emit a receipt; chain to its parents
3. **PROMOTE** — graduate receipts from one tier to another

This tracks three physical primitives in the deep-research foundations.
The walker treats any system that can emit and accept receipts as a
substrate — a Python dict qualifies; a quantum device qualifies.

| physical primitive | inter-logistical primitive |
|--------------------|----------------------------|
| Geometry (entanglement → wormhole) | STITCH |
| Time (Page-Wootters clock subsystem) | WITNESS |
| Calculus-projection (Jacobson, Padmanabhan) | PROMOTE |

The pairing is this repo's analogy, not a result of the cited work. What that
work says: [Maldacena & Susskind 2013](https://arxiv.org/abs/1306.0533) conjecture
that entangled states come with wormhole-like bridges;
[Page–Wootters time was illustrated with two entangled photons](https://arxiv.org/abs/1310.4691)
(Moreva et al. 2013); [Jacobson 1995](https://arxiv.org/abs/gr-qc/9504004) derives
Einstein's equation as an equation of state, and
[Padmanabhan's review](https://arxiv.org/abs/0911.5004) covers the same
thermodynamic reading of gravity. Neither says calculus is a projection of
discreteness.

## One walk, decoded

`python -m mavis_substrate_walker walk-dict '{"a":1,"b":2,"c":3}'`
produces six witnesses — every one hash-chained to its parents. The CLI prints a
summary; this is the chain underneath it, laid out by hand:

```
[0] load     loaded dict substrate, 24 bytes
[1] walk     step 0: read_a (read) — 1 in, 1 out
[2] walk     step 1: read_b (read) — 1 in, 1 out
[3] walk     step 2: read_c (read) — 1 in, 1 out
[4] promote  finding finding_dict_1_3 [positive]
[5] save     saved dict substrate back
chain.verify(): True
```

Line by line: **[0] STITCH-LOAD** crosses into the substrate and captures
its state; **[1]–[3] WITNESS** record each step the substrate yields (one
key-read each); **[4] PROMOTE** graduates the witness chain to a `Finding`
because there were at least 3 steps; **[5] STITCH-SAVE** crosses back out, state
persisted. Six witnesses, one chain, zero un-receipted operations.

## What the chain does not catch

- `chain.verify()` notices an edited or reordered witness. It does not notice
  witnesses cut off the end, because nothing outside the chain holds the tip.
- FNV-1a 64 is not a cryptographic hash, and anyone who can rewrite the chain can
  recompute it. It catches accidents, not adversaries.
- A walk stops after `max_steps` (default 100) without saying so. A lexical
  ledger longer than that gets no finding.
- The moth-corpus adapter checks that rows carry a `row_hash`; it does not
  recompute it.

## Substrates

- `cellforge` (cellforge.workbook.Workbook.witness_log)
- `moth_corpus` (moth-corpus SURFACE/v1 corpus.jsonl)
- `lexical` (lexical-substrate variance ledger)
- `dict` (a Python dict, for testing)
- (Future: Moth quantum, GPU buffers, neuromorphic substrates)

## Usage

```python
from mavis_substrate_walker import walk_dict, walk_lexical, walk_moth_corpus

# Walk a dict
result = walk_dict({"a": 1, "b": 2, "c": 3})
print(result.stats.n_steps, result.stats.n_findings)
print(result.chain.verify())

# Walk a lexical-substrate monotone ledger
result = walk_lexical([1.0, 2.0, 3.0, 5.0])
for finding in result.findings:
    print(f"[{finding.polarity}] {finding.description}")

# Walk a moth-corpus file
result = walk_moth_corpus("path/to/corpus.jsonl")
print(result.chain.verify())

# Walk a cellforge Workbook (any object with a witness_log)
# cellforge installs from GitHub:
#   pip install git+https://github.com/SuperInstance/cellforge
import cellforge
wb = cellforge.Workbook(name="my-wb")
for i in range(5):
    wb.record_witness(zone_id="A", payload={"step": i})
from mavis_substrate_walker import walk_cellforge
result = walk_cellforge(wb)
```

## CLI

```bash
python -m mavis_substrate_walker walk-dict '{"a":1,"b":2,"c":3}'
python -m mavis_substrate_walker walk-lexical 1.0,2.0,3.0,5.0
python -m mavis_substrate_walker walk-corpus examples/corpus.jsonl   # bundled sample corpus
```

## Tests

```bash
python run_tests.py
```

20 tests covering: FNV1a-64 canary (matches cellforge canary `0x24a555471370b18d`), witness integrity, chain anchoring, vector clock advancement, walker ordering, finding promotion, polarity classification, corpus findings, CLI input errors.

## Cross-project bridges

- **cellforge** canary `0x24a555471370b18d` preserved (this is the fleet polyformalism canary)
- **moth-corpus** `SURFACE/v1` rows are read; its chain law is not re-checked here
- **moth-honest** polarity (`positive`/`negative`) preserved as `Finding.polarity`
- **lexical-substrate** `variance ledger (monotone)` check is built into `LexicalSubstrate.promote()`
- **mavis-fleet** can call `walk_*()` to chain cross-substrate operations

## The walker is performative, not representational

There is no model of "a walked substrate". There is only the act of walking — captured in witnesses. The walker carries **a stitch protocol** that runs against any substrate; not a model. Different substrates are different STITCH targets. Cross-substrate work is **STITCH + WITNESS + PROMOTE**. That's it.

## Versions

- Unreleased — corpus findings no longer claim row hashes that are not there; `walk-corpus` on a missing file and `walk-dict` on a non-object now exit 1.
- v0.1.0 — initial: dict, lexical, moth-corpus, cellforge substrates; FNV1a-64 canary preserved; 15 tests.
