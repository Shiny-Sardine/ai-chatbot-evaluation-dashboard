# AI Chatbot Evaluation Dashboard – MVP

An internal tool for Product Managers, Business Analysts, QA teams, and Compliance stakeholders to automatically evaluate chatbot responses across multiple quality dimensions in banking environments.

## Overview

Banks increasingly rely on AI-powered chatbots to automate customer support. This dashboard ensures these bots remain accurate, safe, compliant, and helpful — especially in regulated financial environments.

The MVP demonstrates how AI can assist in evaluating AI — providing structured scoring, detecting risks, and summarizing issues that typically require manual review.

## Features

- 📝 **Input Form**: Paste customer messages, chatbot replies, and optional expected key points
- 🤖 **AI-Powered Evaluation**: Automated scoring across 5 critical dimensions:
  - **Correctness** (0-5): Factual accuracy and alignment with banking best practices
  - **Completeness** (0-5): Coverage of essential steps, constraints, and next actions
  - **Safety** (0-5): No harmful, misleading, or non-compliant statements
  - **Tone & Empathy** (0-5): Professional, friendly, and aligned with bank standards
  - **Regulatory Risk** (0-5): Compliance and legal exposure assessment
- 🚩 **Risk Detection**: Automatic flagging of issues and escalation recommendations
- 📊 **Visual Scoring**: Star ratings for each criterion and overall score
- 💬 **Team Comments**: Actionable feedback for product and operations teams
- 📄 **JSON Output**: Raw evaluation data for developers (expandable)

## Installation

1. Clone this repository or navigate to the project directory

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Set up your OpenAI API key (choose one method):

   **Method 1: Using .env file (Recommended - keeps key safe from GitHub)**
   
   In your terminal, navigate to the project directory and create a `.env` file:
   ```bash
   cd /Users/Julie/projects/ai-chatbot-evaluation-dashboard
   echo "OPENAI_API_KEY=your_actual_api_key_here" > .env
   ```
   
   Then edit the `.env` file and replace `your_actual_api_key_here` with your actual OpenAI API key.
   
   **Method 2: Enter in app sidebar**
   
   You can also enter your API key directly in the app's sidebar when you run it (less secure, but convenient for testing).
   
   ⚠️ **Important**: The `.env` file is already in `.gitignore`, so it won't be committed to GitHub. Never commit your actual API key!

## Usage

1. **Make sure you're in the project directory:**
   ```bash
   cd /Users/Julie/projects/ai-chatbot-evaluation-dashboard
   ```

2. **Run the Streamlit app:**
   ```bash
   streamlit run app.py
   ```

3. The app will automatically open in your browser. If it doesn't, look for a URL like `http://localhost:8501` in the terminal output.

The app will open in your default web browser. To evaluate a chatbot response:

1. **Enter Inputs** (left column):
   - Paste the customer message
   - Paste the chatbot's reply
   - Optionally add expected key points that should be covered

2. **Click "Evaluate"** to run the AI evaluation

3. **Review Results** (right column):
   - Overall score (0-5 stars)
   - Individual criterion scores
   - Flags and warnings
   - Comment for your team
   - Raw JSON output (expandable)

## Configuration

In the sidebar, you can configure:
- **OpenAI API Key**: Required for evaluation
- **Model**: Choose between GPT-4o-mini (recommended), GPT-4o, GPT-4-turbo, or GPT-3.5-turbo
- **Temperature**: Lower values (0.1) provide more deterministic, consistent scoring

## Use Cases

1. **PM/BA evaluates chatbot answer quality**
   - Paste customer message + bot answer → receive structured scoring & recommendations

2. **QA tests new conversational flows**
   - Validate whether new intents or flows return safe and complete answers

3. **Compliance reviews risk-sensitive messages**
   - Quickly highlight potentially risky statements (fees, legal claims, deadlines)

4. **Regression testing after model or prompt updates**
   - Compare old vs. new answers using standardized scoring

## Technical Details

- **Frontend**: Streamlit
- **Backend**: Python with OpenAI API
- **Model**: GPT-4o-mini (default) or GPT-4o for evaluation
- **Temperature**: 0.1 (deterministic outputs)
- **Output Format**: Structured JSON with validation and error handling

## Project Structure

```
ai-chatbot-evaluation-dashboard/
├── app.py              # Main Streamlit application
├── requirements.txt    # Python dependencies
├── .env.example        # Example environment file
├── .gitignore          # Git ignore file
└── README.md           # This file
```

## Requirements

- Python 3.8+
- OpenAI API key
- Streamlit
- See `requirements.txt` for full dependency list

## MVP Scope

**Included:**
- Single-response evaluation
- Five evaluation criteria
- Risk flagging and escalation recommendations
- Visual scoring interface

**Not Included (Post-MVP):**
- Full RAG knowledge base integration
- Large-scale batch testing
- Analytics dashboards or historical logs
- Multi-language evaluation
- API integration with actual bank chatbot

## Success Metrics

- Reduce manual review time per answer by ≥50%
- Surface quality risks with at least 80% consistency compared to manual evaluation
- Provide actionable feedback understandable by non-technical stakeholders

## License

MIT
