# Nafis AI

Nafis is a personal AI assistant for text and code that runs locally. It keeps conversations on the user's machine and lets the user control when a model can use reviewed information from earlier conversations.

**Project status** · Working prototype under active development. This repository contains the public project overview. The application source and test data remain private.

## What should an assistant remember?

Imagine asking Nafis, *“Which storage option did we choose for the prototype?”* The answer depends on a distinction that is easy to lose when summarizing a conversation.

| Evidence available to the assistant | A grounded answer |
| --- | --- |
| The conversation never mentions a decision. | “I can’t tell from this conversation.” |
| The user explicitly says the decision is pending. | “You haven’t chosen one yet.” |
| The user selects SQLite with `sqlite-vec` for a future experiment. | “You chose SQLite with `sqlite-vec` for the experiment. Implementation is still pending.” |

This is a controlled evaluation using synthetic examples. The question stays fixed while the evidence changes. A reviewer checks the entire reply, including any explanation the model adds. A correct choice paired with an invented reason fails the review.

## How a message becomes a reply

1. **Accept the request.** The chat interface sends a message to a Python API built with FastAPI. An idempotency key lets the client retry a submission without starting a duplicate run.
2. **Preserve conversation order.** Each run receives a sequence number. The execution service processes runs in order within a conversation, so a later message cannot overtake an earlier one. A slow reply can delay subsequent messages in that conversation.
3. **Prepare context.** The service assembles the prompt within a token budget. In a reviewed memory trial, selected context applies to one run. The next ordinary request returns to the baseline prompt.
4. **Generate and store the reply.** Ollama runs the model locally. Nafis saves the reply and tracks the run status, attempt count, queue time and inference time.

The backend uses SQLAlchemy for persistence and Alembic for schema migrations. Keeping conversation state and execution rules in the application makes it possible to compare local models against the same workflow.

## Evaluation and limits

The backend test suite and model evaluations answer different questions.

- **Backend behavior.** A development run recorded 1,371 passing tests and 4 skipped tests. A separate acceptance check verified that replies were saved and that a one-run memory trial left the next ordinary prompt unchanged.
- **Answer quality.** The storage example tests how a model interprets supplied evidence. It does not measure how accurately the assistant generates summaries. Small trial runs are exploratory.

The next evaluation goal is to test the full path from an original conversation to a later answer, tracing any unsupported claim back to the summary or the model's interpretation.
