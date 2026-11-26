# Transcript Analysis

An AI-assisted research skill for analysing qualitative interview and focus-group transcripts. It supports transcript summarisation, initial coding, theme development, evidence checking and clear academic reporting.

## What it does

1. Reads the research question and relevant study context before analysing the transcript.
2. Summarises the transcript in relation to the research question.
3. Identifies relevant transcript excerpts and assigns concise initial codes.
4. Develops a set of themes that capture meaningful patterns across the data.
5. Produces an evidence-based thematic table with exact transcript excerpts.
6. Checks that every interpretation is supported by the source material.

## Default output

Unless the researcher requests another format, the final output contains:

| Theme | Summary and explanation | Supporting transcript excerpts |
|---|---|---|
| Concise theme label | Explanation of the pattern and how it addresses the research question. | Exact words from the transcript, with participant or line identifiers where available. |

The preferred default is **5–6 themes**, with theme labels and initial codes usually **2–5 words** long. These are configurable reporting preferences, not universal rules of qualitative research. The number of themes must be justified by the dataset and research question.

## How to use

Give the assistant:
- The research question(s).
- The transcript or transcripts.
- Relevant study context, such as the study aim, participant group and interview topic guide, if available.
- Any methodological approach already selected, such as reflexive thematic analysis, codebook thematic analysis or framework analysis.
- Any output or formatting requirements.

Suggested prompt:

> Use the Transcript Analysis skill to analyse the attached transcript in relation to this research question: [insert question]. First summarise the relevant content, then identify initial codes, develop defensible themes, and present the findings in a table with theme, explanation and exact supporting transcript excerpts. Do not invent or alter quotations. Retain participant IDs and line numbers where available. Identify contradictory or less common accounts.

## Repository contents

- `SKILL.md`: the full analysis instructions.
- `templates/analysis-output.md`: a reusable reporting template.
- `tests/evaluation-scenarios.md`: scenarios for checking analytical quality and evidence discipline.

## Important

AI-assisted analysis does not replace the researcher's judgement. The researcher remains responsible for methodological decisions, interpretation, reflexivity, confidentiality, ethical handling of data and the final findings. The skill must not invent evidence, claim that a method was followed when it was not, or present an AI-generated interpretation as an objective discovery.

## Licence

No licence has been assigned yet.