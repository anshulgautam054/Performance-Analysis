# Player Analysis Model
This project focuses on analyzing players' performance by leveraging metrics such as goals, fouls, possession, etc., stored in CSV files. The analysis is powered by the Gemini 1.5 Flash model, which processes the data and provides comprehensive insights.

To utilize this model, an API call is made from the local system. Users need to generate their own API key and configure it as an environment variable to run the application.

Setup and Usage Instructions
## Step 1: Prerequisites
Download all the project folders.
Install the required dependencies for each folder, which are listed in the respective requirements.txt files.
## Step 2: Integration
Move all folders into the Integrated UI directory.
Locate the file named soccer_analysis.py in the Integrated UI directory.
## Step 3: API Key Setup
1. Generate a Gemini API key at [Google AI Studio](https://aistudio.google.com/apikey).
2. From the Integrated UI directory, install the additional configuration dependency: `python -m pip install -r requirements.txt`.
3. Copy `.env.example` to `.env` in the same directory.
4. Set `GEMINI_API_KEY` in your local `.env` to your own key. Alternatively, set the environment variable directly. A previously configured `GOOGLE_API_KEY` is also supported.

Do not commit the `.env` file or share the key. If a key has ever been exposed, revoke it and create a replacement.
## Step 4: Running the Application
Open the terminal and navigate to the Integrated UI folder.
Run the following command:
bash
streamlit run soccer_analysis.py
The application will launch in your default web browser.

## Features
The application provides the following functionalities:

## Player Analysis:
Detailed analysis of individual players based on metrics like goals, fouls, and possession.
## Team Analysis:
Comprehensive team performance analysis.
## Match Statistics:
Compare team performance across different matches.
## Video Analysis:
### Tracking: Analyze player movements.
### Action Detection: Identify key actions during the match.
### Bird's Eye View: Visualize player positioning from an overhead perspective.

## Note
Ensure all dependencies are properly installed before running the application. Follow the requirements.txt files in each folder for guidance. The application requires an active API key to function correctly.
