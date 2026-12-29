# Experiment 1: Zero-Shot vs Few-Shot Prompting

## 1. Objective

To compare the performance and consistency of zero-shot and few-shot prompting for sentiment classification.

## 2. Model

- Model: ChatGPT
- Task: Sentiment classification
- Categories: Positive, Negative, Neutral

## 3. Zero-Shot Prompting

The model receives classification instructions without examples.

### Prompt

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

### Actual Raw Output

[Paste the complete unedited model response.]

## 4. Few-Shot Prompting

The model receives five labeled examples before classifying new reviews.

### Prompt

```text
You are a sentiment classification system.

Classify each customer review into exactly one of these categories:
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

### Actual Raw Output

[Paste the complete unedited model response.]

## 5. Evaluation Dataset

Ten test reviews were used with predefined ground-truth labels.

## 6. Performance Comparison

| Metric | Zero-Shot | Few-Shot |
| --- | --- | --- |
| Total test cases | 10 | 10 |
| Correct predictions | Pending | Pending |
| Incorrect predictions | Pending | Pending |
| Accuracy | Pending | Pending |

Accuracy formula:

`Accuracy = (Correct Predictions / Total Predictions) × 100`

## 7. Analysis

To be completed after collecting actual model outputs.

The comparison will evaluate:
- Classification accuracy.
- Consistency of output formatting.
- Whether examples improve classification behavior.
- Cases where few-shot prompting does not improve performance.

## 8. Conclusion

To be completed using the actual experimental results.
