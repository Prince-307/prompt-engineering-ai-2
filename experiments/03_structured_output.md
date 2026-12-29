# Experiment 3: Structured Output and JSON Schema Reliability

## 1. Objective

To evaluate the ability of an LLM to generate valid JSON following a predefined schema using explicit prompting instructions and multiple test inputs.

## 2. Experimental Setup

- Model: ChatGPT
- Task: Information extraction
- Output format: JSON
- Required fields: `name`, `date`, `amount`
- Number of test cases: 5
- Missing values: `null`
- Evaluation: Syntax, schema compliance and extraction accuracy

## 3. JSON Schema

The required JSON object contains:
- `name`: String or `null`
- `date`: String or `null` in `YYYY-MM-DD` format
- `amount`: Number or `null`

Additional properties are not allowed.

Formal schema: [schemas/record.schema.json](../schemas/record.schema.json)

## 4. Actual Prompt

```text
You are a structured information extraction system.
Your task is to extract the following information from an input paragraph:
- name
- date
- amount

REQUIRED JSON SCHEMA
{
  "name": "string or null",
  "date": "YYYY-MM-DD or null",
  "amount": "number or null"
}

STRICT INSTRUCTIONS
- Return only valid JSON.
- Do not include Markdown code fences.
- Do not include explanations or additional text.
- Always include all three required keys.
- The name must be a string or null.
- The date must use YYYY-MM-DD format or null.
- The amount must be a JSON number or null, without currency symbols.
- Convert dates into ISO 8601 date format (YYYY-MM-DD).
- Convert currency values into numeric amounts.
- If information is missing, return null. Never invent missing information.
- Do not add additional keys.
- Ensure that the JSON syntax is valid.

EXAMPLES

Input:
"Rahul Patel booked an appointment on 15 January 2027. The consultation fee is ₹2,500."
Output:
{
  "name": "Rahul Patel",
  "date": "2027-01-15",
  "amount": 2500
}

Input:
"Neha Verma has an appointment on 10 May 2027. The payment amount hasn't been decided yet."
Output:
{
  "name": "Neha Verma",
  "date": "2027-05-10",
  "amount": null
}

TASK
Extract the information from the following input.
[PASTE ONE TEST INPUT HERE]
Return only the JSON object.
```

## 5. Actual Raw Model Outputs

### Test 1

Input:
```text
Rahul Patel booked an appointment on 15 January 2027. The consultation fee is ₹2,500.
```

Raw output:
[Paste actual output.]

### Test 2

Input:
```text
Hey, just confirming that Priya Shah has her appointment scheduled for March 5, 2027. Please note that the payment she needs to make is 3500 rupees.
```

Raw output:
[Paste actual output.]

### Test 3

Input:
```text
Amit Kumar paid 1200 INR for his booking on 20/04/2027.
```

Raw output:
[Paste actual output.]

### Test 4

Input:
```text
Neha Verma has an appointment on 10 May 2027. The payment amount hasn't been decided yet.
```

Raw output:
[Paste actual output.]

### Test 5

Input:
```text
On 25th June 2027, a booking was made by Karan Mehta. Amount due: INR 4,750.
```

Raw output:
[Paste actual output.]

## 6. Evaluation Results

| Test | Valid JSON | Schema compliant | Correct extraction | Result |
| --- | --- | --- | --- | --- |
| T1 | Pending | Pending | Pending | Pending |
| T2 | Pending | Pending | Pending | Pending |
| T3 | Pending | Pending | Pending | Pending |
| T4 | Pending | Pending | Pending | Pending |
| T5 | Pending | Pending | Pending | Pending |

## 7. Success Rate

`Success Rate = (Fully Successful Tests / Total Tests) × 100`

The success rate will be calculated after all five actual outputs are evaluated.

## 8. Analysis

To be completed using actual experimental outputs.

The analysis will examine:
- Whether explicit JSON instructions improve formatting.
- Whether the schema prevents missing or extra fields.
- Whether `null` values are handled correctly.
- Whether different date formats are converted consistently.
- Whether all extracted values match the original input.

## 9. Limitations

- Only five test inputs are used.
- Prompt-based JSON generation does not guarantee schema compliance.
- API-level structured output enforcement has not been evaluated unless separately tested.
- Results may vary across model versions and repeated runs.

## 10. Conclusion

To be completed after evaluating all five test cases.
