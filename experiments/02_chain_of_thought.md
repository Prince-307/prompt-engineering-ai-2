# Experiment 2: Chain-of-Thought Prompting

## 1. Objective

To compare direct prompting with Chain-of-Thought prompting on multi-step mathematical reasoning problems.

## 2. Experimental Setup

- Model: ChatGPT
- Task: Mathematical reasoning
- Number of test problems: 5
- Experiment A: Direct prompting
- Experiment B: Chain-of-Thought prompting

## 3. Experiment A — Direct Prompting

### Actual Prompt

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

[Paste unedited model output.]

## 4. Experiment B — Chain-of-Thought Prompting

### Actual Prompt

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

[Paste unedited model output.]

## 5. Expected Answers

| Question | Correct Answer |
| --- | --- |
| Q1 | ₹180 profit |
| Q2 | 7.2 days |
| Q3 | ₹4,200 |
| Q4 | 75 km/h |
| Q5 | Father: 30 years; Son: 10 years |

## 6. Performance Comparison

| Metric | Direct | Chain-of-Thought |
| --- | --- | --- |
| Total problems | 5 | 5 |
| Correct answers | Pending | Pending |
| Incorrect answers | Pending | Pending |
| Accuracy | Pending | Pending |

## 7. Analysis

To be completed after evaluating actual model outputs.

The analysis will examine whether requesting intermediate calculations improves answer accuracy, helps identify calculation errors, and makes the final answers easier to verify.

## 8. Limitations

- Only five mathematical problems are evaluated.
- Results may depend on the selected model.
- A single experiment does not establish general performance improvements.
- Correct final answers do not necessarily establish that every intermediate calculation is valid.

## 9. Conclusion

To be completed using actual experimental results.
