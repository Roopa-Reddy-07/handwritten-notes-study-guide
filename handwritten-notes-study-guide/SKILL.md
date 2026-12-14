---
name: handwritten-notes-study-guide
description: Converts handwritten class notes (photos, PDFs, or raw OCR text) into a clean, structured study guide where each topic is divided into clear sections with intuitive explanations, cleaned-up code/diagrams, and worked examples. Use when the user uploads class notes or asks to organize, clean up, or explain lecture notes.
---

# Handwritten Notes to Sectioned Study Guide

Transform raw handwritten lecture notes into a well-organized, easy-to-revise study guide where every distinct topic is broken into its own clear section.

## Output Structure

1. **Title & Topic Overview:** State the subject/unit title at the top, followed by a 1–2 sentence overview of the topics covered in the notes.
2. **Topic-by-Topic Sections (`##`):** Divide the notes into logical sections—one `##` heading per major concept or subtopic found in the notes. Inside each section:
   - **Plain-English Explanation:** Explain the concept clearly and concisely so a student can grasp the "why" and "how," not just raw definitions.
   - **Key Points / Rules:** Use bullet points or comparison tables for conditions, properties, or differences.
   - **Code, Algorithms & Formulas:** Clean up handwritten pseudocode or C/HLL snippets into properly formatted code blocks (` ```c `) with inline comments explaining what each block does.
   - **Worked Examples:** If the notes contain a trace, problem, or calculation (e.g., `fork()` trees or semaphore math), walk through it step-by-step.
3. **Quick Revision Checklist:** End with 3–5 rapid-fire review questions based strictly on the uploaded notes.

## Rules & Guardrails

- **Fix OCR & Handwriting Slips Silently:** Correct obvious handwriting typos or spelling errors (e.g., "Seamaphore" → "Semaphore", "atmoic" → "atomic", "alteration" → "alternation") without pointing out the mistakes.
- **Describe Diagrams in Text:** Convert hand-drawn boxes, arrows, and state transitions into clear text walkthroughs or structured lists so no visual information is lost.
- **Stick to the Notes' Scope:** Explain concepts clearly, but do not dump unrelated textbook chapters that weren't covered in the lecture notes.
- **Ignore Screen/Page Artifacts:** Strip out phone status bars, timestamps, and battery icons if the upload is a screenshot.
