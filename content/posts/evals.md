---
title: "Evaluations (Evals) for LLMs"
date: "2026-06-16"
draft: false
---

# Evaluations (Evals) for LLMs

Large language models are difficult to evaluate because they produce open-ended text rather than fixed labels. A model can be fluent, persuasive, and structurally polished while still being wrong, unsafe, or incapable of using tools correctly. Good evaluation needs to measure quality at multiple levels: correctness, usefulness, safety, instruction following, and system performance.

Evaluation refers to the process of measuring model quality.Evaluations can be used to:
- Compare model versions
- Measure progress on specific capabilities
- Identify failure modes

## Table of Contents
- [When to Evaluate the Model](#when-to-evaluate-the-model)
- [Why LLM Evaluation Is Hard](#why-llm-evaluation-is-hard)
- [Human Evaluation and Agreement](#human-evaluation-and-agreement)
- [Rule-Based Metrics](#rule-based-metrics)
- [LLM-as-a-Judge](#llm-as-a-judge)
- [Decomposed Factuality Evaluation](#decomposed-factuality-evaluation)
- [Evaluating Agentic Workflows](#evaluating-agentic-workflows)
- [Benchmarks](#benchmarks)
- [Offline vs. Online Evaluation](#offline-vs-online-evaluation)
- [Evaluation Types](#evaluation-types)
- [Evaluation Metrics by Use Case](#evaluation-metrics-by-use-case)
- [A Practical Framework for Running Evals](#a-practical-framework-for-running-evals)
- [Inspect AI](#inspect-ai)
- [Product and Application Evaluation](#product-and-application-evaluation)
- [The LLM Evaluation Lifecycle](#the-llm-evaluation-lifecycle)
- [Evaluation Setup](#evaluation-setup)
- [Building the Evaluation Dataset](#building-the-evaluation-dataset)
- [Resources](#resources)
- [Conclusion](#conclusion)

## When to Evaluate the Model

Evaluations are run throughout the LLM lifecycle:

- **Pre-training:** Measure whether the model predicts the next token correctly on a held-out dataset. [**Perplexity**](https://en.wikipedia.org/wiki/Perplexity) is a common metric and it measures how well the model predicts the next token in a sequence. Lower perplexity indicates better performance meaning the model is more confident in its predictions. 
- **Scaling-law analysis:** Study how performance improves as more data and compute are used.
- **Post-training:** Measure whether the model is aligned with human preferences. This is done using **human feedback** or **reward models**. 
- **Application:** In the application phase, evaluations are tailored to the workflow in which the model is used. Benchmarks such as MMLU, GSM8K, and BIG-Bench are used to estimate capabilities such as reasoning, coding, and knowledge. Product-specific evaluation should include human review, automated checks, and online experiments that align with the product's goals and user experience.

## Why LLM Evaluation Is Hard

Traditional ML evaluation often compares a prediction to a known label. For example, a classifier predicts `cat` or `dog` and you count errors. LLMs generate text, reasoning, and code in response to a prompt which is non-deterministic and open-ended. There may be many valid outputs for a given input, and the model may produce fluent but incorrect or unsafe text.

Evaluation should address:
- Is the answer factually correct?
- Did the model follow the instructions?
- Is it useful to the user?
- Did it use tools correctly?
- Is it safe and aligned with real-world goals?

These aspects cannot be captured by one metric.

## Human Evaluation and Agreement
Asking humans to score LLM outputs is the most direct way to evaluate an LLM as they are the closest proxy for real user experience.

The challenge is that different people will disagree on the scoring. Two reviewers may disagree whether a response is "helpful" or "relevant." **Agreement metrics** measure how often reviewers agree and whether that agreement is better than chance.

1. **Percent agreement** is the simplest measure, but it can be misleading because some agreement is expected by chance. More robust metrics correct for chance agreement.

Percent agreement is calculated as:

$$\text{Percent Agreement} = \frac{\text{Number of agreements}}{\text{Total number of comparisons}}$$

There are several ways to quantify agreement:
- **Cohen's kappa**: agreement between two raters after correcting for chance.

- **Fleiss' kappa**: agreement across multiple raters.

The general idea is:

$$\text{Kappa} = \frac{P_o - P_e}{1 - P_e}$$

where:
- $P_o$ is observed agreement
- $P_e$ is agreement expected by chance

These metrics help determine whether human judgments are reliable enough to serve as a gold standard.

Interpreting kappa values:
   - < 0: Less than chance agreement
   - 0.01–0.20: Slight agreement
   - 0.21–0.40: Fair agreement
   - 0.41–0.60: Moderate agreement
   - 0.61–0.80: Substantial agreement
   - 0.81–1.00: Almost perfect agreement

**Krippendorff's alpha**: a more general reliability metric for multiple raters and missing data.

It is calculated as:
$$\alpha = 1 - \frac{D_o}{D_e}$$

where:
- $D_o$ is observed disagreement
- $D_e$ is expected disagreement


Unlike Kappa, Krippendorff's alpha can handle any number of raters and different types of data (nominal, ordinal, interval, ratio) and computes disagreement rather than agreement. It is often preferred for complex evaluation tasks.

> Alpha is interpreted similarly to Kappa.

> Do not use Cohen's Kappa for LLM as a Judge evaluations when checking LLM answers against the ground truth as it is meant to measure agreement between peers where neither is assumed as correct.

## Rule-Based Metrics

Before LLM-as-a-judge became common, teams used reference-based metrics such as BLEU, ROUGE, and METEOR.

### METEOR
Originally designed for machine translation, METEOR balances precision and recall over words while penalizing disorder in word order.

$$\text{Score} = \text{F-score} \times (1 - \text{Penalty})$$

### BLEU
BLEU focuses on n-gram overlap between the predicted output and a reference answer. It also includes a brevity penalty to discourage extremely short outputs.

### ROUGE
ROUGE is widely used for summarization. It measures recall-oriented overlap, such as ROUGE-N or ROUGE-L.

These metrics are useful for narrow benchmark tasks, but they break down for open-ended generation because they are overly sensitive to wording and often miss semantic equivalence. A response can be correct and helpful but still score poorly because it does not match a reference phrase exactly.

## LLM-as-a-Judge

Many modern evaluation pipelines use a stronger LLM as a judge. The judge receives:
- the user prompt
- the model output
- the grading criteria

and then returns a rationale plus a score.

This scales much better than manual human review and is more flexible than static metrics.

### Best practices
- Ask for rationale before the final score.
- Prefer binary or simple rubric-based judgments over very fine-grained scoring.
- Use structured outputs (JSON schema) so judge results are easy to parse.
- Keep temperature low for reproducibility.

### Common judge biases
- **Position bias**: a judge prefers the first answer presented.
- **Verbosity bias**: longer answers may receive higher scores even when they are not better.
- **Self-enhancement bias**: a model may prefer outputs from its own family of models. e.g GPT-4 may prefer GPT-4 outputs over Claude outputs.

These biases can be reduced by swapping positions, explicitly telling the judge to ignore response length, and using independent judge models.

### Designing an LLM-as-a-Judge prompt
A good judge prompt should include:
- Context: the user prompt and any relevant background information.
- Instructions: clear grading criteria and scoring rubric.
- Output format: specify the expected output format, such as JSON or a structured table.
- Examples: provide a few examples of how to score different types of outputs.

#### Data split for training an LLM-as-a-Judge
When training an LLM to be a judge, it is important to split the data into training, validation, and test sets. This ensures that the model is evaluated on unseen data and helps prevent overfitting.

The training set contains examples used to teach or tune the judge.

The validation or development set is a larger set of examples used to refine the prompt and scoring criteria.

The test set is a separate set of examples used to evaluate the final performance of the judge model.

## Decomposed Factuality Evaluation

Factuality is often evaluated at the sentence or document level, but that can hide isolated mistakes. A better approach is to decompose text into atomic facts.

The process is:
1. Extract individual atomic facts from the answer.
2. Verify each fact against a trusted source.
3. Aggregate the results using a weighted score.

This helps detect partially correct answers where most of the response is right but a few critical claims are false.

## Evaluating Agentic Workflows

Agentic systems are harder to evaluate than single-turn models because they involve loops such as Reason -> Act -> Observe -> Reason again.

Common failure modes include:
- tool routing errors
- ignoring available tools
- hallucinating function names
- invalid tool arguments
- backend tool crashes
- drowning in excessive context

For agents, measuring only the final answer is usually insufficient. You need to evaluate tool-use quality, planning, reasoning traces, action correctness, and recovery from failures.

## Benchmarks

Benchmarks help characterize specific capabilities of an LLM. They are useful, but limited.

### Knowledge
- MMLU: broad academic and professional knowledge benchmark

### Reasoning
- AIME: challenging math problems
- PIQA: physical commonsense reasoning

### Coding
- SWE-bench: software engineering tasks based on real GitHub issues

### Safety
- HarmBench: harmful behavior and safety robustness

### Agentic performance
- τ-bench: end-to-end agent tasks in simulated environments

### Caveats
- Goodhart's law: once a metric becomes a target, it stops being a good measure.
- Benchmark contamination: models may memorize benchmark-era data.
- The Pareto frontier: no model is best at everything; trade-offs exist between quality, latency, and cost.

## Offline vs. Online Evaluation

### Offline evaluations
These happen before deployment in a controlled environment. They are useful during development and tuning.

Examples:
- exact match
- precision, recall, and F1
- semantic correctness
- pass rate

### Online evaluations
These happen after deployment with real users and live traffic. They capture real-world quality and business impact.

Examples:
- user satisfaction
- task success rate
- engagement metrics
- latency and cost per request

The strongest evaluation strategy combines both offline and online evaluation.

## Evaluation Types

A useful taxonomy is:

1. Human-in-the-loop evaluations  
   Human reviewers score outputs. Slow and expensive, but often the best ground truth for nuanced quality.

2. Automated evaluations  
   Use code assertions, guardrails, or LLM-as-a-judge. Faster and more scalable, though less reliable for nuanced tasks.

## Evaluation Metrics by Use Case

### LLM judge metrics
- helpfulness
- relevance
- coherence
- instruction adherence
- overall quality

### RAG evaluation
- context relevance
- faithfulness
- answer correctness
- hallucination rate
- recall@K

### Agent evaluation
- tool selection accuracy
- task completion rate
- planning quality
- failure recovery
- multi-agent coordination

## A Practical Framework for Running Evals

A strong evaluation workflow usually looks like this:

1. Define the scope of evaluation  
   Decide which capabilities matter most for your product or research question.

2. Review existing data  
   Analyze logs, user requests, and edge cases to identify failure patterns.

3. Create a golden dataset  
   Curate realistic examples with expected outcomes.

4. Design the scoring system  
   Use a code assertion, rubric, or LLM judge to score the output.

5. Run and iterate  
   Compare model versions, inspect failures, fix weak points, and keep monitoring after deployment.

## Inspect AI

[Inspect AI](https://github.com/uk-aisi/inspect-ai) is a useful open-source framework for building reproducible evaluations.

It is built around a few core concepts:
- Dataset: inputs and expected targets
- Solver: the model pipeline or agent being tested
- Scorer: the evaluation logic that judges outputs

An eval in Inspect AI is essentially a Task composed of:
- a dataset
- a solver
- a scorer

Example workflow:
```bash
pip install inspect-ai
```

Then define a task, a solver, and a scorer, and run:
```bash
inspect eval <filename> --model <model_name>
```

A minimal example looks like this:
```python
from inspect_ai import Task, task
from inspect_ai.dataset import Sample
from inspect_ai.solver import generate

@task
def qa_task():
    return Task(
        dataset=[
            Sample(
                input="What is the capital of France?",
                target="Paris",
            )
        ],
        solver=generate(),
    )
```

This gives you a reproducible, structured way to evaluate models and iterate on prompt design, tool use, or quality improvements.

## Product and Application Evaluation

When evaluating a product or application that uses LLMs, the evaluation should be tailored to the specific use case. This often involves a combination of human evaluation, automated metrics, and online A/B testing.

Common gaps in evaluation when using LLMs are found in **comprehension, specification, and generalization**. For example, a model may perform well on a benchmark but fail to generalize to real-world scenarios. Therefore, it is important to evaluate the model in the context of the specific application and use case.

- Comprehension: Developers should understand the expected input and output they will work with to develop evaluations that cover the intended use case.
- Specifications: This gap exists where there is a difference between the intent and the instructions given to the model. Outlining explicit expectations and aligning them with the model's capabilities can help close this gap.
- Generalization: Evaluations should include a variety of scenarios to ensure that the model can generalize to new situations and not just perform well on a narrow set of tasks.

## The LLM Evaluation Lifecycle

1. **Analyze**  
   Review the product's inputs and outputs, and understand how the system behaves. Read traces of what the agent or model did for a given request, then consult domain experts to identify and document failure modes.

2. **Measure**  
   Determine how often each failure mode occurs and whether it makes the system unusable. Use automated evaluators such as LLM-as-a-judge, code assertions, or guardrails to measure failure rates consistently.

3. **Improve**  
   Use the evaluation results to fix the system, address the identified failure modes, and improve overall performance. Repeat the lifecycle as the model, prompts, tools, or product requirements change.

## Evaluation Setup

### 1. Absolute evaluation

Absolute evaluation answers: Is this system good enough to be deployed?

This approach measures the system against fixed criteria such as accuracy, safety, and user satisfaction. It determines whether the system is ready for deployment or needs further improvement.

**Reference-based evaluation** compares the system's output with reference outputs, or ground truth. The references may be labeled by humans or produced by another trusted system. Reference-based evaluation can be expensive and is less useful when several answers are correct or when the system is expected to generate novel outputs.

**Reference-free evaluation** judges the output on its own merits instead of comparing it with a reference. This can use metrics such as perplexity or LLM-as-a-judge criteria.

### 2. Comparative evaluation

Comparative evaluation answers: Given these options, which is the best?

It is commonly used to compare multiple systems or a new system version with an existing version.

**Pairwise comparisons** show an evaluator two outputs for the same input, one from each model. The evaluator chooses the better output according to the scoring criteria. This can be done by humans or an LLM-as-a-judge.

**Ranking and leaderboards** evaluate three or more options. A leaderboard ranks systems by their performance across a set of evaluation criteria.

## Building the Evaluation Dataset

A **trace** is a record of the system's behavior for a given input. It can include the input, the system's output, intermediate steps, tool calls, and decisions made by the system. Traces help identify failure modes and show how the system behaves across scenarios.

To build an evaluation dataset, collect traces for a variety of inputs.

This can be done using existing production logs. Sample the logs to cover different use cases, features, and user inputs.

Random sampling can be used for small datasets while clustering can be used where there's a large dataset to group the data into categories using semantic search and then selecting representative samples from each category.

Where production logs are not available, synthetic data can be generated by creating a set of inputs that cover different use cases and scenarios. This can be done by using a combination of human input and automated generation techniques to get traces for the synthetic queries. 

When generating synthetic queries, define the dimensions in which your queries may vary, then generate structured combinations of these dimensions to create a diverse set of queries. For example, if you are evaluating a question answering system, you may vary the topic, the complexity of the question, and the format of the answer.


#### Open Coding and Axial Coding
Open coding is the process of reading through the traces and writing free form observations about the system's behavior. 

Axial coding is categorising the observations into themes and identifying relationships between them. This can be done by grouping similar observations together and identifying patterns in the data.


## Resources
- [Inspect AI](https://github.com/uk-aisi/inspect-ai)
- [Getting Started with Evals](https://medium.com/@STB_90/getting-started-with-evals-a-step-by-step-guide-leveraging-bottom-up-error-analysis-and-llm-judge-3d9b755824a7)
- [Evaluating AI Agents in Production](https://www.thoughtworks.com/insights/blog/machine-learning-and-ai/Evaluating-AI-agents-in-production)
- [Stanford CME295 — Lecture 8: LLM Evaluation](https://www.youtube.com/watch?v=8fNP4N46RRo)