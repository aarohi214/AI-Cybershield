# AI CyberShield 🛡️

> A hybrid cybersecurity analysis dashboard that combines phishing classification, URL reputation checks and password-strength diagnostics into explainable security feedback.

**Python · Streamlit · scikit-learn · NLP · Gemini · Threat intelligence**

[Watch the team demo](https://drive.google.com/file/d/1WKN7hKyOXHBFVC2OlNT4OnJekIhvUHKs/view?usp=sharing) · [Original team repository](https://github.com/Praj044/AI-Cybershield)

## The problem

A single classifier cannot reliably determine whether an email, URL or credential is safe. CyberShield explores multiple complementary signals and brings their findings into a single interactive dashboard.

## Architecture

```mermaid
flowchart TD
  UI["Streamlit dashboard"] --> P["Concurrent analysis"]
  P --> ML["TF-IDF + logistic regression"]
  P --> NLP["Rule-based text analysis"]
  P --> URL["URL heuristics + URLhaus / VirusTotal"]
  P --> PW["Password-strength evaluation"]
  P --> GEN["Gemini contextual analysis"]
  ML --> S["Security score / explanations"]
  NLP --> S
  URL --> S
  PW --> S
  GEN --> S
```

Parallel execution uses Python's ThreadPoolExecutor. The security-score module starts at 100 and deducts points for weak passwords, phishing signals and URL risk. A higher score indicates better assessed security; it is a heuristic, not a probability or guarantee of safety.

## Core modules

| Module | Responsibility |
|---|---|
| `app.py` | Interactive Streamlit dashboard |
| `ml_phishing.py`, `phishing_nlp.py` | Supervised and linguistic phishing analysis |
| `link_analyzer.py` | URL heuristics and concurrent threat-intelligence checks |
| `password_checker.py` | Password-strength scoring with zxcvbn |
| `ai_engine.py` | Gemini-powered contextual feedback |
| `score_calculator.py` | Risk deductions and security-score grades |
| `test_ml*.py` | Model demonstrations and test scripts |

## Run locally

```bash
git clone https://github.com/aarohi214/AI-Cybershield.git
cd AI-Cybershield
python -m venv .venv
# Activate .venv for your operating system
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and configure your own Gemini API key for generative features. `VT_API_KEY` is optional for VirusTotal integration. Never commit keys.

```bash
streamlit run app.py
```

Use synthetic inputs for demonstrations; URL intelligence can send URLs to third-party services, and AI analysis may transmit input to the configured provider. Do not enter actual passwords, credentials or confidential email contents.

## Evaluation and limitations

The repository includes model-evaluation scripts and recorded output. The checked-in smoke-test output also records a false positive, so the project does not claim production-grade detection accuracy. Independent evaluation on unseen data, API-failure handling and calibrated scoring are important next steps.

This is an educational defensive-security prototype, not a substitute for established security controls.

## Credits

Team: **Prajjwal Gupta · Aarohi Patel · Alok Kumar**

Original project: [Praj044/AI-Cybershield](https://github.com/Praj044/AI-Cybershield).
