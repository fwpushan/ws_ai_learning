# Prompt and Context Engeering


**Context engeering**: Context engineering is about managing the entire information flow, structuring the surrounding data, tools, and environment that feed into the model. Together, these techniques enable us to build reliable and efficient LLM-powered applications

**Prompt engeering**: Prompt engineering focuses on how we design the textual inputs (prompts) to guide an LLM’s behavior. 

Prompt engineering should not be seen as unrelated to context engineering. Prompt engineering is a subset of context engineering, since prompts are one way (to a certain extent) of shaping the model’s context. We mentioned prompt engineering separately because it is a large and mature discipline in its own and has been widely practiced for much longer, even before context engineering was popularized as a unified concept.

## Fundamentals of prompting

- It is a piece of logic we design to program the model’s behavior (often called “soft programming”)
- In essence, prompt engineering means writing instructions that effectively leverage the knowledge already present in the model
- Unlike traditional software where we write deterministic code, prompting is more of an interactive, probabilistic programming: we guide a black-box model with instructions, then observe how it behaves, and refine our approach.

**Clear Prompting**

- Tasks 
- Constraint 
- Context
- Role

### System perspective 

From a system standpoint, prompting is a first-class component of the application. We treat prompts like code: we design them methodically, test them, version-control them, and continuously improve them.

**Prompt optimization flow**
```mermaid
flowchart TD
    A[START] 
    A --> B{IS it enough}
    B --> |YES| C[Done: Good output]
    B --> |NO| D[Optimize: Add context/Retrival]
    D --> E{Is it produce Correct response}
    E --> |YES| C
    E --> |NO| G[Finetune model]
```
