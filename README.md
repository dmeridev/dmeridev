<h1 align="center">David Mérida</h1>
<p align="center"><b>AI Software Engineer</b> · Sevilla, España</p>
<p align="center">
  <a href="https://www.linkedin.com/in/davidmeridamesa/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://consorcio-rag-7mdqdogulktgay6rkan6xf.streamlit.app/"><img src="https://img.shields.io/badge/Demo-consorcio--RAG-FF4B4B?logo=streamlit&logoColor=white" alt="Demo consorcio-RAG"></a>
  <a href="https://tramitador-langgraph.streamlit.app/"><img src="https://img.shields.io/badge/Demo-tramitador--LangGraph-FF4B4B?logo=streamlit&logoColor=white" alt="Demo tramitador-LangGraph"></a>
</p>
<p align="center"><a href="#-español">🇪🇸 Español</a> · <a href="#-english">🇬🇧 English</a></p>

---

## 🇪🇸 Español

Llevo **IA generativa a producción** en el sector asegurador: agentes con tool calling,
extracción de datos de documentos con LLMs y evaluación de su acierto, coste y
fidelidad. Antes, 4 años como desarrollador full stack (Java, Spring Boot, Angular) para
clientes industriales internacionales.

Lo que más me interesa es la ingeniería alrededor del modelo: que la IA sea **fiable,
medible y barata** en producción.

### 🔎 Proyecto destacado: [consorcio-RAG](https://github.com/dmeridev/consorcio-RAG) · [▶ Demo](https://consorcio-rag-7mdqdogulktgay6rkan6xf.streamlit.app/)

Asistente que responde preguntas sobre la normativa del Consorcio de Compensación de
Seguros **citando el artículo exacto**.

- Búsqueda híbrida (embeddings + BM25 con Reciprocal Rank Fusion): **80 % de recall@5**
  sobre 59 preguntas de evaluación.
- Respuestas con citas **verificadas en el código** y fidelidad medida con un LLM como juez.
- Embeddings con ONNX Runtime para caber en un hosting gratuito.
- **CI/CD** con GitHub Actions: la evaluación funciona como test y la demo solo se publica
  si pasa.

### 🧭 [tramitador-LangGraph](https://github.com/dmeridev/tramitador-LangGraph) · [▶ Demo](https://tramitador-langgraph.streamlit.app/)

Tramitador de siniestros con **LangChain** y **LangGraph**: del correo del asegurado a una
propuesta razonada, que **aprueba o corrige una persona**. Datos inventados y normativa pública.

- El LLM lee el correo y valora el evento con la normativa; las reglas de la póliza las aplica
  el código.
- Grafo con estado, bucles y **pausas para la revisión humana**, que se pueden reanudar otro día.
- **Grafo frente a agente libre**, con los mismos 24 casos: 22 aciertos y ninguna decisión firme
  equivocada, frente a 18 aciertos y 4 decisiones firmes equivocadas.
- Reutiliza la búsqueda de consorcio-RAG. Tests y **CI** con GitHub Actions.

---

## 🇬🇧 English

I bring **generative AI to production** in the insurance sector: tool-calling agents,
LLM-based document data extraction, and evaluation of accuracy, cost and faithfulness.
Before that, 4 years as a full-stack developer (Java, Spring Boot, Angular) for
international industrial clients.

What I enjoy most is the engineering around the model: making AI **reliable, measurable
and cheap** in production.

### 🔎 Featured project: [consorcio-RAG](https://github.com/dmeridev/consorcio-RAG) · [▶ Demo](https://consorcio-rag-7mdqdogulktgay6rkan6xf.streamlit.app/)

An assistant that answers questions about the regulations of Spain's Insurance
Compensation Consortium (*Consorcio de Compensación de Seguros*), **citing the exact
article**. The interface and the documents are in Spanish.

- Hybrid search (embeddings + BM25 with Reciprocal Rank Fusion): **80% recall@5** on a
  59-question evaluation set.
- Answers with citations **verified in code**, and faithfulness measured with an
  LLM-as-a-judge.
- Embeddings run on ONNX Runtime to fit a free hosting tier.
- **CI/CD** with GitHub Actions: the evaluation runs as a test, and the demo is only
  deployed when it passes.

### 🧭 [tramitador-LangGraph](https://github.com/dmeridev/tramitador-LangGraph) · [▶ Demo](https://tramitador-langgraph.streamlit.app/)

An insurance claims handler built with **LangChain** and **LangGraph**: from the policyholder's
email to a reasoned proposal that **a person approves or corrects**. Synthetic data, public
regulations, in Spanish.

- The LLM reads the email and assesses the event against the regulations; policy rules are
  applied in code.
- A stateful graph with loops and **human-in-the-loop pauses** that can be resumed days later.
- **Graph vs. free-running agent** on the same 24 cases: 22 correct and no wrong firm decisions,
  against 18 correct and 4 wrong firm decisions.
- Reuses the search from consorcio-RAG. Tests and **CI** with GitHub Actions.

---

## 🛠️ Tecnologías · Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?logo=openai&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langgraph&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
