# Nafis AI

Nafis is a personal AI assistant for text and code that runs locally. It keeps conversations on the user's machine and lets the user control when a model can use reviewed information from earlier conversations.

**Project status** · Working prototype under active development. This repository contains the public project overview. The application source and test data remain private.

[Architecture](#architecture) · [Memory example](#what-should-an-assistant-remember) · [Execution](#how-a-message-becomes-a-reply) · [Evaluation](#evaluation-and-limits)

## Architecture

Nafis separates the conversation from the model that answers it. The application keeps the history, orders requests and chooses the context for each reply. Ollama runs the selected model on the user's machine. This makes it possible to change the model while keeping the same rules for handling a conversation.

```mermaid
flowchart TD
    UI["Chat interface"] -->|"Submit a message"| API["Python API · FastAPI"]
    API --> K{"Same submission key?"}
    K -->|"Retry"| SAME["Reuse the existing run"]
    K -->|"New message"| Q["Assign a sequence number"]
    Q --> E["Process in conversation order"]
    E --> D{"Reviewed memory trial?"}
    D -->|"No"| B["Use baseline context"]
    D -->|"Yes"| M["Include selected evidence for one run"]
    B --> P["Build prompt within token budget"]
    M --> P
    P --> O["Local model via Ollama"]
    O -->|"Generated answer"| S["Save reply and track run status"]
    S --> DB[("Local storage via SQLAlchemy")]
    DB --> R["Saved reply in chat"]
```

*The diagram follows a successful reply. The retry branch ends at the existing run because that submission already has work associated with it.*

### What each layer owns

| Layer | Responsibility | Design consequence |
| --- | --- | --- |
| Chat interface | Collect messages and present replies | A user can follow a conversation while the backend handles generation |
| FastAPI | Accept messages and recognize retries by key | Resending the same request does not start a second generation |
| Execution service | Process sequence numbers in order within a conversation | A follow-up waits for the earlier reply |
| Context assembly | Choose baseline or reviewed context and respect the token budget | The model receives a bounded selection of information |
| Ollama | Run language generation locally | Different local models can be evaluated with the same application workflow |
| SQLAlchemy and Alembic | Persist application data and manage schema changes | Conversation storage has a lifecycle independent of the model |

## What should an assistant remember?

Imagine asking Nafis, *“Which storage option did we choose for the prototype?”* The answer depends on a distinction that is easy to lose when summarizing a conversation.

| Evidence available to the assistant | A grounded answer |
| --- | --- |
| The conversation never mentions a decision. | “I can’t tell from this conversation.” |
| The user explicitly says the decision is pending. | “You haven’t chosen one yet.” |
| The user selects SQLite with `sqlite-vec` for a future experiment. | “You chose SQLite with `sqlite-vec` for the experiment. Implementation is still pending.” |

This is a controlled evaluation using synthetic examples. The question stays fixed while the evidence changes. A reviewer checks the entire reply, including any explanation the model adds. A correct choice paired with an invented reason fails the review.

### History and reviewed memory

Reopening an old conversation and using a fact from it in a new answer are separate operations. Consider a message that says, “Let's try SQLite next week.” Saving the message preserves what the user said. Using it to claim “We deployed SQLite last week” introduces two unsupported claims. The proposed experiment has become a deployment, and the date has changed.

A reviewed trial gives the model selected evidence for one reply. The next ordinary request returns to its baseline prompt. That scope matters even if both answers look reasonable. Reading the text alone may not reveal that a previous trial influenced a later prompt.

## How a message becomes a reply

1. **Accept the request.** The chat interface sends a message to a Python API built with FastAPI. An idempotency key lets the client retry a submission without starting a duplicate run.
2. **Preserve conversation order.** Each run receives a sequence number. The execution service processes runs in order within a conversation, so a later message cannot overtake an earlier one. A slow reply can delay subsequent messages in that conversation.
3. **Prepare context.** The service assembles the prompt within a token budget. In a reviewed memory trial, selected context applies to one run. The next ordinary request returns to the baseline prompt.
4. **Generate and store the reply.** Ollama runs the model locally. Nafis saves the reply and tracks the run status, attempt count, queue time and inference time.

The backend uses SQLAlchemy for persistence and Alembic for schema migrations. Keeping conversation state and execution rules in the application makes it possible to compare local models against the same workflow.

### Worked example · two messages and a retry

Imagine submitting a comparison request over an unreliable connection. The events below illustrate how the design handles a retry and a genuine follow-up.

| Event | Expected behavior | Reason |
| --- | --- | --- |
| Send “Compare SQLite and PostgreSQL” | Start the first run | This is a new submission |
| The connection drops and the client resends the same key | Reuse the first run | A missing acknowledgement does not mean the original request failed |
| Send “Which would you choose for a desktop app?” with a new key | Queue a second run | The follow-up is a separate request |
| The first reply takes longer than expected | Keep the second run waiting | Answering early could lose the comparison that “which” refers to |

This policy trades shorter waits for predictable conversation order. Two requests might be independent, but the application cannot assume that from their arrival times. Ordering within the conversation gives the user a consistent sequence of replies.

### Understanding a slow reply

Nafis records queue time and inference time separately. They point to different questions when a reply takes longer than expected.

| Observation | What to investigate first |
| --- | --- |
| Long queue time, short inference time | Was the request waiting behind an earlier generation? |
| Short queue time, long inference time | How much context and output did the model process? |
| More attempts than expected | Did the same run require another attempt? |
| A completed run with a saved reply | If the user cannot see it, did the interface retrieve and display the result? |

These signals narrow the investigation. A timing measurement alone cannot establish why a request was slow.

## Evaluation and limits

### Three requests that test memory isolation

Imagine a synthetic project note that says, “We selected SQLite for the prototype.” Ask the same question in three runs with otherwise equivalent baseline context. Keep earlier generated answers out of the later input so that ordinary conversation history cannot reveal the choice.

```mermaid
sequenceDiagram
    participant T as Test harness
    participant N as Nafis
    participant M as Local model
    T->>N: Ask which database was selected
    N->>M: Baseline prompt
    M-->>N: First answer
    T->>N: Repeat with the reviewed note
    N->>M: Baseline plus selected evidence
    M-->>N: Second answer
    T->>N: Repeat without the note
    N->>M: Baseline prompt
    M-->>N: Third answer
```

| Run | Expected prompt evidence | What a reviewer should accept |
| --- | --- | --- |
| Ordinary | No decision supplied | Acknowledge that the choice is unknown |
| Reviewed | The note names SQLite | Identify the choice without claiming it was deployed |
| Ordinary again | No reviewed note | Return to uncertainty |

If the third answer names SQLite, inspect the prompt before assigning a cause. A remaining note points to an isolation issue. A clean prompt with a confident answer points to a grounding problem. The reverse also matters. A model might ignore a leaked note and give an apparently correct answer. That's why the test needs both the prompt and the saved reply.

This table describes expected behavior for an illustrative fixture. The recorded development results below have a separate scope.

### Development evidence

The backend test suite and model evaluations answer different questions.

- **Backend behavior.** A development run recorded 1,371 passing tests and 4 skipped tests. A separate acceptance check verified that replies were saved and that a one-run memory trial left the next ordinary prompt unchanged.
- **Answer quality.** The storage example tests how a model interprets supplied evidence. It does not measure how accurately the assistant generates summaries. Small trial runs are exploratory.

### How to interpret the evidence

A passing application test can establish that Nafis saved a reply. It cannot establish whether every sentence in that reply is supported. Conversely, a plausible answer cannot prove that a one-run memory trial ended when it should have. Each question needs its own check.

| Question | Evidence to examine |
| --- | --- |
| Did the application preserve the answer? | The saved assistant reply and run status |
| Did the temporary context stay within one run? | The next ordinary prompt compared with its baseline |
| Did the model overstate the decision? | Every claim in the answer compared with the supplied evidence |
| Did the summary preserve the original meaning? | The summary compared with the original conversation |

### Next experiment

The next evaluation goal is to test the full path from an original conversation to a later answer, tracing any unsupported claim back to the summary or the model's interpretation.

For example, start with “We might try SQLite” and ask later whether the team chose a database. If the summary already says “SQLite was selected,” the error entered before the final generation. If the summary preserves the uncertainty and the answer still claims a decision, the model's interpretation needs attention. Keeping these stages separate makes the result useful for deciding what to fix.
