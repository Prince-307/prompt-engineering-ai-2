# AI-2: Prompt Engineering — Practical Experiments and Analysis

## Project Overview

This project explores three important prompt engineering techniques used to improve the reliability, consistency, and usefulness of Large Language Models (LLMs).

The experiments compare different prompting strategies through practical tasks, actual model outputs, evaluation datasets, and performance analysis.

## Objectives

1. Understand Zero-Shot and Few-Shot Prompting.
2. Evaluate Chain-of-Thought Prompting on multi-step reasoning problems.
3. Generate structured JSON outputs using explicit schema instructions.
4. Compare performance using measurable evaluation criteria.
5. Understand the strengths and limitations of each technique.

## Tools Used

- ChatGPT
- OpenAI Playground (recommended for additional testing)
- GitHub
- GitHub Desktop
- JSON Schema Validator

---

## Experiment 1: Zero-Shot vs Few-Shot Prompting

### Objective

To compare sentiment classification performance when an LLM receives instructions without examples versus instructions with five demonstration examples.

### Experimental Setup

- Task: Sentiment Classification
- Model: ChatGPT
- Categories: Positive, Negative, Neutral
- Zero-shot examples: 0
- Few-shot examples: 5
- Test cases: 10

### Zero-Shot Prompting

The model received classification instructions without any demonstration examples.

#### Raw Model Output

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

### Few-Shot Prompting

The model received five labeled examples before classifying the ten test reviews.

#### Raw Model Output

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

### Performance Comparison

| Metric | Zero-Shot | Few-Shot |
| --- | --- | --- |
| Test cases | 10 | 10 |
| Correct | 10 | 10 |
| Incorrect | 0 | 0 |
| Accuracy | 100% | 100% |

### Analysis

Both techniques correctly classified all ten reviews.

Few-shot prompting did not improve measured accuracy because zero-shot prompting already achieved perfect classification on this relatively straightforward dataset.

The experiment demonstrates that adding examples does not necessarily improve performance when task instructions are sufficiently clear.

### Conclusion

Zero-shot and Few-shot prompting achieved identical accuracy of 100%. Zero-shot prompting provided the same measured performance with fewer prompt tokens and no demonstration examples.

---

## Experiment 2: Direct Prompting vs Chain-of-Thought Prompting

### Objective

To compare direct prompting and Chain-of-Thought prompting on five multi-step mathematical reasoning problems.

### Experimental Setup

- Task: Mathematical Reasoning
- Model: ChatGPT
- Total problems: 5
- Experiment A: Direct Prompting
- Experiment B: Chain-of-Thought Prompting

### Direct Prompting

The model was instructed to solve five problems and provide final answers without intermediate calculations.

#### Raw Model Output

```text
Q1: ₹180 profit
Q2: 7.2 days
Q3: ₹4,200
Q4: 75 km/h
Q5: Father: 30 years; Son: 10 years
```

### Chain-of-Thought Prompting

The model was asked to provide concise, verifiable calculation steps.

#### Raw Model Output

```text
Q1. Profit and Loss
- Profit per notebook = 55 - 40 = ₹15.
- Total profit = 15 × 12.
Final answer: ₹180 profit.

Q2. Work and Time
- A's one-day work = 1/12.
- B's one-day work = 1/18.
- Combined work = 5/36.
- Total time = 36/5 = 7.2 days.
Final answer: 7.2 days.

Q3. Percentage
- Food expenditure = ₹2,000.
- Remaining allowance = ₹6,000.
- Transportation expenditure = ₹1,800.
- Final remaining amount = ₹4,200.
Final answer: ₹4,200.

Q4. Average Speed
- First journey time = 2 hours.
- Second journey time = 2 hours.
- Total distance = 300 km.
- Total time = 4 hours.
- Average speed = 300/4.
Final answer: 75 km/h.

Q5. Logical Reasoning

Let the son's current age be x.
- Father's age = 3x.
- 3x + 10 = 2(x + 10).
- 3x + 10 = 2x + 20.
- x = 10.
Final answer: Father = 30 years; Son = 10 years.
```

### Performance Comparison

| Metric | Direct | Chain-of-Thought |
| --- | --- | --- |
| Total problems | 5 | 5 |
| Correct | 5 | 5 |
| Incorrect | 0 | 0 |
| Accuracy | 100% | 100% |
| Intermediate steps | No | Yes |

### Analysis

Both prompting techniques achieved 100% accuracy.

Chain-of-Thought prompting made the calculations more transparent and easier to verify, while direct prompting produced shorter responses.

No measurable accuracy improvement was observed in this dataset. However, the additional calculations provided better opportunities to inspect the solution process and identify potential errors.

### Conclusion

Chain-of-Thought prompting improved the interpretability of the answers in this experiment, although final-answer accuracy remained identical to direct prompting.

---

## Experiment 3: Structured Output and JSON Schema Reliability

### Objective

To evaluate whether an LLM can extract information from natural-language inputs and generate JSON following a predefined structure.

### Experimental Setup

- Task: Information Extraction
- Model: ChatGPT
- Output: JSON
- Required fields: `name`, `date`, `amount`
- Test cases: 5

### Required JSON Structure

```json
{
  "name": "string or null",
  "date": "YYYY-MM-DD or null",
  "amount": "number or null"
}
```

### Prompting Techniques

The prompt included:
1. Explicit field definitions.
2. Required JSON structure.
3. Strict formatting instructions.
4. Date normalization rules.
5. Currency conversion instructions.
6. Missing-value handling using `null`.
7. Examples demonstrating the required output.

### Actual Raw Model Outputs

#### T1 — Simple Input

```json
{
  "name": "Rahul Patel",
  "date": "2027-01-15",
  "amount": 2500
}
```

#### T2 — Messy Paragraph

```json
{
  "name": "Priya Shah",
  "date": "2027-03-05",
  "amount": 3500
}
```

#### T3 — Informal Message

```json
{
  "name": "Amit Kumar",
  "date": "2027-04-20",
  "amount": 1200
}
```

#### T4 — Missing Information

```json
{
  "name": "Neha Verma",
  "date": "2027-05-10",
  "amount": null
}
```

#### T5 — Different Formatting

```json
{
  "name": "Karan Mehta",
  "date": "2027-06-25",
  "amount": 4750
}
```

### Evaluation Results

| Test | JSON Syntax | Schema Validation | Extraction |
| --- | --- | --- | --- |
| T1 | Pass | Pass | Correct |
| T2 | Pass | Pass | Correct (archived abbreviated input and canonical fresh-chat rerun both verified) |
| T3 | Pass | Pass | Correct |
| T4 | Pass | Pass | Correct |
| T5 | Pass | Pass | Correct |

### Success Rate

`Success Rate = (Successful Tests / Total Tests) × 100`

`Success Rate = (5/5) × 100 = 100%`

All five JSON outputs passed schema validation against `schemas/record.schema.json`. Schema validity alone does not prove extraction accuracy; extraction accuracy was verified against `datasets/json_test_cases.md`, and the canonical T2 input was additionally verified in an independent fresh-chat rerun. Note that an earlier archived T2 record used an abbreviated wording, while T1, T3, T4, and T5 remain from the initial conversation.

### Analysis

All five outputs matched the expected values.

Explicit schema instructions helped maintain consistent field names, data types and output formatting.

The model also correctly normalized multiple date formats and represented missing payment information using `null` rather than inventing a value.

### Conclusion

Structured-output prompting successfully generated the expected JSON representations for all five test inputs.

The experiment demonstrates how explicit schemas and strict output instructions can make LLM responses more suitable for software applications and data-processing workflows.

---

## Overall Comparison

| Experiment | Technique | Test Cases | Accuracy / Success |
| --- | --- | --- | --- |
| 1 | Zero-Shot | 10 | 100% |
| 1 | Few-Shot | 10 | 100% |
| 2 | Direct Prompting | 5 | 100% |
| 2 | Chain-of-Thought | 5 | 100% |
| 3 | Structured Output | 5 | 100% |

## Overall Findings

1. **Zero-Shot vs Few-Shot**
   Providing examples did not improve classification accuracy on the selected sentiment dataset.
2. **Direct vs Chain-of-Thought**
   Requesting intermediate calculations improved transparency and interpretability, but did not increase final-answer accuracy.
3. **Structured Output**
   Explicit JSON instructions helped generate consistent outputs, including appropriate handling of missing values.

## Overall Limitations

1. The experiments use relatively small datasets.
2. Results are specific to the tested model and selected inputs.
3. Experiment 1 and Experiment 2 outputs were independently reproduced in fresh ChatGPT conversations; in Experiment 3, the canonical T2 input was reproduced in a fresh ChatGPT conversation while T1, T3, T4, and T5 are from the initial conversation.
4. In Experiment 3, an earlier archived T2 input differed from the canonical dataset wording (`datasets/json_test_cases.md`), and schema validity alone does not prove extraction accuracy.
5. API-enforced structured output was not evaluated.
6. The results should not be generalized to all LLM tasks.

## Final Conclusion

This project demonstrates three practical prompt engineering techniques that help control the behavior and output format of Large Language Models.

Zero-shot and Few-shot prompting were compared through sentiment classification. Direct and Chain-of-Thought prompting were evaluated using mathematical reasoning problems. Structured-output prompting was tested through information extraction and JSON generation.

All preliminary experiments achieved 100% measured accuracy or expected-output matching on their respective test datasets.

The experiments also demonstrate that the most suitable prompting technique depends on the task. Few-shot examples can guide classification behavior, Chain-of-Thought prompts can improve solution transparency, and structured-output instructions can help produce machine-readable responses.

Prompt engineering is therefore an important skill for developing reliable and practical LLM-powered applications.

## Project Status

All three experiments are complete, with exact prompts preserved in `experiments/01_zero_shot_vs_few_shot.md`, `experiments/02_chain_of_thought.md`, and `experiments/03_structured_output.md`, and JSON Schema validation passed against `schemas/record.schema.json`.

Independent fresh-chat verification has been completed for Experiment 1 (Zero-Shot and Few-Shot), Experiment 2 (Direct and Chain-of-Thought), and Experiment 3's canonical T2 input.

## Author

AI-2 — Prompt Engineering Milestone
