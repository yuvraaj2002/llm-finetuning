![LLM fine-tuning: apricot light focused through adjustable terracotta panels](assets/llm-finetuning-banner.png)

# LLM Fine-tuning

A learning and experimentation project exploring how pretrained language models can be adapted to specific tasks and behaviors.

## What is fine-tuning?

A pretrained language model learns broad patterns from its original training data. Fine-tuning continues training on a smaller, curated dataset to adjust how the model responds—for example, following a particular output format, handling domain-specific examples, or producing useful summaries.

Unlike prompting, fine-tuning changes model parameters or trains additional parameters such as adapters. It can improve consistency on a well-defined task, but it does not guarantee factual correctness or replace evaluation.

## Where it fits

| Approach | What changes | Typical purpose |
| --- | --- | --- |
| Prompting | Instructions and examples in the input | Guide behavior without training |
| Retrieval-augmented generation (RAG) | Evidence supplied at inference time | Ground answers in external information |
| Fine-tuning | Model weights or adapter parameters | Adapt learned behavior to a task |

These approaches can be combined. Fine-tuning is not a dependable substitute for a searchable, up-to-date knowledge source.

## Core concepts

- **Supervised fine-tuning (SFT):** train on examples of inputs and desired responses.
- **Full fine-tuning:** update all model parameters, usually requiring more training resources.
- **LoRA:** train small low-rank updates while keeping the base model weights frozen.
- **QLoRA:** combine a quantized, frozen base model with trainable low-rank adapters to reduce training memory requirements.
- **Evaluation:** compare the adapted model against the original on held-out examples, checking both improvements and regressions.

## Initial direction

The first area of interest is **structured session summarization for an agent harness**: preserving goals, constraints, decisions, evidence, and next steps while reducing the context needed to continue a task.

This is an intended experiment, not an implemented or validated capability. The existing local model will provide a baseline before any fine-tuning is attempted.

## Planned workflow

1. Define the target behavior and measurable acceptance criteria.
2. Establish a baseline with the unmodified model and a clear prompt.
3. Curate and inspect training examples; separate training, validation, and test data to avoid leakage.
4. Run a small training experiment and record its configuration.
5. Compare task quality, retained facts, output length, and inference behavior against the baseline.
6. Inspect failure cases and document what changed before increasing the experiment size.

## Project status

Repository setup and introductory documentation only. No dataset, training pipeline, trained adapter, or benchmark results have been added yet.

Local datasets, checkpoints, model artifacts, credentials, and experiment outputs are excluded from Git by default. Review data permissions and remove private information before sharing any examples.

## Guiding principle

**Define the behavior. Measure the baseline. Train deliberately. Verify the improvement.**
