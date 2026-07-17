## Introduction

Large language model (LLM) performance is not determined by the model alone. At inference time, the model acts on the information, instructions, tools, examples, and state made available inside its context window. Prompting remains important, but production systems require a broader discipline: **context engineering**.

Prompting focuses primarily on how an instruction is written. Context engineering focuses on constructing the complete information environment in which the model or agent must reason and act. This includes system instructions, user intent, retrieved knowledge, conversation state, tool definitions, memory, examples, security controls, output schemas, and evaluation feedback.

A strong context system does not maximize the number of tokens sent to a model. It maximizes the amount of **relevant, trustworthy, decision-useful information per token**.

This distinction becomes more important as AI systems move from single-turn generation to multi-step agents. An agent may search, retrieve, call tools, modify files, execute code, or delegate work. Each action changes the state of the task. The context must therefore be selected, ordered, compressed, refreshed, and governed throughout the run.

---

## What Is Context Engineering?

**Context engineering is the systematic design, assembly, delivery, and maintenance of the information supplied to an AI model during inference.**

> Context engineering focuses on constructing the complete information environment in which a model or agent must reason and act. This environment may include:

* Governing instructions
* User intent
* Retrieved documents
* Application state
* Conversation history
* Tool definitions
* Memory
* Examples
* Security constraints
* Output schemas
* Evaluation criteria
---

A context-engineered system answers five questions:

1. **What is the model expected to accomplish?**
2. **What information does it need to accomplish it?**
3. **Which sources and instructions should it trust?**
4. **What information should be excluded, summarized, or deferred?**
5. **How will the system determine whether the resulting behavior is correct?**

