# Ciao, sono Giuseppe 👋

**Data Scientist** con un piede sempre più deciso nell'**AI applicata al business**. Trasformo dati grezzi in dashboard, modelli e analisi che guidano decisioni concrete, dalle vendite alla finanza fino alle operations, e uso LLM e strumenti di automazione per rendere quei processi più rapidi e scalabili.
📍 Italia
---

## Skills e Tech Stack

**Data & BI**  
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=flat-square&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?style=flat-square&logo=looker&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)

**Linguaggi e librerie**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)

**Machine Learning**  
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=flat-square&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

**AI & Automazione**  
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white)
![ChatGPT](https://img.shields.io/badge/ChatGPT-74AA9C?style=flat-square&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Make](https://img.shields.io/badge/Make-6D00CC?style=flat-square&logo=make&logoColor=white)
![Prompt Engineering](https://img.shields.io/badge/Prompt%20Engineering-412991?style=flat-square&logoColor=white)
![AI Agents](https://img.shields.io/badge/AI%20Agents-000000?style=flat-square&logoColor=white)

**Database, sviluppo e DevOps**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## Progetti in evidenza

### [Agente AI ibrido per un ufficio sinistri assicurativo](https://github.com/GiuseppeB-portfolio/agente-ibrido-sinistri)
Da un'unica chat risponde sulle regole di polizza, citando il paragrafo del manuale, e sui dati di 28.200 sinistri sintetici, calcolando KPI e grafici. Il modello sceglie da solo lo strumento; il codice che genera gira in un container Docker senza rete. Oltre 200 test automatici e **16 risposte corrette su 16** nelle prove finali, dopo le correzioni.  
**Perché l'ho creato:** chi gestisce sinistri cerca le regole nei documenti e i numeri nei dati, e spesso la risposta richiede entrambi.

`Claude` · `RAG` · `ChromaDB` · `Node.js` · `React` · `FastAPI` · `Docker`

### [Marketing Mix Modeling su Databricks](https://github.com/GiuseppeB-portfolio/marketing-mix-model-databricks)
Modello che stima il contributo di ogni canale media (TV, digital, social, search) alle vendite, tenendo conto di adstock e saturazione, con un optimizer che riassegna il budget tra i canali. A parità di spesa, la riallocazione suggerita porta un **uplift stimato del 16,6%** sulle vendite incrementali (R² 0,895).  
**Perché l'ho creato:** per affrontare con un modello vero la domanda che ogni marketing manager si pone, cioè dove spostare il prossimo euro di budget.

`Databricks` · `Python` · `scikit-learn` · `Ridge` · `Ottimizzazione SLSQP`

### [velo — pseudonimizzazione locale dei dati prima di passarli a un'AI](https://github.com/GiuseppeB-portfolio/velo)
Applicazione Python che pseudonimizza file Excel, CSV e JSON interamente in locale: l'utente sceglie i campi sensibili, li sostituisce con valori finti coerenti o segnaposto e ottiene un dizionario per ripristinare gli originali. Testata con CI su GitHub Actions, licenza MIT.  
**Perché l'ho creato:** usare un'AI sui dati aziendali è ormai quotidiano, ma condividere nomi, email o IBAN con un servizio esterno non dovrebbe esserlo.

`Python` · `Flask` · `Faker` · `openpyxl` · `Privacy / GDPR`

### [Retail Analytics Toolkit](https://github.com/GiuseppeB-portfolio/Retail-Analytics-Toolkit)
Quattro domande di business di una catena retail risolte con quattro famiglie di tecniche: regressione, classificazione, clustering e forecasting di serie storiche, confrontando modelli lineari, XGBoost e SARIMAX con validazione temporale corretta.  
**Perché l'ho creato:** per dimostrare che il modello va scelto in base alla struttura del dato, non alla sua popolarità.

`Python` · `scikit-learn` · `XGBoost` · `statsmodels`

### [Analisi vendite e performance commerciali in Power BI](https://github.com/GiuseppeB-portfolio/powerbi-analisi-finanziaria)
Report interattivo su due anni di vendite con schema a stella, misure DAX su margine, budget e target e una simulazione what-if dell'impatto di un aumento prezzi del 15%.  
**Perché l'ho creato:** per costruire una vista unica che risponda in pochi secondi alle domande di una riunione commerciale.

`Power BI` · `DAX` · `Data Modeling` · `ETL`

---

## Altri progetti

**Data Analysis & BI**  
[Marketing mix per una no-profit](https://github.com/GiuseppeB-portfolio/marketing-mix-analysis): analisi dell'efficacia di 7 canali su 2 anni di dati, tradotta in una proposta di budget operativa · `Python` `pandas` `Plotly`  
[World Happiness 2015-2019](https://github.com/GiuseppeB-portfolio/world-happiness-tableau): quattro dashboard narrative in Tableau con LOD e parametri ([dashboard live](https://public.tableau.com/views/WorldHappinessReport2015-2019AnalisieStrategia/Dove)) · `Tableau`  
[Analisi SQL multi-paese sullo sviluppo sostenibile](https://github.com/GiuseppeB-portfolio/Analisi_SQL_multi_paese_su_indicatori_globali_di_sviluppo_sostenibile): data warehouse con pattern staging → view e otto query analitiche progressive · `PostgreSQL`

**Machine Learning**  
[Progressione del diabete a 12 mesi](https://github.com/GiuseppeB-portfolio/Progressione-del-diabete-a-12-mesi-Ridge-Regression): Ridge Regression con validazione a due livelli e interpretazione clinica dei coefficienti · `scikit-learn`

**Software & sviluppo**  
[Owly Content Manager](https://github.com/GiuseppeB-portfolio/owly-content-manager): gestione di contenuti didattici in Python OOP, con CRUD, filtri, statistiche e CLI · `Python`  
[MeditActive API](https://github.com/GiuseppeB-portfolio/meditActive): API REST con test automatici e Docker · `Node.js` `Express` `MongoDB`  
[NYT clone](https://github.com/GiuseppeB-portfolio/nyt-clone): SPA React con pipeline CI/CD, container e monitoraggio ([demo](https://nytclonee.netlify.app/)) · `React` `Docker` `GitHub Actions`  
[Tongue News](https://github.com/GiuseppeB-portfolio/tongue-news): reader di Hacker News con pattern Repository e test ([demo](https://tongue-news-giuseppe.netlify.app/)) · `JavaScript`

---

## Cosa sto facendo ora

🎓 Ho completato il percorso del **Master Universitario di I livello in AI e Agenti AI per il Business** (Università Marconi · start2impact, 60 CFU), in attesa della discussione finale  
🤖 Progetto agenti AI e automazioni con n8n e Make per integrare gli LLM nei processi aziendali  
🔒 Sviluppo **velo** verso una prima release stabile  
📂 Pubblico progressivamente su questo profilo i progetti del percorso

---

## Contatti

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Giuseppe%20Bianco-0077B5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/giuseppe-bianco-data-analyst)
[![Email](https://img.shields.io/badge/Email-giuseppebianco27%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:giuseppebianco27@gmail.com)

Il percorso professionale completo è disponibile su LinkedIn e nel CV, che invio su richiesta.
