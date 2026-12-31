<!-- ===================== HEADER ===================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&color=0:7F5AF0,50:9D4EDD,100:2CB67D&height=230&section=header&text=Ameni%20Fathallah&fontSize=60&fontColor=ffffff&fontAlignY=36&desc=AI%20Engineer%20%E2%80%A2%20LLMs%20%E2%80%A2%20RAG%20%E2%80%A2%20AI%20Agents&descSize=18&descAlignY=58&animation=fadeIn" alt="Ameni Fathallah"/>
</p>

<p align="center">
  <a href="https://github.com/Ameni-Fathallah">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2800&pause=900&color=9D4EDD&center=true&vCenter=true&multiline=false&width=680&height=45&lines=Hi+there%2C+I'm+Ameni+%F0%9F%91%8B;M2+AI%2C+Data+%26+Agentic+%40+Paris+Dauphine-PSL;I+build+RAG+systems+%26+LLM+agents;I+make+messy+data+trustworthy+%F0%9F%A7%B9;Full-stack+developer+turned+AI+engineer;Open+to+a+6-month+internship+%E2%80%A2+Feb+2027+%F0%9F%9A%80" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ameni-fathallah-4234b4284/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:amani.fathallah@dauphine.eu"><img src="https://img.shields.io/badge/Email-Contact%20me-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://github.com/Ameni-Fathallah?tab=followers"><img src="https://img.shields.io/github/followers/Ameni-Fathallah?label=Follow&style=for-the-badge&logo=github&color=7F5AF0" alt="Follow"/></a>
  <img src="https://img.shields.io/badge/Internship-Feb%202027-2CB67D?style=for-the-badge&logo=rocket&logoColor=white" alt="Open to internship"/>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Ameni-Fathallah&label=Profile%20views&color=9D4EDD&style=flat-square" alt="Profile views"/>
</p>

<!-- ===================== HIGHLIGHTS ===================== -->
<p align="center">
  <img src="https://img.shields.io/badge/%F0%9F%A5%87%20Ranked%201st-Bachelor%20in%20CS-7F5AF0?style=flat-square" alt="Ranked 1st"/>
  <img src="https://img.shields.io/badge/%F0%9F%8F%86%20Kaggle-Top%2070%20%2F%204%2C000-20BEFF?style=flat-square" alt="Kaggle"/>
  <img src="https://img.shields.io/badge/%F0%9F%94%8E%20RAG-Hit%408%2097%25-2CB67D?style=flat-square" alt="RAG"/>
  <img src="https://img.shields.io/badge/%F0%9F%A7%B9%20Data%20quality-3%20agencies%2C%201%20river-9D4EDD?style=flat-square" alt="Data quality"/>
  <img src="https://img.shields.io/badge/%F0%9F%8C%8D%20Speaks-FR%20%C2%B7%20EN%20%C2%B7%20ES-D14836?style=flat-square" alt="Languages"/>
</p>

<!-- ===================== ABOUT ===================== -->
<img src="assets/divider.svg" width="100%" alt=""/>

## 🧑‍💻 About me

<table>
<tr>
<td width="55%" valign="top">

I'm currently studying **Artificial Intelligence, Data & Agentic** at **Université Paris Dauphine-PSL**.

I started my journey in software development, building full-stack applications, and gradually became more interested in what AI can bring to real-world products.

I'm particularly interested in **LLMs, RAG, AI agents and NLP**, while continuing to build on my machine learning and data science background.

I enjoy working on projects that bring together data, AI and software engineering to create useful, reliable solutions.

</td>
<td width="45%" valign="top">

```python
class Ameni:
    school = "Paris Dauphine-PSL"
    degree = "M2 AI, Data & Agentic"

    interests = [
        "LLMs", "RAG", "AI Agents",
        "NLP", "Machine Learning"
    ]

    background = [
        "Data Science",
        "Full-Stack Development",
        "Cloud & AI"
    ]

    languages = [
        "French", "English", "Spanish"
    ]

    looking_for = "6-month internship, Feb 2027"

    def say_hi(self):
        return "Always curious, always learning!"
```

</td>
</tr>
</table>

<!-- ===================== PROJECTS ===================== -->
<img src="assets/divider.svg" width="100%" alt=""/>

## 🚀 Featured projects

<table>
  <tr>
    <td colspan="2" valign="top">
      <h3>🌊 Meuse Data Quality · cross-border river data pipeline <sub><sup>🆕 latest</sup></sub></h3>
      <img src="https://img.shields.io/badge/Data%20quality-9D4EDD?style=flat-square"/> <img src="https://img.shields.io/badge/FR%20%C2%B7%20BE%20%C2%B7%20NL-3%20agencies-2CB67D?style=flat-square"/> <img src="https://img.shields.io/badge/Provenance-W3C%20PROV%20style-7F5AF0?style=flat-square"/> <img src="https://img.shields.io/badge/Team-project-D14836?style=flat-square"/>
      <p>Water levels and flows of the Meuse come from three agencies (<b>Hub'Eau</b> in France, <b>SPW</b> in Wallonia, <b>Rijkswaterstaat</b> in the Netherlands), each with its own units, time zones, quality codes and station names. This pipeline turns them into <b>one clean, traceable table</b> to study the <b>July 2021 floods</b> and the <b>2022 drought</b>.</p>
      <p align="center"><img src="assets/meuse-pipeline.svg" width="100%" alt="Animated Meuse data-quality pipeline"/></p>
      <details>
      <summary><b>⚙️ How it works</b></summary>
      <br/>

1. **Acquire**: inventory of the raw package, sha256 fingerprints, manifest reconciliation.
2. **Profile**: flatten the JSON, automatic profiles, an anomaly register (X01…X21).
3. **Harmonise**: one common model, units to m³/s and m, every timestamp to UTC, quality codes mapped.
4. **Match**: link the same gauge across agencies with distance + Jaro-Winkler, scored with precision / recall.
5. **Validate**: domain rules (Q ≥ 0, max ≥ mean, flow grows downstream…) and a repair log.
6. **Impute**: fill gaps, with masking tests to measure the error.

</details>
      <details>
      <summary><b>💡 What I learned</b></summary>
      <br/>

- **Write assumptions down.** Each one (units, time zones, code meanings) sits in a register with its evidence and status, and validation tells us when one is wrong.
- **Fix the assumption, not the data.** A failed rule often points to a wrong hypothesis made during harmonisation.
- **Provenance is a feature.** Every step writes inputs, outputs, parameters and assumptions to a log, so any number can be traced back to its raw file.
- **"Same place" is not "same gauge".** Two stations 30 m apart can measure different things.

</details>
      <code>Python</code> <code>Pandas</code> <code>PyArrow</code> <code>ydata-profiling</code> <code>jellyfish</code> <code>pyproj</code> <code>pytest</code> <code>Jupyter</code>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3>🗄️ Text-to-SQL · Encoder–Decoder from scratch</h3>
      <img src="https://img.shields.io/badge/Seq2Seq%20%2B%20Attention-9D4EDD?style=flat-square"/> <img src="https://img.shields.io/badge/Exact%20match-25%25%20%E2%86%92%2045%25-2CB67D?style=flat-square"/> <img src="https://img.shields.io/badge/Trained%20from%20scratch-no%20pretrained%20model-7F5AF0?style=flat-square"/> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
      <p>Turns a question in plain English into the SQL query that answers it. Three encoder–decoder architectures built and trained <b>from scratch in PyTorch</b> on 75K examples: an LSTM baseline, an LSTM with <b>Bahdanau attention</b> and a <b>Transformer</b>, evaluated with exact match, BLEU, perplexity and SQL validity.</p>
      <p align="center"><img src="assets/text2sql-showcase.svg" width="100%" alt="Animated demo: the encoder reads the question and the schema, attention picks the words to copy, and the decoder writes the SQL query token by token"/></p>
      <details>
      <summary><b>⚙️ How it works</b></summary>
      <br/>

1. **Data**: 78K question / schema / query triples (WikiSQL + Spider), filtered to single-table queries, split 80/10/10.
2. **Preprocessing**: regex tokenizer, table names normalised to `the_table`, source = `question <SEP> schema`, vocabularies built on the training set only.
3. **Encoder**: embedding 256 → LSTM 512 reads the source into hidden states h₁…hₙ.
4. **Attention**: at every step the decoder weighs all hᵢ and builds a context vector, so it can look back at the exact word to copy.
5. **Decoder**: generates the query token by token until `<EOS>`, with greedy decoding or beam search (k = 5).
6. **Evaluation**: exact match, token accuracy, BLEU, perplexity, and SQL validity checked by running every query in SQLite.

</details>
      <details>
      <summary><b>📊 Results</b></summary>
      <br/>

| Model | Exact match | Token accuracy | BLEU | Valid SQL | Training |
|---|:---:|:---:|:---:|:---:|:---:|
| LSTM baseline | 25.4% | 80.1% | 71.5 | 75.0% | 26 min |
| **LSTM + attention** | **45.1%** | **86.3%** | **83.5** | **81.3%** | 51 min |
| Transformer | 26.7% | 74.2% | 68.0 | 75.6% | **15 min** |

</details>
      <details>
      <summary><b>💡 What I learned</b></summary>
      <br/>

- **Attention is what makes copying work.** It added +19.7 points of exact match and cut errors in the `WHERE` clause from 28% to 10%: the heatmaps show the model reading the schema to pick a column, and the question to copy a value.
- **Newer is not always better.** The Transformer overfit on 60K examples and stayed at baseline level, even though it trained 3.5× faster.
- **Error analysis beats scores.** 39% of queries contain a word outside the vocabulary, which caps exact match at about 61%: the next step is a copy mechanism, not a bigger model.
- **Decoding tricks have a cost.** Beam search gained only +0.3 point for 6× slower generation.
- **A fair comparison needs discipline.** Same data, same seed and same batch order for every model.

</details>
      <details>
      <summary><b>🎬 Full walkthrough (14 steps, 80 s)</b></summary>
      <br/>
      <p align="center"><img src="assets/text2sql-walkthrough.gif" width="100%" alt="Step-by-step animated walkthrough of the Text-to-SQL project"/></p>
      </details>
      <code>PyTorch</code> <code>LSTM</code> <code>Attention</code> <code>Transformer</code> <code>NLTK BLEU</code> <code>SQLite</code>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3>📦 Delivery Optimization · parcel delay forecasting + 3D platform</h3>
      <img src="https://img.shields.io/badge/Convex%20optimization-9D4EDD?style=flat-square"/> <img src="https://img.shields.io/badge/MAE%20(days)-6.14%20%E2%86%92%204.74-2CB67D?style=flat-square"/> <img src="https://img.shields.io/badge/Real%20orders-95K-7F5AF0?style=flat-square"/> <a href="https://ameni-fathallah.github.io/optimisation-livraison-colis/"><img src="https://img.shields.io/badge/Live%20demo-3D%20platform-D14836?style=flat-square"/></a>
      <p>When will the parcel arrive? A regression model predicts delivery times on <b>95K real Brazilian e-commerce orders</b> (Olist) by minimizing a regularized squared error. <b>Gradient descent, Armijo, Nesterov, SGD, mini-batch and Adam</b> are implemented in NumPy and compared: Nesterov reaches a 10⁻⁸ gap in 36 iterations, against 167 for plain gradient descent. The same approach is then applied to delivery routes, with <b>41% fewer km in simulation</b> than a nearest-neighbour rule. An interactive <b>3D platform</b> shows the results.</p>
      <p><a href="https://ameni-fathallah.github.io/optimisation-livraison-colis/"><b>🌍 Open the 3D platform</b></a> · <a href="https://github.com/Ameni-Fathallah/optimisation-livraison-colis"><b>📂 Code, report and video</b></a></p>
      <code>Python</code> <code>NumPy</code> <code>Pandas</code> <code>SciPy</code> <code>Scikit-learn</code> <code>Matplotlib</code> <code>Three.js</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔎 TalentLens</h3>
      <img src="https://img.shields.io/badge/Agentic%20RAG-9D4EDD?style=flat-square"/> <img src="https://img.shields.io/badge/Hit@8-84%25%20%E2%86%92%2097%25-2CB67D?style=flat-square"/>
      <p>Recruiters ask a CV database questions in plain language. <b>Hybrid search</b> (BM25 + embeddings) plus a <b>LangGraph agent</b> that extracts filters, validates results, remembers context and checks itself for hallucinations.</p>
      <code>Python</code> <code>LangGraph</code> <code>ChromaDB</code> <code>spaCy</code> <code>Streamlit</code>
    </td>
    <td width="50%" valign="top">
      <h3>🏙️ Municipal Complaints AI</h3>
      <img src="https://img.shields.io/badge/ML%20%2B%20NLP-9D4EDD?style=flat-square"/> <img src="https://img.shields.io/badge/Real--time-predictions-2CB67D?style=flat-square"/>
      <p>Predicts and prioritizes citizen complaints with Random Forest, XGBoost, K-Means, a tuned MLP and a <b>fine-tuned CamemBERT</b>. Geospatial mapping and an interactive Streamlit app with intervention recommendations.</p>
      <code>Scikit-learn</code> <code>Keras</code> <code>CamemBERT</code> <code>Streamlit</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🏠 House Prices · Kaggle</h3>
      <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white"/> <img src="https://img.shields.io/badge/Top%2070-out%20of%204%2C000-2CB67D?style=flat-square"/>
      <p>Full regression pipeline: EDA, feature engineering, K-Fold model comparison, then <b>out-of-fold stacking</b> and blending.</p>
      <code>Python</code> <code>Scikit-learn</code> <code>XGBoost</code> <code>Pandas</code>
    </td>
    <td width="50%" valign="top">
      <h3>🎬 AI Video Generation Platform</h3>
      <img src="https://img.shields.io/badge/Generative%20AI-9D4EDD?style=flat-square"/> <img src="https://img.shields.io/badge/Internship-Eklectic-2CB67D?style=flat-square"/>
      <p>Web platform turning text and images into videos with generative AI, with a <b>GPT-4o chatbot</b>, authentication, payments and cloud storage.</p>
      <code>Next.js 15</code> <code>MongoDB</code> <code>Stripe</code> <code>AWS S3</code>
    </td>
  </tr>
</table>

<details>
<summary><h3>🧪 More projects (click to expand)</h3></summary>
<br/>

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>🤝 CV × Freelance Matching</h4>
      <img src="https://img.shields.io/badge/Recommender-9D4EDD?style=flat-square"/>
      <p><sub>Recommends relevant freelance projects from a CV profile. Scraping, preprocessing, <b>TF-IDF + cosine similarity</b> scoring and interactive Plotly visuals.</sub></p>
      <code>Python</code> <code>TF-IDF</code> <code>Plotly</code>
    </td>
    <td width="33%" valign="top">
      <h4>🎓 Student Performance</h4>
      <img src="https://img.shields.io/badge/R%C2%B2-%E2%89%880.80-2CB67D?style=flat-square"/> <img src="https://img.shields.io/badge/Acc-70.5%25-2CB67D?style=flat-square"/>
      <p><sub>End-to-end data mining workflow on 1,220 students: skew-aware imputation, outlier handling, pipeline comparison, regression, classification, PCA, clustering and SMOTE, tuned with <b>GridSearch</b>.</sub></p>
      <code>Scikit-learn</code> <code>Pandas</code> <code>SMOTE</code>
    </td>
    <td width="33%" valign="top">
      <h4>🖼️ Seam Carving</h4>
      <img src="https://img.shields.io/badge/Graph%20theory-9D4EDD?style=flat-square"/> <img src="https://img.shields.io/badge/Width-%E2%88%9250%25-2CB67D?style=flat-square"/>
      <p><sub>Content-aware image resizing: Sobel energy map, image modeled as a <b>DAG</b>, optimal seams found by dynamic programming in O(V+E). Halves the width without visible distortion.</sub></p>
      <code>Python</code> <code>NumPy</code> <code>Dynamic programming</code>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h4>🩺 AI in Healthcare survey</h4>
      <img src="https://img.shields.io/badge/PCA%20%2B%20MCA-9D4EDD?style=flat-square"/>
      <p><sub>Statistical study of a 40-question survey on how people perceive AI in medicine. Descriptive stats, <b>PCA and MCA</b> to uncover perceived benefits, risks, trust and ethical concerns.</sub></p>
      <code>R</code> <code>FactoMineR</code> <code>Statistics</code>
    </td>
    <td width="33%" valign="top">
      <h4>🔥 Burnout Bayesian Network</h4>
      <img src="https://img.shields.io/badge/Causal%20modeling-9D4EDD?style=flat-square"/>
      <p><sub>Bayesian network modeling the causal links between workload, stress and exhaustion. <b>Evidence propagation</b> with pyAgrum and real-time risk simulation in an app.</sub></p>
      <code>Python</code> <code>pyAgrum</code> <code>Probabilistic AI</code>
    </td>
    <td width="33%" valign="top">
      <h4>🧬 Prostate Cancer · PSA</h4>
      <img src="https://img.shields.io/badge/R%C2%B2%20test-0.665-2CB67D?style=flat-square"/>
      <p><sub>Predicting PSA levels from clinical data. OLS vs <b>Ridge, Lasso, Elastic Net</b>, PLS/PCR, Random Forest and XGBoost with 10-fold CV. Lasso keeps 5 of 10 variables with zero overfitting.</sub></p>
      <code>Python</code> <code>Scikit-learn</code> <code>Regularization</code>
    </td>
  </tr>
</table>

</details>

<!-- ===================== STACK ===================== -->
<img src="assets/divider.svg" width="100%" alt=""/>

## 🛠️ Tech stack

<table align="center">
  <tr>
    <td align="center" width="140"><b>🧠 AI / ML</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,r&theme=dark" height="42"/>
      <br/>
      <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
      <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
      <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/>
      <img src="https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white"/>
      <img src="https://img.shields.io/badge/spaCy-09A3D5?style=flat-square&logo=spacy&logoColor=white"/>
      <img src="https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square"/>
      <img src="https://img.shields.io/badge/XGBoost-337AB7?style=flat-square"/>
      <img src="https://img.shields.io/badge/pyAgrum-6A5ACD?style=flat-square"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>📊 Data & quality</b></td>
    <td>
      <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
      <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
      <img src="https://img.shields.io/badge/Apache%20Arrow-D22128?style=flat-square&logo=apache&logoColor=white"/>
      <img src="https://img.shields.io/badge/ydata--profiling-7F5AF0?style=flat-square"/>
      <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/>
      <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square"/>
      <img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white"/>
      <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white"/>
      <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white"/>
      <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>🌐 Web</b></td>
    <td><img src="https://skillicons.dev/icons?i=nextjs,react,tailwind,nodejs,express,fastapi,laravel,mongodb,mysql&theme=dark" height="42"/></td>
  </tr>
  <tr>
    <td align="center"><b>☁️ Cloud & tools</b></td>
    <td><img src="https://skillicons.dev/icons?i=aws,gcp,git,github,postman,vscode&theme=dark" height="42"/></td>
  </tr>
  <tr>
    <td align="center"><b>💬 Languages</b></td>
    <td><img src="https://skillicons.dev/icons?i=python,java,js,c,php,mysql&theme=dark" height="42"/></td>
  </tr>
</table>

<!-- ===================== JOURNEY ===================== -->
<img src="assets/divider.svg" width="100%" alt=""/>

## 🧭 My journey

```text
2022 ── 🎓 Bachelor in Computer Science · Institut Supérieur d'Informatique
  │
2024 ── 💻 Full Stack Developer intern · Cynoia (Next.js + Strapi)
  │
2025 ── 🎬 Full Stack Developer intern · Eklectic (Generative AI video platform)
  │       🥇 Bachelor completed · ranked 1st, highest honors
  │
2025 ── 🧠 M2 AI, Data & Agentic · Université Paris Dauphine-PSL
  │
2026 ── 📈 Research internship · FAME benchmark (Dauphine × HEC Montréal)
  │
2027 ── 🚀 Next: 6-month AI / Data Science internship. Your team?
```

<details>
<summary><b>💼 Experience details</b></summary>
<br/>

**Data Annotator (research internship)** · FAME, Paris Dauphine-PSL × HEC Montréal · *Aug – Sep 2026*
Annotated financial news for relevance and impact on listed European companies, building a reference dataset for a benchmark of LLM-based investment agents.

**Full Stack Developer (intern)** · Eklectic · *Feb – Jun 2025*
AI video generation platform with Next.js 15, ShadCN UI, Framer Motion, MongoDB, NextAuth.js, Stripe, AWS S3 and a GPT-4o chatbot. Scrum team, GitHub and GitLab.

**Full Stack Developer (intern)** · Cynoia · *Jun – Aug 2024*
Dynamic tech blog with Next.js and Strapi as a headless CMS.

</details>

<details>
<summary><b>🎓 Education details</b></summary>
<br/>

**M2 Artificial Intelligence, Data & Agentic (AIDA)** · Université Paris Dauphine-PSL · *2025 – present*
Machine Learning · Generative AI · NLP · Reinforcement Learning · Monte-Carlo Search · Graph Mining · Big Data · Data Quality · AI on the Cloud

**Bachelor in Computer Science** (Software Engineering & Information Systems) · Institut Supérieur d'Informatique · *2022 – 2025*
Highest honors, ranked 1st in my class

**Community:** DataIn Dauphine club · formerly IEEE Student Branch and Microsoft club

</details>

<!-- ===================== STATS ===================== -->
<img src="assets/divider.svg" width="100%" alt=""/>

## 📈 GitHub activity

<!-- Cards generated in this repo by .github/workflows/summary-cards.yml -->
<p align="center">
  <img src="profile-summary-card-output/github_dark/0-profile-details.svg" alt="Profile details" width="100%"/>
</p>
<p align="center">
  <img src="profile-summary-card-output/github_dark/3-stats.svg" alt="GitHub stats" width="49%"/>
  <img src="profile-summary-card-output/github_dark/1-repos-per-language.svg" alt="Top languages" width="49%"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Ameni-Fathallah&hide_border=true&background=00000000&ring=9D4EDD&fire=2CB67D&currStreakLabel=9D4EDD&sideLabels=9F9F9F&dates=9F9F9F&currStreakNum=9F9F9F&sideNums=9F9F9F" alt="GitHub streak"/>
</p>

<!-- Animated 3D contribution graph (generated by .github/workflows/3d-contrib.yml) -->
<p align="center">
  <img src="profile-3d-contrib/profile-green-animate.svg" alt="3D contribution graph" width="100%"/>
</p>

<!-- Animated snake eating the contribution grid (generated by .github/workflows/snake.yml) -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ameni-Fathallah/Ameni-Fathallah/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Ameni-Fathallah/Ameni-Fathallah/output/github-snake.svg"/>
    <img alt="Snake animation" src="https://raw.githubusercontent.com/Ameni-Fathallah/Ameni-Fathallah/output/github-snake-dark.svg"/>
  </picture>
</p>

<!-- ===================== FOOTER ===================== -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=2500&pause=1200&color=2CB67D&center=true&vCenter=true&width=560&lines=Thanks+for+stopping+by!;Looking+for+an+AI+intern+in+Feb+2027%3F;Let's+connect+on+LinkedIn+%F0%9F%A4%9D" alt="Thanks"/>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2CB67D,50:9D4EDD,100:7F5AF0&height=120&section=footer&animation=twinkling" alt="footer"/>
</p>
