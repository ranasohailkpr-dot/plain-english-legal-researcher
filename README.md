
# Plain English Legal Researcher

Building AI course project

## Summary

A research and writing assistant prototype for a columnist, legal writer, and researcher that turns dense statutes, clauses, and literary-legal notes into clear, plain-English briefs without losing nuance.

## Background

Legal writing and serious research often drown in archaic phrasing, long chains of cross-references, and buried assumptions. As a writer, columnist, and researcher who reads widely across law and literature, I want tools that help map arguments, verify obligations, and translate technical reasoning into honest prose.

My motivation comes from practical craft:
* Dense legal and policy texts slow down drafting and obscure where a claim actually rests.
* Good research demands comparing precedents, spotting contradictions, and keeping quotes faithful to context.
* AI should support an author's judgment and reading discipline rather than replacing voice or scholarship.

## How is it used?

A writer or researcher loads a statute excerpt, case note, or reading passage into a workspace and uses it to:
* Extract core obligations, definitions, and open questions before drafting a column or memo.
* Cluster related passages from notebooks, essays, and literary-legal commentary.
* Flag unsupported leaps or missing citations prior to publication.

It is built for legal writers, columnists, policy researchers, and students who value clarity, evidence, and readable English.

## Data sources and AI methods

The prototype draws on public statutes, open legal commentary, curated reading notes, and structured writing drafts.

| Component | Role in the draft |
| --- | --- |
| Document parsing | Splits sections, footnotes, and headings cleanly |
| TF-IDF & retrieval | Surfaces relevant clauses and recurring motifs across notes |
| Classification / scoring | Flags ambiguous terms, exceptions, and drafting risks |
| Editorial synthesis | Produces structured outlines and plain-English checks |

## Challenges

This project does not provide formal legal advice, file pleadings, or guarantee completeness on unpublished authorities. Models can still misread subtle tone, irony, or jurisdictional limits, so human verification remains mandatory.

## What next?

Future iterations can add citation-graph checks, side-by-side comparison of revised drafts, and searchable personal research archives while keeping every output tied to its source text.

## Acknowledgments

* Inspired by the *Building AI* course (University of Helsinki and Reaktor), especially text representation, statistical retrieval, and calibrated uncertainty.
* Shaped by *Plain English for Lawyers* and a lifelong habit of close reading across law, essays, and fiction.
