# Experiment 3: Structured Output and JSON Schema Reliability

## 1. Objective

To evaluate whether an LLM can consistently extract information from natural-language inputs and generate valid JSON following a predefined schema.

## 2. Experimental Setup

- Model: ChatGPT
- Task: Information extraction
- Output format: JSON
- Required fields: `name`, `date`, `amount`
- Number of test cases: 5
- Missing values: `null`
- Evaluation: JSON syntax, schema compliance and extraction accuracy

## 3. JSON Schema

The output contains three required properties:
- `name`: String or `null`
- `date`: String or `null`, using `YYYY-MM-DD` format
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

### T1 — Simple Input

Input: `Rahul Patel booked an appointment on 15 January 2027. The consultation fee is ₹2,500.`

```json
{ "name": "Rahul Patel", "date": "2027-01-15", "amount": 2500 }
```

### T2 — Messy Paragraph

- **Canonical Dataset Input** (`datasets/json_test_cases.md`): `Hey, just confirming that Priya Shah has her appointment scheduled for March 5, 2027. Please note that the payment she needs to make is 3500 rupees.`
- **Original Archived Input**: `Priya Shah's appointment is scheduled for March 5, 2027. Payment is 3500 rupees.`
- **Original Archived Output** (from the abbreviated input above):

```json
{ "name": "Priya Shah", "date": "2027-03-05", "amount": 3500 }
```

- **Canonical-Input Rerun Status**: **Verified** — Independently reproduced in a fresh ChatGPT conversation using the canonical dataset wording:

```json
{
  "name": "Priya Shah",
  "date": "2027-03-05",
  "amount": 3500
}
```

### T3 — Informal Message

Input: `Amit Kumar paid 1200 INR for his booking on 20/04/2027.`

```json
{ "name": "Amit Kumar", "date": "2027-04-20", "amount": 1200 }
```

### T4 — Missing Information

Input: `Neha Verma has an appointment on 10 May 2027. The payment amount hasn't been decided yet.`

```json
{ "name": "Neha Verma", "date": "2027-05-10", "amount": null }
```

### T5 — Different Formatting

Input: `On 25th June 2027, a booking was made by Karan Mehta. Amount due: INR 4,750.`

```json
{ "name": "Karan Mehta", "date": "2027-06-25", "amount": 4750 }
```

## 6. Performance Evaluation

| Test | JSON Syntax | Schema Compliance | Extraction |
| --- | --- | --- | --- |
| T1 | Pass | Pass | Correct |
| T2 | Pass | Pass | Correct (archived abbreviated input and canonical fresh-chat rerun both verified) |
| T3 | Pass | Pass | Correct |
| T4 | Pass | Pass | Correct |
| T5 | Pass | Pass | Correct |

*Note: All five JSON outputs passed schema validation against `schemas/record.schema.json`. Schema validity alone does not prove extraction accuracy; extraction accuracy was verified separately against `datasets/json_test_cases.md`.*

## 7. Success Rate

- Fully successful expected outputs: `5`
- Total test cases: `5`
- Preliminary success rate: `(5 / 5) × 100 = 100%`

## 8. Analysis

- All five outputs contained the three required fields.
- All outputs followed valid JSON syntax on inspection.
- Different date formats were converted into the required `YYYY-MM-DD` format.
- Currency symbols and currency labels were removed from numeric amounts.
- The missing payment amount in T4 was correctly represented as `null` instead of being invented.
- Explicit schema instructions and output examples helped establish a consistent response format.

## 9. Limitations

- Only five test cases were evaluated.
- T1, T3, T4, and T5 outputs were generated within the initial conversation; T2 was additionally verified in an independent fresh-chat run using the canonical dataset wording (`datasets/json_test_cases.md`).
- An earlier archived T2 input differed in wording from the canonical dataset (`datasets/json_test_cases.md`), though both produced the same extracted fields.
- Schema validity alone does not prove extraction accuracy.
- Prompt instructions alone do not guarantee structured-output compliance.
- API-level structured output enforcement was not evaluated.

## 10. Conclusion

The experiment achieved a preliminary success rate of 100%, with all five expected JSON outputs matching the required information.

Explicit JSON formatting instructions, field definitions, date normalization rules and missing-value handling helped produce consistent structured responses.

The experiment demonstrates the usefulness of structured-output prompting for extracting information from natural-language inputs. However, independent testing and automated schema validation are necessary before claiming fully verified reliability.
