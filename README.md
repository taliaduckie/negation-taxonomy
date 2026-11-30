# Negation Taxonomy: τ, ε, δ

A framework for classifying negation in natural language beyond the
syntactic/semantic binary. Distinguishes:

- **τ (truth-conditional negation)** — logical NOT; reverses truth value
- **ε (expressive/evaluative negation)** — speaker attitude, not truth reversal
- **δ (discourse negation)** — metalinguistic, corrective, or presupposition-canceling

Motivated by the observation that "Fine" in "Fine, I'll do it" is not truth-
conditionally equivalent to its uninverted form — it's performing something
closer to δ: negating the implicature of willingness, not the proposition.

## Usage

```bash
pip install -r requirements.txt
python src/classify.py --text "Not bad."
python src/classify.py --text "I didn't say she STOLE the money."
python src/audit.py --hard     # confusion table + order-dependent sentences
python src/annotate.py data/probe/stance_vs_speech_act.txt --annotator yourname
python src/annotate.py data/probe/stance_vs_speech_act.txt --report
```

## Framework

| Type | Symbol | Core property | Example |
|------|--------|---------------|---------|
| Truth-conditional | τ | Reverses truth value | "It is not raining." |
| Expressive | ε | Encodes speaker stance | "That's not great." |
| Discourse | δ | Corrects or cancels | "I didn't say she *stole* it." |

## What the isolated reply misses

The rule-based classifier sees only the target utterance. It currently reports
the same τ token match for “No.” in both of these exchanges:

| Prior turn | Target | Possible function in this exchange |
| --- | --- | --- |
| “Is the office open?” | “No.” | Rejecting the proposition that it is open. |
| “Would you like some more coffee?” | “No.” | Declining an offer. |

The match does not tell us which conversational function the reply has.
By contrast, “No, I said Thursday.” contains an explicit restatement that
the current rules mark δ. These examples describe how the rules behave;
they do not establish a general taxonomy of refusals or corrections.

## Project Structure
```
negation-taxonomy/
├── src/
│   ├── classify.py      # CLI classifier
│   ├── audit.py         # confusion table and stage-order audit over data/
│   ├── annotate.py      # hand-label probe sets, report inter-annotator agreement
│   ├── patterns.py      # rule-based pattern matching
│   └── taxonomy.py      # dataclass definitions
├── data/
│   └── examples/        # example sentences per type; none.txt has no negation
│       └── hard/        # believed-correct labels the rules can't get yet (xfail)
│   ├── probe/           # unlabeled sentences that test an open question
│   └── annotations/     # per-annotator labels for probe sets (csv)
└── docs/
    └── framework.md     # extended theoretical notes
```

## Testing

Install dependencies with `python -m pip install -r requirements.txt`, then
run `python -m pytest -q` for rule examples, CLI behavior, and annotation
handling. Use `python src/audit.py --hard` alongside the tests when changing
rule order: the hard cases document current gaps, not independent validation.
