# AI Engineering Lab

This is my public learning portfolio for applied AI engineering. I come from backend software development and want to apply that experience to systems that retrieve evidence, answer questions, and can be evaluated and debugged. My goal is to build these systems independently and explain the decisions I make along the way.

## What I plan to build

- **Technical documentation assistant.** The main project will answer questions using a bounded corpus of technical documents. I will start by defining the audience, scope, service boundaries, and pipeline contracts. Later iterations will add ingestion, retrieval, answers with citations, and explicit no-answer behavior.
- **Retrieval experiments.** Small experiments will compare how parsing, chunking, embeddings, filtering, hybrid search, and reranking affect the evidence returned for a query.
- **Evaluation and reliability work.** I plan to build a repeatable evaluation set, measure retrieval quality and citation correctness, and document trade-offs in latency, token usage, freshness, and observability.

The capstone domain, corpus, and stack will be selected during the first chapter. The repository currently contains the learning setup.

## How I work

Career Forge's Production RAG & Advanced Retrieval roadmap guides the learning sequence. CodeUp 100 will provide a daily coding cadence once I begin writing code. I use Codex for questions, hints, and review. I write the learning implementations and record the evidence behind each result.

- [Roadmap](roadmap/roadmap.md)
- [Current focus](roadmap/current-focus.md)
- [Experiments](experiments/README.md)
- [Portfolio projects](projects/README.md)
- [CodeUp](codeup/README.md)
