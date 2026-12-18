# Visual Analytics | Human-Computer Interaction (HCI) | Explainable AI (HCXAI) | Local-First & Collaborative AI Systems

Architecting local-first AI systems, sovereign web platforms, and high-scale visual analytics environments across Python, TypeScript, Rust, and WebGPU/WebAssembly. My work spans quantized edge inference, multi-agent orchestration, privacy-preserving data extraction, knowledge graphs, and human-in-the-loop sensemaking interfaces—combining progressive multi-scale rendering, spatial encodings, and Human Computer and AI Interaction  (HCAI) to make complex designs to address high dimensional datasets and model behaviours visible and directly inspectable.

## Selected projects

- **[Local research-document extraction](https://github.com/rampedro/local-llm-Pdf-Analyser)** — Python examples that extract text from PDF/DOCX files and use local Ollama prompts; versioned experiments also explore embeddings, ChromaDB, and LlamaIndex. The direct extraction path returns free-form output, not validated or cited fields.
- **[Medical knowledge-graph embedding experiment](https://github.com/rampedro/medical-embedding)** — PyTorch model trained using synthetic clinical feature vectors and hand-authored relationship rules. It is not clinically validated and is not intended for patient care.
- **[Interactive data dashboard](https://github.com/rampedro/sevelte-python-d3fc)** — Svelte frontend and FastAPI endpoints over sample CSV data, with MapLibre maps, D3FC charts, and Deck.gl components.

## Engineering focus over time

- **2018–2020:** Biomedical information retrieval and reproducible research documentation
- **2020–2022:** Ontology grounding and developer experience
- **2022–present:** AI software and content systems engineering, aligned with my focus on Senior AI Software Engineer roles

These are areas of focus, not a claim of specific employers or job titles. Project READMEs describe the evidence and constraints of each implementation.




#### This is a live project for System-design practice: Automated documentation pipeline

This is a proposed architecture for interview discussion, not a feature currently implemented in the projects above:

```mermaid
flowchart LR
    A[Git push] --> B[Markdown and OpenAPI parser]
    B --> C[Isolated example runner]
    C --> D[LLM draft with versioned RAG sources]
    D --> E[Schema and citation evaluator]
    E --> F[Human review of diff and evidence]
    F --> G[Static publish after approval]
    E --> H[Failure report: schema, source, or rate limit]
    H --> F
```

A deterministic grader can check whether cited source identifiers exist, whether quoted spans match retrieved text, and whether required output fields validate against a schema. The evaluator should not treat an LLM's confidence as evidence. Markdown/OpenAPI parsing should produce typed blocks before code examples are sent to an isolated runner.

For a portfolio walkthrough, I would examine failure cases such as a generated parameter absent from the source spec, a stale API reference, a failed or rate-limited request, and a citation that does not support a claim. A review interface should show the source span, proposed diff, schema errors, and execution status, allowing the reviewer to approve, edit, or reject rather than silently accepting model output. These are design criteria, not current features of the extraction prototype.

## Visual design principles

For future reviewer-facing tools, a Cyber-Gold/Emerald-Leaf palette can distinguish source evidence, generated drafts, and validation status—but status must also be conveyed with labels and icons, not color alone. Glass-like panels or shimmer may be used sparingly as decorative treatments; avoid shimmer on validation failures or other states where motion could obscure meaning. For visual analytics, prefer readable tables and keyboard-accessible filters alongside D3/WebGL charts, with WebGL reserved for datasets large enough to benefit from it.

## Contact

Reach me through [GitHub](https://github.com/rampedro).
