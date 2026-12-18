# Kelvera Secure RAG Assistant

This project is still in progress. So far I've created the company's documents and worked out who is allowed to see each one, and I'm now building the application pipeline.

Kelvera Energy Systems is a made-up battery company I created for this project, and this assistant is the tool its staff would use to find information buried in their internal files. Anyone at the company can ask it a question the way they would ask a colleague and get back an answer that points to the documents it came from. What sets it apart from a typical RAG application is that it only draws on documents the person asking has clearance for, for example, an HR officer won't get an answer built from confidential R&D results and someone in sales won't stumble onto salary data.

## Why this project

More and more companies want AI assistants that can answer questions from their internal documents, but most simple RAG applications treat every document as if everyone in the company can read it. In a real organisation that would quickly lead to sensitive information reaching the wrong people. This project focuses on the part those application usually skip, which is making sure the model never sees information that the person asking isn't allowed to access in the first place.

## The client

I approached Kelvera as if it were a real client handing over its documents. I first generated a realistic set of 101 internal files made up of PDF reports, Word documents, Excel sheets and PowerPoint decks, all with synthetic data. I then went through them one by one to work out which department each document belongs to, how sensitive it is, and which roles should be allowed to read it.

Every document ends up with three labels, summarised in the table below.

| Label | What it means |
|---|---|
| Department | The team that owns the document, such as R&D, Manufacturing, HR, Legal, Sales, or Safety & Compliance  |
| Sensitivity | How restricted the document is, from Public and Internal up to Confidential and Restricted |
| Allowed roles | The roles that may retrieve content from the document |


## Planned architecture (v0.1)

https://github.com/obinna-Muonanu/Role-Based-Access-Control-RAG-for-Kelvara-Energy-Systems/blob/main/Kelvara%20Architecture%20(In%20progress...).png

This is the first version of the design, and I expect it to properly update as the build goes on. 

The system works in three stages, and the first one starts the moment a document is uploaded. At that point the ingestion pipeline parses it and splits it into chunks, handling text, tables and figures separately. Each chunk inherits its parent document's department, sensitivity and allowed roles before it is embedded and indexed, and because this runs on every new upload, the knowledge base can keep growing without being rebuilt from scratch.

The indexed chunks are kept in both a vector index and a keyword index, and both carry the role labels with them. Charts and figures taken from the PDFs are stored separately and linked back to the chunks they came from, so the assistant can show the actual plot when a question calls for it.

Before someone asks a question, they first sign in, and their role is read from the sign-in token rather than from anything they type. An input guardrail then checks the question for prompt-injection attempts and requests that fall outside the assistant's purpose. After that, retrieval searches only the chunks that the user's role is allowed to see, using vector and keyword search together, and the LLM writes its answer from those chunks and cites the documents it used.

## Design choices

The most important decision is to filter documents by role before retrieval rather than after the answer is written. If restricted chunks were only removed from the final answer, the model would already have read them, and there would always be a chance of something slipping through. Removing them at search time means the model simply never sees them.

I also chose hybrid search because battery documents are full of exact terms such as cell chemistries, part numbers and test codes. Vector search is good at matching meaning but can miss these exact strings, so keyword search runs alongside it to spot them. Figures are indexed as well because a lot of the useful information in R&D reports lives in charts, such as capacity fade curves and cycling results, rather than in the text around them.

Also, the ingestion pipeline processes files one at a time so that a newly uploaded document becomes searchable as soon as it has been tagged, without anyone needing to re-index the whole collection.


## Note

Kelvera Energy Systems is a fictional company, and every document, name and figure in this repository was created for this project.
