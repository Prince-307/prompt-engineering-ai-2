# Experiment 1: Zero-Shot vs Few-Shot Prompting

> **Status: Verified** — Both Zero-Shot and Few-Shot results have been independently reproduced in fresh ChatGPT conversations (`10/10` = `100%` each).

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

### Exact Prompt

```text
You are a sentiment classification system.

Classify each customer review into exactly one of these three categories:
- Positive
- Negative
- Neutral

Instructions:
1. Positive: The review expresses satisfaction, praise, or a favorable opinion.
2. Negative: The review expresses dissatisfaction, criticism, or an unfavorable opinion.
3. Neutral: The review contains factual information without a clear positive or negative opinion.
4. Do not invent additional categories.
5. Return exactly one label for each review.
6. Do not provide explanations.

Classify the following reviews:

T1: The camera takes sharp photos and works perfectly.

T2: The battery dies quickly and the phone overheats.

T3: The package arrived Tuesday, and the box was sealed.

T4: Customer support solved my issue quickly. Excellent service!

T5: The application crashes every time I try to open it.

T6: My subscription renews on the first day of each month.

T7: The headphones are comfortable and lightweight.

T8: The food was cold, and the staff ignored our complaints.

T9: The meeting starts at 3 PM in Conference Room B.

T10: Setup was simple, and the instructions were clear.

Output format:
T1: [Label]
T2: [Label]
Continue until T10.
```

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

### Exact Prompt

```text
You are a sentiment classification system.

Classify each customer review into exactly one of these three categories:
- Positive
- Negative
- Neutral

Follow the classification patterns demonstrated in these examples.

EXAMPLE 1:
Review: "This laptop is fantastic. It performs smoothly, and I love it."
Label: Positive

EXAMPLE 2:
Review: "The delivery was extremely late, and the product was damaged."
Label: Negative

EXAMPLE 3:
Review: "The appointment is scheduled for Monday at 10 AM."
Label: Neutral

EXAMPLE 4:
Review: "Excellent quality and wonderful customer service."
Label: Positive

EXAMPLE 5:
Review: "The software is full of bugs and frequently crashes."
Label: Negative

CLASSIFICATION RULES:
1. Positive: Satisfaction, praise, or favorable opinions.
2. Negative: Dissatisfaction, criticism, or unfavorable opinions.
3. Neutral: Factual information without a clear positive or negative opinion.
4. Select exactly one category per review.
5. Do not provide explanations.
6. Follow the output format demonstrated below.

Now classify these NEW reviews:

T1: The camera takes sharp photos and works perfectly.

T2: The battery dies quickly and the phone overheats.

T3: The package arrived Tuesday, and the box was sealed.

T4: Customer support solved my issue quickly. Excellent service!

T5: The application crashes every time I try to open it.

T6: My subscription renews on the first day of each month.

T7: The headphones are comfortable and lightweight.

T8: The food was cold, and the staff ignored our complaints.

T9: The meeting starts at 3 PM in Conference Room B.

T10: Setup was simple, and the instructions were clear.

Output format:
T1: [Label]
T2: [Label]
Continue until T10.
```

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

## 9. Independent Fresh-Chat Verification

### Zero-Shot Fresh-Chat Reproduction (Verified)

- **Result**: `10 / 10` correct (`100%` accuracy against `datasets/sentiment_test_cases.md`)
- **Raw Output**:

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

### Few-Shot Fresh-Chat Reproduction (Verified)

- **Result**: `10 / 10` correct (`100%` accuracy against `datasets/sentiment_test_cases.md`)
- **Raw Output**:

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
