# Detecting Scientific Conflicts with Prompting

## Assignment
Engineering with Generative AI – Assignment 1

## Overview
This project investigates whether Large Language Models can identify
scientific conflicts between pairs of research papers using different
prompting strategies.

Three paper pairs from Natural Language Processing, Software Engineering, and Cybersecurity
were selected and manually annotated with gold-label JSON files.

## Prompting Strategies
1. Zero-shot prompting
2. Structured prompting

Both strategies were tested on all six papers.

## Project Structure

```text
Scientific-Conflict-Detection-With-Prompting/
│
├── Papers/                              # Original research papers (PDFs)
│
├── gold_labels/                         # Three manually prepared gold-label JSON files
│
├── Outputs/
│   ├── Zero-Shot-Prompting/             # Outputs generated using zero-shot prompting
│   └── Structured-Prompting/            # Outputs generated using structured prompting
│
├── Results/                             # Evaluation results (CSV)
│
├── Report/                              # Assignment report
│
├── Detecting_Scientific_Conflicts_with_Prompting.ipynb
│                                        # Main Google Colab notebook
│
└── README.md                            # Project documentation
```

## Requirements
- Python 3
- pandas
- PyMuPDF
- google-genai
- Google Colab (recommended)

## API Key
A Gemini API key is required.
In Google Colab, add it to Secrets using the name GEMINI_API_KEY. This is the only one thing you needed to run this repo along with 6 Research papers. 

## Reproducing the Results
1. Open the notebook in Google Colab.
2. Mount Google Drive.
3. Set up the project folders and dependencies.
4. Extract the text from the six PDF papers.
5. Load the three gold-label JSON files.
6. Configure the Gemini API key.
7. Run the zero-shot and structured prompting strategies.
8. Run the evaluation cell to generate results/evaluation.csv.

## Evaluation
The six model outputs were compared against the manually prepared
gold labels using:
- Conflict type correctness
- Conflicting claim correctness
- Explanation quality (1–5)

## Model
Gemini 3.5 Flash Lite
