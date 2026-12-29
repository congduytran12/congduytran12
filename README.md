<div align="center">

# Hi, I'm Duy 👋

**Data Analyst at FPT Information System · Data Science & AI degree (HUST)**
<br>
I build machine learning and LLM apps, each with code and a live demo.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Tran_Cong_Duy-0A66C2?style=flat-square)](https://www.linkedin.com/in/tran-cong-duy-59a5ba230/)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-congduytran12-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/congduytran12)
[![Email](https://img.shields.io/badge/Email-congduytran12%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:congduytran12@gmail.com)
![Location](https://img.shields.io/badge/Hanoi-Vietnam-2F80ED?style=flat-square&logo=googlemaps&logoColor=white)

**Try them now:** [ML demos (spam, adversarial attacks, drug-target affinity)](https://huggingface.co/spaces/congduytran12/ml-demos) · [LangChain chatbot](https://congduytran12-langchain-chatbots.streamlit.app) · [Chess](https://chess-playing-ai.vercel.app) · [Salary predictor](https://congduytran12-salary-prediction.streamlit.app)

</div>

## About me

- 🎓 Degree in **Data Science & Artificial Intelligence** from Hanoi University of Science and Technology
- 📊 **Data Analyst** at FPT Information System: reports and dashboards on Oracle Analytics Server for Government Sector projects (310 tasks delivered, 305 in production), built with SQL, OBIEE logical SQL and custom HTML/JavaScript charts
- 🤖 Outside work I build **machine learning, deep learning and LLM applications**: the six projects below, each with code and a hosted demo
- 🔬 Research assistant at the University of Koblenz (Germany) on fairness in clustering

## Featured projects

### 💬 [Chatbot-Langchain](https://github.com/congduytran12/Chatbot-Langchain) · [Live demo](https://congduytran12-langchain-chatbots.streamlit.app)
One chat page that answers from web search, uploaded PDFs and websites, with numbered source citations under each answer.
- No model to pick: it tries Groq, OpenRouter, Gemini and Cloudflare Workers AI in turn and moves on at once when one fails or is rate limited; a local Ollama model works too
- Conversations can be downloaded as Markdown; the live demo uses shared keys when set, otherwise your own free Groq key

`LangChain` `Streamlit` `Ollama` `Docker` `pytest`

### 🛡️ [Adversarial-Training-Demo](https://github.com/congduytran12/Adversarial-Training-Demo) · [Live demo](https://huggingface.co/spaces/congduytran12/ml-demos) · [Model on Hugging Face](https://huggingface.co/congduytran12/fgsm-rs-preact-resnet18-cifar10)
A Gradio demo that attacks CIFAR-10 classifiers with FGSM and AutoAttack and compares a standard model with state-of-the-art robust models from RobustBench. The repo also trains and evaluates a robust model of my own.
- My own PreAct ResNet-18, trained with fast adversarial training (FGSM from a random start) in under 10 minutes on a free Colab T4: 79.5% clean accuracy and 42.8% under standard AutoAttack (ε = 8/255, first 1,000 test images); the standard model keeps none of the images correct under the APGD attacks
- Sanity check from the README: the gradient-free Square attack leaves more images correct (50.9%) than the gradient attacks (42.8-45.3%), so there is no sign of hidden gradients; weights and a model card are on Hugging Face

`PyTorch` `AutoAttack` `RobustBench` `Gradio`

### 📨 [Spam-Detection](https://github.com/congduytran12/Spam-Detection) · [Live demo](https://huggingface.co/spaces/congduytran12/ml-demos)
Fine-tuned RoBERTa that flags spam in SMS, Telegram and email text.
- 99.06% accuracy and 98.75% F1 on a deduplicated test set of 5,443 messages (TF-IDF + logistic regression: 96.90% and 95.85%)
- The demo shows which words push a message towards spam or away from it, and can score a whole CSV at once; hosted on Hugging Face Spaces, trained on Google Colab

`PyTorch` `Transformers` `Gradio` `Hugging Face`

### 🧬 [Drug-Target Interaction Prediction](https://github.com/congduytran12/Drug-Target-Interaction-Prediction) · [Live demo](https://huggingface.co/spaces/congduytran12/ml-demos)
A web app and REST API that predicts binding affinity (pKd) between drugs and protein targets, one pair at a time or for a whole CSV file.
- MLP on Morgan fingerprints and protein k-mer frequencies, trained on BindingDB: RMSE 0.65 on a random split, against 0.82 for the DeepPurpose model it replaced
- Results over 5 seeds (mean ± sd) on random, cold-drug and cold-target splits, so the gain on unseen drugs and proteins is shown to be small; handles the 47% of labels censored at pKd 5
- Every prediction carries an inside / edge / outside label with the typical error of that group, and an 80% interval from split conformal prediction: 80.1% of held-out pairs fall inside it, but only 71.5% of the pairs with a real measurement, which the repo reports openly

`PyTorch` `RDKit` `Flask` `Docker`

### 📊 [Salary-Prediction-Deployment](https://github.com/congduytran12/Salary-Prediction-Deployment) · [Live demo](https://congduytran12-salary-prediction.streamlit.app)
A Streamlit app that estimates a developer's salary from the Stack Overflow survey (2011-2026) and shows a range built to contain the real salary of about 80% of developers.
- Gradient boosting: test RMSE $29.6K and R² 0.64, against $30.6K for the decision tree it replaced; the estimate never falls when years of experience are added
- The 80% range uses conformalized quantile regression: the real salary is inside it for 80.1% of the test set and 79.2% of 2026 (trained on 2011-2025); a "Why this estimate?" breakdown uses sampled Shapley values

`Streamlit` `scikit-learn` `Pandas`

### ♟️ [Chess-Playing-AI](https://github.com/congduytran12/Chess-Playing-AI) · [Play it live](https://chess-playing-ai.vercel.app)
A Pygame chess game that runs on desktop and in the browser.
- Play against Stockfish or a built-in NegaMax AI with alpha-beta pruning, or online with a room code
- Puzzles, game analysis, accounts, Elo rating and an optional LLM coach (English and Vietnamese)

`Python` `Pygame` `WebAssembly` `Supabase` `Vercel`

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
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
