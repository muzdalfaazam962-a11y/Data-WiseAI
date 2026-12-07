# DataWise AI

An educational data science assistant built with Python and Streamlit. It integrates rule-based recommendations, statistical tests, machine learning and optional evidence-grounded generative AI.

## Features

1. CSV and Excel upload
2. Data profiling and a custom completeness/uniqueness quality score
3. Interactive data cleaning
4. Statistical test recommendations and hypothesis testing
5. Data visualization and graph downloads
6. Machine learning training, evaluation and baseline comparisons
7. Optional Groq-powered explanations with user consent and local rule-based explanations
8. Downloadable HTML analysis report

## Run locally

Install Python (use the same version as your working local environment), then from the project directory run:

```sh
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Open the local URL printed in the terminal. Upload `sample_data.csv` to try the application. This sample is synthetic and does not contain real personal records.

## Optional AI

Use a Groq API key in the hidden application field. Do not commit credentials. Review and approve the aggregate evidence before sending it to the API; do not submit confidential or identifying information. AI availability depends on provider access and limits.

## Limitations

Recommendations are preliminary, and users must verify statistical assumptions, model validity and AI explanations. The quality score is a custom heuristic, not a validated measure of overall data quality. The proposed novelty is the integrated workflow; originality requires comparison against existing tools. Dependency versions are unpinned and cloud execution has not been verified.

## Version 10: Professional Analytics Studio
A high-contrast dashboard with a navy sidebar, colorful feature cards, analysis tabs and selectable chart palettes. All eight analysis modules are included.

## Deploy online
Upload the extracted files to the root of a GitHub repository, then deploy on Streamlit Community Cloud using `app.py` as the main file. Do not upload the ZIP itself, virtual environments, private datasets or credentials. Enter your own Groq key in the app only if using optional AI features.
