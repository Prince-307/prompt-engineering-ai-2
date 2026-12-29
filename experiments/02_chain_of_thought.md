# Experiment 2: Direct Prompting vs Chain-of-Thought Prompting

> **Note:** This file records the outputs supplied in this conversation. Replace them with independent fresh-chat outputs if you perform the additional reproducibility test.

## 1. Objective

To compare direct prompting and Chain-of-Thought prompting on multi-step mathematical reasoning problems and evaluate their accuracy and explainability.

## 2. Experimental Setup

- Model: ChatGPT
- Task: Mathematical reasoning
- Total test problems: 5
- Experiment A: Direct Prompting
- Experiment B: Chain-of-Thought Prompting
- Evaluation metric: Answer accuracy

## 3. Experiment A — Direct Prompting

### Exact Prompt

```text
You are a mathematical problem-solving assistant.
Solve the following five mathematical reasoning problems.

Instructions:
- Read each problem carefully.
- Calculate the correct answer.
- Do not provide intermediate calculation steps.
- Provide only the final answer for each problem.
- Include appropriate units.

PROBLEMS:
Q1. A shopkeeper purchases 12 notebooks for ₹40 each and sells all of them for ₹55 each. Calculate the total profit.
Q2. A can complete a task in 12 days, while B can complete the same task in 18 days. How many days will they take to complete the task working together?
Q3. A student's monthly allowance is ₹8,000. They spend 25% on food and 30% of the remaining amount on transportation. How much money remains?
Q4. A car travels 120 km at 60 km/h and then another 180 km at 90 km/h. Calculate its average speed for the entire journey.
Q5. A father is currently three times as old as his son. After 10 years, the father will be twice as old as his son. Find their current ages.

OUTPUT FORMAT:
Q1: [Final Answer]
Q2: [Final Answer]
Q3: [Final Answer]
Q4: [Final Answer]
Q5: [Final Answer]
```

### Actual Raw Model Output

```text
Q1: ₹180 profit
Q2: 7.2 days
Q3: ₹4,200
Q4: 75 km/h
Q5: Father: 30 years; Son: 10 years
```

## 4. Experiment B — Chain-of-Thought Prompting

### Exact Prompt

```text
You are an expert mathematical problem-solving assistant.
Solve the following five mathematical reasoning problems.

Instructions:
- Read each problem carefully.
- Break each problem into logical calculation steps.
- Show the relevant formulas and intermediate calculations.
- Explain each calculation briefly and clearly.
- Verify the final answer where appropriate.
- Include appropriate units.
- Present a clearly identified final answer for each question.

PROBLEMS:
Q1. A shopkeeper purchases 12 notebooks for ₹40 each and sells all of them for ₹55 each. Calculate the total profit.
Q2. A can complete a task in 12 days, while B can complete the same task in 18 days. How many days will they take to complete the task working together?
Q3. A student's monthly allowance is ₹8,000. They spend 25% on food and 30% of the remaining amount on transportation. How much money remains?
Q4. A car travels 120 km at 60 km/h and then another 180 km at 90 km/h. Calculate its average speed for the entire journey.
Q5. A father is currently three times as old as his son. After 10 years, the father will be twice as old as his son. Find their current ages.

OUTPUT FORMAT:
For each question, provide:
- Given information
- Formula or approach
- Calculation steps
- Final answer

At the end, provide a summary table of all five answers.
```

### Actual Raw Model Output

```text
Q1. Profit and Loss
- Cost price = ₹40
- Selling price = ₹55
- Profit per notebook = ₹55 - ₹40 = ₹15
- Total profit = ₹15 × 12
Final answer: ₹180 profit

Q2. Work and Time
- A's one-day work = 1/12
- B's one-day work = 1/18
- Combined work = 1/12 + 1/18 = 5/36
- Total time = 36/5 = 7.2 days
Final answer: 7.2 days

Q3. Percentage
- Monthly allowance = ₹8,000
- Food expenditure = ₹2,000
- Remaining = ₹6,000
- Transportation expenditure = ₹1,800
- Final remaining amount = ₹4,200
Final answer: ₹4,200

Q4. Average Speed
- First journey time = 120/60 = 2 hours
- Second journey time = 180/90 = 2 hours
- Total distance = 300 km
- Total time = 4 hours
- Average speed = 300/4
Final answer: 75 km/h

Q5. Logical Reasoning — Ages

Let the son's current age be x.
- Father's age = 3x
- After 10 years: 3x + 10 = 2(x + 10)
- 3x + 10 = 2x + 20
- x = 10
Final answer: Father = 30 years; Son = 10 years
```

## 5. Performance Comparison

| Metric | Direct | Chain-of-Thought |
| --- | --- | --- |
| Total questions | 5 | 5 |
| Correct answers | 5 | 5 |
| Incorrect answers | 0 | 0 |
| Accuracy | 100% | 100% |
| Intermediate steps | No | Yes |

## 6. Analysis

1. Both techniques achieved 100% accuracy.
2. Chain-of-Thought provided intermediate calculations that made solutions easier to verify.
3. Direct prompting generated shorter responses.
4. Chain-of-Thought did not improve measured accuracy in this dataset.
5. Intermediate calculations provided better error-tracing opportunities.

## 7. Limitations

- Only five mathematical problems were tested.
- All five problems were solved correctly by both techniques.
- The experiment does not establish that Chain-of-Thought always improves accuracy.
- Independent fresh-chat runs are required for reproducibility.

## 8. Conclusion

Both Direct Prompting and Chain-of-Thought Prompting successfully solved all five mathematical reasoning problems, achieving 100% accuracy.

However, Chain-of-Thought prompting provided transparent intermediate calculations, making the answers easier to understand and verify.

The experiment demonstrates that requesting step-by-step explanations can improve the interpretability of model outputs even when measured final-answer accuracy remains unchanged.

## 9. Independent Fresh-Chat Verification

### Direct Prompting Fresh-Chat Reproduction (Verified)

- **Result**: `5 / 5` correct (`100%` accuracy against `datasets/reasoning_problems.md`)
- **Raw Output**:

```text
Q1: ₹180

Q2: 7.2 days

Q3: ₹4,200

Q4: 75 km/h

Q5: Father: 30 years; Son: 10 years
```

### Chain-of-Thought Fresh-Chat Reproduction (Verified)

- **Result**: `5 / 5` correct (`100%` accuracy against `datasets/reasoning_problems.md`)
- **Raw Output Summary**:
  - `Q1`: ₹180 Profit
  - `Q2`: 7.2 days
  - `Q3`: ₹4,200
  - `Q4`: 75 km/h
  - `Q5`: Son: 10 years; Father: 30 years

> **Status: Verified** — Both Direct Prompting and Chain-of-Thought Prompting have been independently reproduced in fresh ChatGPT conversations (`5/5` = `100%` each).
