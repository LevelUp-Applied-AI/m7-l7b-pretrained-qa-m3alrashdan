# Adversarial QA Probe - Analysis Memo

## 1. Hypothesis

Targeted failure mode: wrong answer boundary around nearby numeric evidence. The input pattern is a context with several numbers, dates, or money amounts where the correct span includes a qualifier or unit such as "customer accounts", "in seed funding", or "as the all-user rollout date". The output pattern indicating failure is that the model returns only the bare number/date/money span, or occasionally the nearby numeric distractor, instead of the full gold span. I hypothesize this happens because the SQuAD-style extractive head learns that numeric tokens are highly predictive answer anchors for "how many", "how much", and "when" questions, but it is weak at deciding whether adjacent units and event qualifiers are part of the requested answer.

## 2. Set Design

Total examples: 30. Tags used: `count-with-unit` (9), `money-boundary` (9), `date-nearby` (9), and `control` (3). `count-with-unit` tests whether the model keeps the noun phrase attached to counts; `money-boundary` tests whether it keeps funding/payment purpose phrases; `date-nearby` tests whether it keeps event qualifiers around dates when another date is nearby. The 3 controls are short, single-evidence versions of the same count, money, and date question types; they check that the model can answer easy numeric questions and that the failure is driven by boundary complexity rather than inability to parse numbers.

## 3. Results

Aggregate adversarial EM: 13.33%; aggregate adversarial F1: 56.23%. Lab 7B baseline on the curated tech-news QA set was EM 34.40% and F1 46.11%. The adversarial set pushed exact match far below baseline while F1 stayed higher, which is the signature expected from boundary errors: the model usually found the right numeric anchor but omitted required surrounding tokens.

| Pattern | n | EM | F1 | vs. baseline EM |
|---|---:|---:|---:|---:|
| `count-with-unit` | 9 | 0.00% | 48.89% | -34.40 pts |
| `money-boundary` | 9 | 11.11% | 57.62% | -23.29 pts |
| `date-nearby` | 9 | 0.00% | 47.60% | -34.40 pts |
| `control` | 3 | 100.00% | 100.00% | +65.60 pts |

Examples:

- `ADV_001`: "How many accounts were affected by the password reset bug?" gold `43000 customer accounts`, predicted `43000`. The model found the count but dropped the entity type.
- `ADV_011`: "How much funding did the drone startup raise in the seed round?" gold `$12 million in seed funding`, predicted `$12 million`. It selected the amount but not the funding-role qualifier.
- `ADV_020`: "When was the gaming marketplace taken offline?" gold `May 9 after moderators found a wave of stolen account listings`, predicted `May 9`. The model answered the date but ignored the required event phrase.
- `ADV_028`: the easy control for the same count pattern got exact match, gold `43000`, predicted `43000`.

## 4. Production Defense

I would retrain or fine-tune with adversarial numeric-boundary examples and evaluate with an EM/F1 slice like this one before release. A production team could add examples where the gold span intentionally includes units and purpose phrases, then require the numeric-boundary slice to improve without degrading the simple controls. This defense fits the measured vulnerability because the model is not failing to locate evidence; it is failing to learn the desired span boundary around otherwise correct numeric anchors.
