The project uses two pieces of maths: one to compare a question with a passage, and one to say how far a score can be trusted. Neither needs more than basic arithmetic to follow.

## Vectors

An embedding model turns text into a list of numbers, called a vector. You can think of it as an arrow pointing in some direction. Text with a similar meaning gets arrows pointing in similar directions.

Real vectors have hundreds of numbers. The examples here use two, so they can be checked by hand.

## Cosine similarity

This measures how closely two arrows point the same way, ignoring how long they are.

```
similarity = (a · b) / (|a| × |b|)
```

- `a · b` is the dot product: multiply the numbers in matching positions, then add up the results.
- `|a|` is the length of the arrow: square each number, add them up, and take the square root.

**Example:** compare `[3, 4]` with `[4, 3]`.

```
dot product:  3×4 + 4×3 = 24
lengths:      √(9+16) = 5  and  √(16+9) = 5
similarity:   24 / (5 × 5) = 0.96
```

| Value | Meaning |
|---|---|
| 1 | Same direction |
| 0 | Unrelated directions |
| -1 | Opposite directions |

**Why ignore length?** `[3, 4]` and `[6, 8]` point the same way, so their similarity is exactly 1. Only the direction is meant to carry the meaning.

**What it can't tell you:** a score of 0.75 is not "75% relevant". Models use the scale differently. With `nomic-embed-text`, even unrelated questions scored up to 0.594 against the travel pages. That is why the cut-off in [[Refusals]] was measured, and must be measured again for another model.

**In the code:** `app/store.py` shrinks every vector to length 1 first, so the similarity is just the dot product. It compares the question with every chunk, so the result is exact.

## Wilson intervals

Suppose the system gets 12 of 15 questions right. That is 80%, but another 15 questions could easily give 70% or 90%. A 95% interval gives a range of true scores that fit the result.

"95%" describes the method: if you repeated the whole test many times, about 95% of the intervals would contain the true score.

### More questions, narrower range

| Result | Score | 95% interval |
|---|---|---|
| 12/15 | 80% | 55-93% |
| 80/100 | 80% | 71-87% |

The score is the same, but the second is much better evidence.

### Why Wilson?

The simplest textbook formula breaks down with few questions or near-perfect scores:

| Result | Simple formula | Wilson |
|---|---|---|
| 4/4 | 100-100% | 51-100% |
| 0/15 | 0-0% | 0-20% |
| 4/5 | 45-115% | 38-96% |

It claims certainty after four questions, and can go above 100%. Wilson stays between 0% and 100%, and stays honest about small samples.

### The formula

With `p` as the score, `n` as the number of questions and `z = 1.96` for 95%:

```
centre = (p + z²/2n) / (1 + z²/n)
margin = z × √( p(1-p)/n + z²/4n² ) / (1 + z²/n)
interval = centre - margin  to  centre + margin
```

The extra `z²` terms pull the centre towards 50%. The pull is strong with few questions and fades as you add more.

### What the interval doesn't cover

- **Biased questions.** It assumes the questions are a random sample. Ours were hand-written, and the easiest to check were verified first.
- **Comparing two versions.** Two versions tested on the same questions should be compared question by question, counting which got better and which got worse. The plan is to do that with a sign test.

**In the code:** `wilson()` in `evals/common.py`.

## The scores themselves

- **Recall@k and MRR**, for search: see [[Retrieval eval]].
- **Recall, precision and wrong refusals**, for declining questions: see [[Refusal eval]].
