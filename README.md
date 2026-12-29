# SheikhAI (WIP)

An ongoing, part-time personal project building an advanced, context-aware AI application named **SheikhAI**. It is designed to retrieve authentic Islamic knowledge from the Quran, the six canonical Hadith books (Sahih Sittah), and traditional Tafsir using a Retrieval-Augmented Generation (RAG) vector database. 

This project aims to provide accurate textual references while maintaining strict ethical guardrails—explicitly functioning as an educational information resource rather than a source of legal rulings (Fatwa).

---

## 🚧 Project Status: Work in Progress (Part-Time)

This project is currently being developed on a part-time basis. Core features are actively being built, tested, and refined. Contributions, feedback, and suggestions are welcome!

- [x] Initial concept & architecture design
- [ ] Data ingestion pipelines (Quran, Hadith, Tafsir embedding)
- [ ] Vector database setup & retrieval optimization
- [ ] Chat summarization & persistent Islamic identity/guardrail injection
- [ ] Model selector and backend LLM integration
- [ ] Frontend UI development

---

## 🌟 Planned Key Features

* **Comprehensive Knowledge Base:** Integrates data from:
  * **The Holy Quran:** Arabic text, translations, and transliterations.
  * **Hadith Collections:** The 6 major books (Sahih al-Bukhari, Sahih Muslim, Sunan an-Nasa'i, Sunan Abu Dawud, Jami' at-Tirmidhi, and Sunan Ibn Majah).
  * **Tafsir:** Contextual commentary and exegesis.
* **RAG Architecture:** Employs a vector database to perform semantic search, ensuring responses are deeply grounded in verified classical texts.
* **Persistent Guardrails & Summarization:** Features a custom chat summarization algorithm that continuously injects immutable system reminders to keep the AI anchored in its Islamic context, cite sources accurately, and explicitly decline issuing religious rulings.
* **Model Flexibility:** Built to support multiple LLM backends so users can switch between models via the UI.
* **Interactive UI:** A planned responsive chat interface with model selection options and source citation views.

---

## 🏗️ Architecture Overview

```text
[ User Query ] 
      │
      ▼
[ Chat Interface / UI ] ──► [ Model Selector ]
      │
      ▼
[ Summarization & Guardrail Engine ] (Continuously injects Islamic Context & Non-Fatwa Disclaimer)
      │
      ▼
[ RAG Vector Database ] ──► (Retrieves relevant chunks from Quran, Hadith, & Tafsir)
      │
      ▼
[ LLM Generation ] ──► [ Response with Source Citations ]
