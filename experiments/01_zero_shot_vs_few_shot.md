# Experiment 1: Zero-Shot vs Few-Shot Prompting

> **Status: Provisional** — Keep these results marked provisional until the independent fresh-conversation runs are completed.

## 1. Objective

To compare zero-shot and few-shot prompting techniques using a sentiment classification task and evaluate their accuracy and output consistency.

## 2. Experimental Setup

- Model: ChatGPT
- Task: Sentiment Classification
- Categories: Positive, Negative, Neutral
- Zero-shot examples: 0
- Few-shot examples: 5
- Test cases: 10
- Evaluation metric: Accuracy

## 3. Experiment A — Zero-Shot Prompting

### Actual Raw Model Output

```text
T1: Positive
T2: Negative
T3: Neutral
T4: Positive
T5: Negative
T6: Neutral
T7: Positive
T8: Negative
T9: Neutral
T10: Positive
```

## 4. Experiment B — Few-Shot Prompting

### Actual Raw Model Output

```text
T1: Positive
T2: Negative
T3: Neutral
T4: Positive
T5: Negative
T6: Neutral
T7: Positive
T8: Negative
T9: Neutral
T10: Positive
```

## 5. Performance Comparison

| Metric | Zero-Shot | Few-Shot |
| --- | --- | --- |
| Total test cases | 10 | 10 |
| Correct predictions | 10 | 10 |
| Incorrect predictions | 0 | 0 |
| Accuracy | 100% | 100% |

### Accuracy Formula

`Accuracy = (Correct Predictions / Total Predictions) × 100`

- Zero-Shot = `(10 / 10) × 100 = 100%`
- Few-Shot = `(10 / 10) × 100 = 100%`

## 6. Analysis

1. Both prompting techniques correctly classified all ten reviews.
2. Few-shot prompting did not improve accuracy compared with zero-shot prompting.
3. Both approaches produced consistent output formatting.
4. Zero-shot prompting achieved the same result without requiring demonstration examples.
5. The dataset contains relatively straightforward sentiment examples, so it may not sufficiently expose the advantages of few-shot prompting.

## 7. Limitations

- Only ten test cases were evaluated.
- The dataset contains relatively straightforward sentiment examples.
- Independent fresh-conversation runs are required to establish reproducibility.
- The results should not be generalized to all sentiment classification tasks.

## 8. Conclusion

In this experiment, zero-shot and few-shot prompting achieved identical accuracy of 100%.

The results suggest that few-shot examples do not necessarily improve performance when the classification task is relatively straightforward and the instructions are sufficiently clear.

Further testing with ambiguous and complex reviews would help determine whether few-shot prompting provides additional benefits.
