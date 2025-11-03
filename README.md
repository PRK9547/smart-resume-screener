Smart Resume Screener (LLM + ML):

Smart Resume Screener is an AI-powered application that automatically analyzes resumes against a given job description using a combination of Large Language Models (LLMs) and Machine Learning (ML). It evaluates candidates by calculating semantic similarity, keyword relevance, and generating overall suitability scores — complete with automatic candidate name extraction, summaries, and visual insights.

Features:

1.Resume Parsing: Extracts text directly from uploaded PDF resumes.

2.Text Cleaning: Removes personal data like emails, phone numbers, and URLs.

3.Name Detection: Automatically identifies candidate names from resume headers.

4.LLM-Powered Summarization: Summarizes resumes using the facebook/bart-large-cnn model.

5.Semantic Similarity: Uses SentenceTransformer (all-MiniLM-L6-v2) for embedding-based matching.

6.Machine Learning Scoring: Random Forest model trained on synthetic tech profiles for realistic correlation.

7.Hybrid Scoring System: Combines embedding similarity and keyword overlap for a balanced evaluation.

8.Visualization: Displays candidate performance using bar, pie, line, histogram, and scatter plots.

9.Interactive UI: Built using Gradio, enabling quick analysis with a simple upload interface.

Tech Stack:

1.Python

2.Hugging Face Transformers

3.Sentence Transformers

4.Scikit-learn

5.Matplotlib

6.PyMuPDF (fitz)

7.Gradio UI

How It Works:

1.Upload one or more PDF resumes.

2.Paste a job description in the text box.

3.The app automatically:

4.Extracts and cleans text from resumes.

5.Generates summaries using an LLM.

6.Computes similarity and keyword overlap scores.

Predicts a match score (0–100%):

Displays detailed results and interactive charts.

Model Evaluation:

1.The script creates and validates a synthetic dataset of 100 samples to compare:

2.Existing baseline model vs. Proposed hybrid Random Forest model

3.Metrics used: MAE, RMSE, and Pearson correlation

Output:

For each candidate:

[Name

Match score (with performance label)

Resume summary

5 data visualizations:

Bar chart (Scores by Candidate)

Pie chart (Score Share)

Line chart (Score Trend)

Histogram (Score Distribution)

Scatter plot (Summary Length vs Score)]
