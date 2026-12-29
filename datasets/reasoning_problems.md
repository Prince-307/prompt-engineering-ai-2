# Chain-of-Thought Reasoning Dataset

## Objective

Evaluate LLM mathematical reasoning using five multi-step problems.

## Test Problems

1. **Profit and Loss**: A shopkeeper purchases 12 notebooks for ₹40 each and sells all of them for ₹55 each. Calculate the total profit.
2. **Work and Time**: A can complete a task in 12 days, while B can complete the same task in 18 days. How many days will they take to complete the task working together?
3. **Percentage**: A student's monthly allowance is ₹8,000. They spend 25% on food and 30% of the remaining amount on transportation. How much money remains?
4. **Average Speed**: A car travels 120 km at 60 km/h and then another 180 km at 90 km/h. Calculate its average speed for the entire journey.
5. **Age Problem**: A father is currently three times as old as his son. After 10 years, the father will be twice as old as his son. Find their current ages.

## Ground Truth Answer Key

| Question | Correct Answer |
| --- | --- |
| Q1 | ₹180 profit |
| Q2 | 7.2 days |
| Q3 | ₹4,200 |
| Q4 | 75 km/h |
| Q5 | Father: 30 years; Son: 10 years |

## Evaluation

`Accuracy = (Correct Answers / Total Questions) × 100`

Both prompting methods must be evaluated using the same five problems.
