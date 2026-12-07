# Phase 2 System Design - Transit Route Planning AI Assistant

This is the High-Level Architecture submitted with the Fahari narrative
application for the GenAI for Good Challenge: Cities Edition. The
colour-coded System Architecture Diagram (blue: native GENIE.AI components;
amber: customised microservices; green: newly proposed solution elements;
grey: external dependencies) is submitted with the application as
Fahari_System_Architecture.png.

## Summary

City data feeds are parsed and licence-registered into document, relational
and vector stores; GENIE's hybrid RAG pipeline retrieves and reranks
evidence, deterministic tools compute numbers and geometry, and a verifier
checks every claim's reference, abstaining when evidence is insufficient,
before the planner sees an answer card with evidence links. Customization:
parsers, retriever, orchestrator. New: verifier, source manifest, answer
card. External: data feeds, map tiles, Kubernetes.

## Layer 1 - data pipelines and storage

The ingestion service accepts the use case's heterogeneous sources:
NeTEx/GTFS route and schedule data, traffic datasets, municipal GIS layers,
and multilingual resident feedback in Albanian, Serbian and English.
Format-specific parsers (XML, CSV, GeoJSON, free text) normalize each source
into a document store, while structured tables also land in a relational
store so deterministic queries never need generation. A
chunking-and-embedding step builds the vector store used for retrieval, and
a source manifest records the licence and attribution of every ingested
file, as the challenge's data rules require and as our citation discipline
needs. In the diagram, the parsers, stores and embedding step are
customized components (amber), and the source manifest and dual-store split
are Fahari additions (green).

## Layer 2 - AI/ML components

The generative core is a single open-source model of at most 3 billion
parameters, invoked within the challenge's budget of at most 15 calls and
12,000 generated tokens per question; final model selection is an
engineering decision recorded with rationale in the repository. Retrieval is
hybrid, on the pattern GENIE's RAG service supports: dense vector search
over the embedded corpus combined with keyword matching, followed by a
cross-encoder reranker. Evidence is assembled per answer element rather than
per question, which is what makes per-claim referencing tractable.
Deterministic tools, a calculator for numeric questions and a
spatial-analysis module for geometry questions, run before generation, so
arithmetic and coordinates are never model guesses. This mirrors the
architecture that scored 0.971 on the technical assessment.

## Layer 3 - microservices and system integration

The prototype is a set of cooperating services deployed on GENIE's Docker
and Kubernetes base: dataprep (ingestion and parsing), retriever (hybrid
search and reranking), orchestrator (tool calling, generation, and budget
enforcement with per-question call and token counters), verifier (citation
checking, unit and verbatim checks, and the abstention gate), and the
planner-facing interface that renders the answer card: the answer, its
elements, evidence links, and an explicit insufficient-evidence state when
abstention triggers. GENIE supplies the UI shell and service scaffolding
(blue in the diagram); the retriever and orchestrator are customized
(amber); the verifier and the answer-card contract are new (green).

## Layer 4 - external integrations

Kept deliberately thin: the city's data feeds as provided by the use case
owner (file drop or API), an optional map tile service for rendering
spatial answers in the interface, and the deployment environment itself,
the city's or the organizers' Kubernetes cluster. No proprietary AI
services are used anywhere in the loop: every model and tool is
open-source, per the challenge rules and our own deployment philosophy.

## Architectural choices for accuracy and reliability

In order of impact. Answers are restricted to retrieved context: enforcing
grounding was the single largest jump in our assessment history, from 0.4375
to 0.89 across two hardening passes. Every source reference is
programmatically checked to support the sentence it is attached to
(citation integrity). Units, dates and strings are carried verbatim.
Deterministic tools run before generation for calculations and spatial
questions. And the assistant abstains when evidence is insufficient,
because an honest not-enough-evidence beats a confident guess in front of
a city government. The same verifier powers the evaluation harness we will
use with Pristina's own cases during the sprint, giving element-level
scoring on fresh questions.

## Security and stability

Deployment is Docker containers orchestrated on Kubernetes, GENIE's native
deployment model. Inference is local; nothing resident-generated leaves the
deployment. Dataset access is configuration, not code. The per-question
call and token budgets enforced in the orchestrator give hard cost
ceilings. The whole system regenerates from code with pinned versions and
seeds, and our reproducibility package from the assessment transfers
directly. Apache 2.0 licensing for our code plus declared licences for all
data mean the city can audit every layer.

## GENIE incorporation

We build on GENIE as required: its hybrid RAG pipeline, customizable UI and
Docker/Kubernetes packaging are the foundation (blue components in the
diagram). Our engineering concentrates in the customized retriever,
orchestrator and parsers (amber), and in the new verifier and answer-card
layer (green), which convert a fluent generator into a municipal-grade,
grounded-answer system.

*References to Kosovo are made in the context of UN Security Council
resolution 1244 (1999).
