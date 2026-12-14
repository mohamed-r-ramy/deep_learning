# LLM Comparison Benchmark — Implementation

## Project Overview

This notebook implements a small benchmark to compare four Large Language Models (LLMs) using the same three technical questions. It measures how each model performs in terms of response quality, response time, and token usage.

The experiment compares one locally executed model with models accessed through cloud APIs.

## What Was Implemented

### 1. Environment Setup

The notebook installs and imports the required libraries:

- `transformers` and `accelerate` for loading and running the local Qwen model.
- `torch` for model execution and GPU availability detection.
- `groq` for connecting to Groq-hosted models.
- `google-genai` for connecting to the Gemini API.
- `pandas` for organizing the collected benchmark results.

The notebook retrieves the Groq and Google API keys from Google Colab Secrets rather than writing the keys directly into the notebook.

It also checks whether CUDA is available and selects `cuda` when possible, otherwise using `cpu`.

### 2. Benchmark Questions

Three questions are stored in a Python list and reused for every model, ensuring that all models receive the same prompts:

1. **Normalization:** The difference between Batch Normalization and Layer Normalization, including why Transformers commonly use Layer Normalization.
2. **LLM Adaptation:** A comparison of RAG and Fine-Tuning for working with private company documents.
3. **CNN Calculation:** The output tensor shape and number of learnable parameters for a specified `Conv2d` layer.

### 3. Local Model — Qwen2.5-1.5B

The notebook loads `Qwen/Qwen2.5-1.5B-Instruct` using Hugging Face Transformers.

A function named `ask_qwen()`:

- Formats the prompt using the model's chat template.
- Tokenizes the input.
- Counts the input tokens.
- Generates an answer with a maximum of 512 new tokens.
- Uses deterministic generation (`do_sample=False`).
- Measures the generation time.
- Extracts the generated answer and output-token count.

The function is then run for all three benchmark questions.

### 4. Cloud Models — GPT-OSS-20B and GPT-OSS-120B

The notebook connects to the Groq API and evaluates these two model IDs:

- `openai/gpt-oss-20b`
- `openai/gpt-oss-120b`

The shared `ask_groq()` function sends each question to the selected model with:

- A system instruction describing the expected technical role.
- `temperature=0` for deterministic responses.
- `max_tokens=1024` as the output limit.

For each request, it records the returned answer, input tokens, output tokens, and response latency.

### 5. Cloud Model — Gemini-3.5-Flash-Lite

The notebook also evaluates the Gemini model using the Google Gen AI SDK and the model ID `gemini-3.5-flash-lite`.

The `ask_gemini()` function:

- Sends the benchmark question to Gemini.
- Uses a technical system instruction.
- Sets `temperature=0`.
- Allows up to 2048 output tokens.
- Records the response, token usage, and latency.
- Retries a failed request up to three times, waiting four seconds between attempts.

Before running Gemini, the notebook removes any earlier Gemini entries from the results list to avoid duplicating partial results if that section is executed again.

### 6. Results Collection and Inspection

Each model's response is saved as a record in the shared `results` list. Each record contains:

- Model name
- Question ID
- Question text
- Model answer
- Input-token count
- Output-token count
- Response latency in seconds

The notebook converts the collected records into a Pandas DataFrame. It then displays the full responses grouped by question, together with the measured time and token counts.

This makes it possible to inspect the actual answers before assigning quality scores, rather than relying only on timing or token statistics.

## Evaluation Criteria

The benchmark report evaluates the models on a 1–5 answer-quality scale. The evaluation focuses on:

- Whether the technical explanation is correct.
- Whether the answer addresses the complete question.
- Whether the response is complete or truncated.
- Whether the CNN calculation reaches the expected result.

For Q3, the expected result is:

- **Output shape:** `(16, 32, 32)` in channel-first format.
- **Number of learnable parameters:** `448`, including bias.

Parameter calculation:

`(Input Channels × Kernel Height × Kernel Width + 1 bias per filter) × Number of Filters`

`(3 × 3 × 3 + 1) × 16 = 28 × 16 = 448`

With stride 1 and padding 1, the 32 × 32 spatial dimensions remain unchanged.

## Benchmark Outcome

According to the recorded benchmark report:

| Model | Average Score | General Observation |
|---|---:|---|
| Qwen2.5-1.5B | 1.67/5 | Slower local inference and weak results on the tested questions. |
| GPT-OSS-20B | 1.67/5 | Fast, but its output limit was exhausted by internal reasoning on Q1 and Q2, leaving no final answers. |
| GPT-OSS-120B | 4.67/5 | Strong answer quality with low latency. |
| Gemini-3.5-Flash-Lite | 5.00/5 | Highest score, but considerably slower responses in this test. |

## Final Model Selection

**GPT-OSS-120B through the Groq API** was selected as the preferred model for this benchmark.

It provided a strong balance between technical accuracy and response speed, achieving an average score of 4.67/5 with an average response time of approximately 2.3 seconds.

Gemini achieved the highest quality score, but its higher latency made GPT-OSS-120B the preferred option when responsiveness is also important.

## How to Run the Notebook

1. Open `Task_1.ipynb` in Google Colab.
2. Add `GROQ_API_KEY` and `GOOGLE_API_KEY` to Colab Secrets.
3. Enable access to the secrets from the notebook.
4. Run the notebook cells in order.
5. Make sure the runtime has an appropriate GPU if you want to run Qwen locally on CUDA. The notebook can fall back to CPU, but execution may be slower.
6. Review the full model answers and benchmark measurements in the final results section.

## Notes and Scope

- The notebook records model outputs, token counts, and latency; the 1–5 quality scores shown in the benchmark summary are evaluation results reported separately.
- The reported timings are measurements from the environment and API conditions used during this experiment. They may vary across runs.
- The selected model is the conclusion of this specific three-question benchmark, not a claim that it is the best model for every task or workload.
