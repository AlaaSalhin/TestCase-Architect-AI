# TestCase Architect AI

An AI-powered requirement-to-test-case generator that combines rule-based test design, retrieval-augmented QA guidance, and Gemini enhancement to produce structured, high-quality software test cases.

## Overview
TestCase Architect AI is a QA-focused portfolio project designed to transform requirements and user stories into practical, structured test cases. It combines three layers:

- **rule-based requirement parsing**
- **RAG over a QA knowledge base using Hugging Face embeddings + FAISS**
- **Gemini 2.5 Flash enhancement for better wording and broader coverage**

The system generates positive, negative, boundary, and validation test cases, builds a requirement-to-test traceability table, includes evaluation checks, and provides a notebook-friendly interactive UI.

## Business Problem
Writing good test cases from requirements is time-consuming and often inconsistent. Teams may miss negative paths, edge cases, or clear expected results. This project addresses that problem by automating the first draft of test design while keeping the outputs structured, readable, and useful for QA workflows.

## Solution
The system accepts a requirement or user story as input, retrieves relevant QA guidance from a small knowledge base, generates a structured draft test suite using rule-based logic, and then refines that output using Gemini 2.5 Flash. The final output is displayed in an interactive UI and can be exported as CSV or JSON.

## Core Features
- Requirement and user story parsing
- Actor, action, and topic extraction
- RAG-based QA guidance retrieval
- Positive test case generation
- Negative test case generation
- Boundary test generation
- Validation and error-handling test generation
- Requirement-to-test traceability table
- Evaluation metrics
- Interactive notebook UI
- CSV and JSON export

## Architecture

```mermaid
flowchart TD
    A[Requirement / User Story Input] --> B[Requirement Parser]
    B --> C[Actor, Action, Topic Extraction]
    A --> D[QA Knowledge Base]
    D --> E[Hugging Face Embeddings]
    E --> F[FAISS Retriever]
    C --> G[Rule-Based Draft Test Generator]
    F --> G
    G --> H[Structured Draft Test Cases]
    H --> I[Gemini 2.5 Flash Enhancement]
    I --> J1[Positive Cases]
    I --> J2[Negative Cases]
    I --> J3[Boundary Cases]
    I --> J4[Validation Cases]
    J1 --> K[Structured Formatter]
    J2 --> K
    J3 --> K
    J4 --> K
    K --> L[Traceability Table]
    K --> M[Evaluation Checks]
    K --> N[Interactive UI + Export]
```

## Architecture Explanation
- **Requirement Parser:** Extracts the core meaning of the requirement or user story.
- **Actor, Action, Topic Extraction:** Identifies the user role, intended action, and the likely feature domain.
- **QA Knowledge Base:** Stores short guidance on QA concepts such as positive testing, negative testing, boundary testing, validation rules, and traceability.
- **Hugging Face Embeddings:** Converts the QA knowledge base into vector representations for semantic retrieval.
- **FAISS Retriever:** Finds the most relevant QA guidance for the given requirement.
- **Rule-Based Draft Test Generator:** Produces a stable first version of the test cases using templates and requirement cues.
- **Gemini 2.5 Flash Enhancement:** Refines the draft output, improves wording, and expands edge cases while keeping the response structured.
- **Structured Formatter:** Organizes the final output into a clean test case table.
- **Traceability Table:** Maps the requirement to generated test cases.
- **Evaluation Checks:** Measures test count, coverage signals, duplicate titles, and completeness.
- **Interactive UI + Export:** Allows users to generate, inspect, and export results easily.

## Tech Stack
- Python
- Pandas
- ipywidgets
- Sentence Transformers
- FAISS
- Google Gemini API
- Gemini 2.5 Flash
- Jupyter / Google Colab

## Input
A requirement or user story in plain text.

Example:
> As a user, I want to reset my password using email OTP, so that I can regain access to my account securely.

## Output
The system generates:
- structured test cases
- test type
- title
- steps
- expected result
- priority
- requirement-to-test traceability table
- evaluation summary

## RAG Component
This project uses a lightweight retrieval-augmented design for QA guidance.

The RAG layer includes:
- a small QA knowledge base
- Hugging Face sentence embeddings
- FAISS similarity search

This helps ground the generated test cases in QA-oriented rules and best practices rather than relying only on prompting.

## LLM Enhancement
Gemini 2.5 Flash is used as a refinement layer, not the sole generator.

The rule-based component ensures structure and consistency.  
The LLM improves:
- wording quality
- expected result clarity
- edge case coverage
- professional QA phrasing

## Interactive Testing UI
The notebook includes an interactive interface where users can:
- enter a requirement
- generate test cases
- inspect retrieved QA guidance
- view traceability
- review evaluation metrics
- export results as CSV or JSON

This makes the project more usable and presentation-friendly.

## Evaluation
The project includes simple evaluation checks:
- number of generated test cases
- type distribution
- duplicate title count
- completeness score
- coverage signals for positive, negative, boundary, and validation testing

These checks help confirm that the output is structured and balanced.

## Why This Project Matters
This project demonstrates:
- requirements analysis
- QA and software testing knowledge
- retrieval-augmented generation
- structured AI outputs
- interactive UX in notebooks
- practical business value for software delivery workflows

It is especially strong as a portfolio project because it combines software engineering, GenAI, and usability in one clear use case.

## Project Structure
testcase-architect-ai/
- testcase_architect_ai.ipynb
- README.md
- testcase_architect_output.csv
- testcase_architect_output.json
- images/

## How to Run
1. Open the notebook in Google Colab or Jupyter.
2. Add your Gemini API key in the code cell.
3. Run the main project cell.
4. Enter a requirement or user story in the interactive UI.
5. Click **Generate Test Cases**.
6. Review the test cases, traceability table, and evaluation output.
7. Export as CSV or JSON if needed.

## Example Use Cases
- requirement-to-test generation
- QA workflow support
- software testing demo
- validation of business rules
- edge case generation
- requirement traceability demo

## Future Improvements
- support for multiple requirements at once
- upload and parse requirement documents
- richer QA knowledge base
- severity vs priority separation
- test suite filtering by type
- Gradio or Streamlit web app version
- integration with test management formats

