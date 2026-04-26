Overview

In this drill, I implemented core NLP preprocessing and analysis using spaCy.
The goal is to transform raw text into structured linguistic information through tokenization, POS tagging, and Named Entity Recognition (NER).

  Setup
pip install -r requirements.txt
python -m spacy download en_core_web_sm

This installs spaCy and downloads the English language model used throughout the drill.

 Tasks

Implemented the following functions in drill.py:

preprocess_text(text, stop_words)
Tokenizes text using spaCy
Removes punctuation and whitespace
Converts tokens to lowercase
Filters out stop words
extract_linguistic_annotations(text)
Extracts (token, POS, dependency) for each token
extract_entities(text)
Extracts named entities using spaCy NER
Returns (entity_text, entity_label) tuples
 How to Run
python drill.py
 Example Output
Cleaned tokens: ['ipcc', 'released', 'latest', 'report', 'geneva', ...]

Annotations:
The         DET      det
IPCC        PROPN    nsubj
released    VERB     ROOT

Entities:
IPCC        ORG
Geneva      GPE
Dubai       GPE
 Key Learnings
Text data is unstructured and requires preprocessing
Tokenization is the first step in any NLP pipeline
POS tagging helps understand grammatical structure
NER extracts real-world entities from text
Preprocessing must be aligned with the task (e.g., avoid lowercasing before NER)
 Submission Steps
Create a branch: drill-6a-text-basics
Complete drill.py
Open a PR to main
Submit the PR URL on TalentLMS