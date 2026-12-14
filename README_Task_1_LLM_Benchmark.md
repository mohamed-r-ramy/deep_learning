# Task 1: LLM Comparison Benchmark

## Overview

This benchmark compares four Large Language Models (LLMs) across three technical questions covering:

- Deep Learning concepts
- LLM adaptation and system design
- Mathematical accuracy in CNN calculations

The goal is to evaluate the trade-offs between local model execution and cloud APIs, considering answer quality, latency, and token usage.

## Benchmark Questions

All four models were evaluated using the exact same three questions.

### Q1 — Batch Normalization vs. Layer Normalization

> Explain the difference between Batch Normalization and Layer Normalization, and why Transformers prefer Layer Normalization over Batch Normalization.

### Q2 — RAG vs. Fine-Tuning

> Compare RAG (Retrieval-Augmented Generation) and Fine-Tuning for adapting an LLM to private company documents. When should an engineer choose each approach?

### Q3 — CNN Output Shape and Parameters

> A Convolutional Neural Network takes an RGB input image of shape (3, 32, 32) and passes it through a Conv2d layer with 16 filters, kernel size 3x3, stride 1, and padding 1. Calculate: (1) the exact output tensor shape, and (2) the total number of learnable parameters (including bias) in this Conv2d layer. Show your step-by-step math.

## Models Evaluated

| Model | Execution |
|---|---|
| Qwen2.5-1.5B | Local |
| GPT-OSS-20B | Groq API |
| GPT-OSS-120B | Groq API |
| Gemini-3.5-Flash-Lite | Google API |

## Benchmark Results

| Model | Execution | Q1 Score | Q1 Time | Q1 Tokens (In/Out) | Q2 Score | Q2 Time | Q2 Tokens (In/Out) | Q3 Score | Q3 Time | Q3 Tokens (In/Out) | Average Score |
|---|:---:|---:|---:|:---:|---:|---:|:---:|---:|:---:|:---:|---:|
| **Qwen2.5-1.5B** | Local | 2 | 22.51s | 48 / 471 | 2 | 23.18s | 56 / 512 | 1 | 23.77s | 118 / 512 | **1.67** |
| **GPT-OSS-20B** | Groq API | 0* | 1.44s | 108 / 1024 | 0* | 1.36s | 116 / 1024 | 5 | 1.18s | 176 / 926 | **1.67** |
| **GPT-OSS-120B** | Groq API | 4.5 | 2.40s | 108 / 1024 | 4.5 | 2.37s | 116 / 1024 | 5 | 2.21s | 176 / 950 | **4.67** |
| **Gemini-3.5-Flash-Lite** | Google API | 5 | 9.99s | 36 / 917 | 5 | 29.05s | 46 / 1087 | 5 | 66.46s | 108 / 757 | **5.00** |

\* **GPT-OSS-20B note:** The model used the full 1024-token output limit on internal reasoning traces in Q1 and Q2, leaving no final answer. Those questions were therefore assigned a score of 0.

## Evaluation Summary

- **Qwen2.5-1.5B:** The local model had relatively high response times and struggled with the technical questions, especially the CNN calculation in Q3.
- **GPT-OSS-20B:** It responded quickly, but the output-token limit was exhausted by internal reasoning in Q1 and Q2, so no final answers were returned for those questions.
- **GPT-OSS-120B:** It produced strong technical answers across all three questions, with an average score of 4.67/5 and an average latency of approximately 2.3 seconds.
- **Gemini-3.5-Flash-Lite:** It achieved a perfect score of 5/5, but its response time was significantly higher, reaching 66.46 seconds on Q3.

## Model Selection and Conclusion

### Selected Model: GPT-OSS-120B via Groq API

GPT-OSS-120B was selected because it offered the best balance between response quality and speed for this benchmark.

- **High accuracy:** It achieved an average score of 4.67/5 and handled the theoretical, system-design, and mathematical questions successfully.
- **Low latency:** Its response time was approximately 2.3 seconds per question.
- **Practical trade-off:** Gemini-3.5-Flash-Lite achieved a perfect score, but its much higher latency makes it less suitable for applications that require fast responses.

Based on these results, GPT-OSS-120B via Groq API was chosen as the preferred model for the project benchmark.

## Key Takeaway

The benchmark demonstrates that model selection should consider more than answer quality alone. Accuracy, response latency, token limits, and execution method all affect whether a model is suitable for a practical application.
