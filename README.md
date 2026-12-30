![Abdullah Irfan — AI/ML Developer. Gradient descent on a quadratic loss surface.](./loss-contours.svg)

<div align="center">

**Lahore, Pakistan** &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/abdullah-irfan-ml/) &nbsp; · &nbsp; [AI assistant demo](https://sa-embroidery-chatbot-production-949e47bb.up.railway.app/) &nbsp; · &nbsp; [ML Studio demo](https://ml-pipeline-studio.streamlit.app/)

</div>

In my family’s embroidery business, a customer might have a photo of a broken part and no idea what to call it. That’s why I built a search assistant that can start with a photo and turn a conversation into a quote request.

I build AI assistants and machine learning tools in Python. I focus on two problems in particular — knowing when a chatbot should ask for clarification and measuring whether a model actually improved.

## Selected projects

<table>
<tr>
<td width="50%" valign="middle">
<a href="https://github.com/Abdii-aut/sa-embroidery-chatbot"><img src="https://raw.githubusercontent.com/Abdii-aut/sa-embroidery-chatbot/main/docs/images/landing.png" alt="SA Embroidery photo and part number search"></a>
</td>
<td width="50%" valign="middle">
<a href="https://github.com/Abdii-aut/ml-pipeline-studio"><img src="https://raw.githubusercontent.com/Abdii-aut/ml-pipeline-studio/main/screenshots/04_model_comparison.png" alt="ML Pipeline Studio model comparison"></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>SA Embroidery AI Assistant</h3>
<p>Customers can search 545 spare parts by photo, part number or description. The assistant handles follow-ups in English and Roman Urdu and drafts a WhatsApp quote request for human review. The project includes 76 regression tests.</p>
</td>
<td width="50%" valign="top">
<h3>ML Pipeline Studio</h3>
<p>Upload a CSV, inspect the preprocessing plan and compare up to nine models using cross-validation. Check if tuning improves the baseline, then make individual or batch predictions.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<p><strong>FastAPI · RAG · Docker</strong></p>
<a href="https://sa-embroidery-chatbot-production-949e47bb.up.railway.app/">Try the assistant</a> · <a href="https://github.com/Abdii-aut/sa-embroidery-chatbot#architecture">Architecture</a>
</td>
<td width="50%" valign="top">
<p><strong>Streamlit · scikit-learn · Pandas</strong></p>
<a href="https://ml-pipeline-studio.streamlit.app/">Try the app</a> · <a href="https://github.com/Abdii-aut/ml-pipeline-studio#evaluation-methodology">Evaluation</a>
</td>
</tr>
</table>

## Toolkit

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/python/python-original.svg" height="28" alt="Python"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/fastapi/fastapi-original.svg" height="28" alt="FastAPI"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/postgresql/postgresql-original.svg" height="28" alt="PostgreSQL"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/docker/docker-original.svg" height="28" alt="Docker"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/git/git-original.svg" height="28" alt="Git"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/scikitlearn/scikitlearn-original.svg" height="28" alt="scikit-learn"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/pandas/pandas-original.svg" height="28" alt="pandas"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/numpy/numpy-original.svg" height="28" alt="NumPy"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/streamlit/streamlit-original.svg" height="28" alt="Streamlit">

**AI & retrieval** &nbsp; Multimodal chatbots · Retrieval-augmented generation (RAG) · BM25

**Development** &nbsp; Python · FastAPI · PostgreSQL · Docker · Git

**Machine learning** &nbsp; scikit-learn · pandas · NumPy · Streamlit

## Engineering notes

- **Retrieval** — When several parts match a query, the assistant asks for a machine model or part number before drafting a request. [See the retrieval flow](https://github.com/Abdii-aut/sa-embroidery-chatbot#ai-and-retrieval).
- **Evaluation** — I caught a misleading comparison between a tuned model’s cross-validation score and a baseline’s single test split. Both now use the same folds.

I’m studying Computer Science at Government College University, Lahore. [Get in touch](https://www.linkedin.com/in/abdullah-irfan-ml/) for AI/ML roles, freelance projects or collaborations.
