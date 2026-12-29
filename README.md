# Prompt Engineering — AI-2

## Overview

A hands-on exploration of prompt engineering techniques for improving the reliability, consistency and usability of Large Language Models (LLMs).

This project investigates three important prompting techniques through practical experiments, actual model outputs and performance analysis.

## Learning Objectives

- Understand Zero-Shot and Few-Shot Prompting.
- Explore Chain-of-Thought Prompting for multi-step reasoning.
- Generate structured JSON outputs using schema-based instructions.
- Evaluate LLM responses using accuracy and reliability metrics.
- Understand the strengths and limitations of different prompting techniques.

## Experiments

| No. | Experiment | Task |
| --- | --- | --- |
| 01 | Zero-Shot vs Few-Shot | Sentiment Classification |
| 02 | Chain-of-Thought | Mathematical Reasoning |
| 03 | Structured Output | JSON Information Extraction |

## Repository Structure

```text
prompt-engineering-ai-2/
│
├── README.md
├── final_report.md
│
├── experiments/
│   ├── 01_zero_shot_vs_few_shot.md
│   ├── 02_chain_of_thought.md
│   └── 03_structured_output.md
│
├── datasets/
│   ├── sentiment_test_cases.md
│   ├── reasoning_problems.md
│   └── json_test_cases.md
│
└── schemas/
    └── record.schema.json
```

## Tools and Technologies

- ChatGPT
- OpenAI Playground
- JSON Schema
- JSON Validator
- GitHub
- GitHub Desktop
- Markdown

## Preliminary Results

| Technique | Test Cases | Result |
| --- | --- | --- |
| Zero-Shot | 10 | 100% |
| Few-Shot | 10 | 100% |
| Direct Prompting | 5 | 100% |
| Chain-of-Thought | 5 | 100% |
| Structured Output | 5 | 100% |

These results have been verified against the documented datasets. All five Experiment 3 JSON objects passed validation against [schemas/record.schema.json](schemas/record.schema.json), and independent fresh-chat runs verified Experiment 1 (Zero-Shot and Few-Shot), Experiment 2 (Direct and Chain-of-Thought), and Experiment 3's canonical T2 input.

## Key Learnings

1. Clear instructions help guide model behavior.
2. Few-shot examples demonstrate desired response patterns.
3. Chain-of-Thought prompting can improve solution transparency.
4. Structured-output instructions help maintain consistent JSON formatting.
5. Prompt design should depend on the task and expected output.

## Documentation

See [Final Report](final_report.md) for the complete experiment analysis.

## Author

AI-2 — Prompt Engineering Milestone

## License

This project is created for educational and experimental purposes.