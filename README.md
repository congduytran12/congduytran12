<div align="center">

# Hi, I'm Duy 👋

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=800&center=true&vCenter=true&width=600&lines=Data+Analyst+%40+FPT+Information+System;Data+Science+%26+AI+Bachelor+%40+HUST;Turning+data+and+models+into+working+apps" alt="Data Analyst at FPT Information System, Data Science and AI Bachelor at HUST" />

[![Email](https://img.shields.io/badge/Email-congduytran12%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:congduytran12@gmail.com)
![Location](https://img.shields.io/badge/Hanoi-Vietnam-2F80ED?style=flat-square&logo=googlemaps&logoColor=white)

</div>

## About me

- 🎓 Studied **Data Science & Artificial Intelligence** at Hanoi University of Science and Technology
- 📊 Working as a **Data Analyst** at FPT Information System, building reports and dashboards with SQL and Oracle Analytics Server
- 🤖 Interested in **machine learning, deep learning and LLM applications**

## Featured projects

### ♟️ [Chess-Playing-AI](https://github.com/congduytran12/Chess-Playing-AI) · [Play it live](https://chess-playing-ai.vercel.app)
A Pygame chess game that runs on desktop and in the browser.
- Play against Stockfish or a built-in NegaMax AI with alpha-beta pruning, or online with a room code
- Puzzles, game analysis, accounts, Elo rating and an optional LLM coach (English and Vietnamese)

`Python` `Pygame` `WebAssembly` `Supabase` `Vercel`

### 🧬 [Drug-Target Interaction Prediction](https://github.com/congduytran12/Drug-Target-Interaction-Prediction) · [Live demo](https://huggingface.co/spaces/congduytran12/ml-demos)
A web app and REST API that predicts binding affinity (pKd) between drugs and protein targets, one pair at a time or for a whole CSV file.
- MLP on Morgan fingerprints and protein k-mer frequencies, trained on BindingDB: RMSE 0.65 on a random split, against 0.82 for the DeepPurpose model it replaced
- Results over 5 seeds (mean ± sd) on random, cold-drug and cold-target splits, so the gain on unseen drugs and proteins is shown to be small; handles the 47% of labels censored at pKd 5

`PyTorch` `RDKit` `Flask` `Docker`

### 📨 [Spam-Detection](https://github.com/congduytran12/Spam-Detection) · [Live demo](https://huggingface.co/spaces/congduytran12/ml-demos)
Fine-tuned RoBERTa that flags spam in SMS, Telegram and email text.
- 99.06% accuracy and 98.75% F1 on a deduplicated test set of 5,443 messages (TF-IDF + logistic regression: 96.90% and 95.85%)
- The demo shows which words push a message towards spam or away from it, and can score a whole CSV at once; hosted on Hugging Face Spaces, trained on Google Colab

`PyTorch` `Transformers` `Gradio` `Hugging Face`

### 💬 [Chatbot-Langchain](https://github.com/congduytran12/Chatbot-Langchain) · [Live demo](https://congduytran12-langchain-chatbots.streamlit.app)
One chat page that answers from web search, uploaded PDFs and websites, with numbered source citations under each answer.
- No model to pick: it tries Groq, OpenRouter, Gemini and Cloudflare Workers AI in turn and moves on at once when one fails or is rate limited; a local Ollama model works too
- Conversations can be downloaded as Markdown; the live demo uses shared keys when set, otherwise your own free Groq key

`LangChain` `Streamlit` `Ollama` `Docker` `pytest`

### 🛡️ More
- [Salary-Prediction-Deployment](https://github.com/congduytran12/Salary-Prediction-Deployment) ([live](https://congduytran12-salary-prediction.streamlit.app)): Streamlit app that estimates a developer salary and a likely range from the Stack Overflow survey 2011-2026. Gradient boosting (test RMSE $29.6K, R² 0.64, against $30.6K for the decision tree it replaced), with a "Why this estimate?" breakdown using sampled Shapley values
- [Adversarial-Training-Demo](https://github.com/congduytran12/Adversarial-Training-Demo) ([live](https://huggingface.co/spaces/congduytran12/ml-demos)): a Gradio demo of adversarial training; a standard model falls to 0% accuracy under APGD at eps 8/255, robust models keep 73.5-77% under the worst of three attacks (200 CIFAR-10 images), plus a curve of how the probability of each model's original answer falls as the attack gets stronger

## Tech stack

**Languages & data**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=databricks&logoColor=white)
![Oracle Analytics](https://img.shields.io/badge/Oracle_Analytics_Server-F80000?style=for-the-badge)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

**Machine learning & LLM**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)

**Apps & deployment**

![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

## GitHub activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=congduytran12&theme=tokyonight&hide_border=true" alt="GitHub contribution streak" />

</div>
