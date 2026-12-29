# Structured Output Test Dataset

## Objective

Test the ability of an LLM to extract structured information from different natural-language inputs.

## Test Cases

### T1 — Simple Input

Rahul Patel booked an appointment on 15 January 2027. The consultation fee is ₹2,500.

Expected:
- `name`: `Rahul Patel`
- `date`: `2027-01-15`
- `amount`: `2500`

### T2 — Messy Paragraph

Hey, just confirming that Priya Shah has her appointment scheduled for March 5, 2027. Please note that the payment she needs to make is 3500 rupees.

Expected:
- `name`: `Priya Shah`
- `date`: `2027-03-05`
- `amount`: `3500`

### T3 — Informal Message

Amit Kumar paid 1200 INR for his booking on 20/04/2027.

Expected:
- `name`: `Amit Kumar`
- `date`: `2027-04-20`
- `amount`: `1200`

### T4 — Missing Information

Neha Verma has an appointment on 10 May 2027. The payment amount hasn't been decided yet.

Expected:
- `name`: `Neha Verma`
- `date`: `2027-05-10`
- `amount`: `null`

### T5 — Different Formatting

On 25th June 2027, a booking was made by Karan Mehta. Amount due: INR 4,750.

Expected:
- `name`: `Karan Mehta`
- `date`: `2027-06-25`
- `amount`: `4750`

## Evaluation Criteria

Each output must:
1. Contain valid JSON syntax.
2. Include all three required fields.
3. Use the correct data types.
4. Follow the specified date format.
5. Extract the correct values.
6. Use `null` for missing information.

A test passes only when all six criteria are satisfied.
