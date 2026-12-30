# 🚀 [Tips Hindawi](https://www.tipshindawi.com/) Challenge (June–July) 2026

> 🏆 This repository is my official submission for the [**Tips Hindawi**](https://www.tipshindawi.com/) **Challenge (June–July) 2026**.

## 👤 Participant

| Field            | Value                                                 |
| ---------------- | ----------------------------------------------------- |
| Full Name        | Ashraqat Eid                                          |
| Project Name     | Dawaya           |
| GitHub Username  | `ashraqateid255-max`                                       |
| Challenge Batch  | June–July 2026                                        |
| Training Program | Large Language Models (LLMs) Program                  |
| Organization     | [**Edrak for Ai**](https://edrak4ai.com/en)           |

---

# 📖 Project Overview

A safety-first Retrieval-Augmented Generation (RAG) assistant that answers pharmaceutical questions using **only** FDA drug label content (142 drugs, 6,794 chunks). It identifies the drug in the question, retrieves the relevant label sections, and returns a structured answer with page citations. Drug names that are not in the dataset are refused instead of guessed.

```
User Question
   │
   ▼
Query Analyzer (drug name, intent, personal-advice flag) + Fuzzy Matching
   │
   ▼
Router ──► Unknown drug ──► Safe refusal
   │
   ▼
Hybrid Retriever (FAISS + BM25, Reciprocal Rank Fusion, filtered by drug)
   │
   ▼
LLM Answer (validated JSON) + Source Citations
```

> ⚠️ **Disclaimer:** This is an educational project, not a medical device. Always consult a doctor or pharmacist.

---

# ✨ Features

* **Hybrid search:** semantic (FAISS) and keyword (BM25) retrieval combined with RRF.
* **Drug-aware chunking:** every chunk is tagged with its drug name and page numbers.
* **Typo tolerance:** e.g. `Amoxicilin` is matched to `Amoxicillin`.
* **Guardrails:** unknown drugs are refused, and answers carry a safety note.
* **Structured output:** JSON answers with a one-step LLM repair if parsing fails.
* **Citations:** drug name and source pages for retrieved answers.
* **Common names:** e.g. `Panadol` is mapped to `Acetaminophen`.
* **Plain-language summary:** the model rewrites answers in simple words.
* **Web app:** a Streamlit chat interface.
* **Persistent index:** the FAISS index is saved and reused.

---

# 🛠️ Technologies Used

| Component       | Tool                                 |
| --------------- | ------------------------------------ |
| LLM             | `mistralai/Mistral-7B-Instruct-v0.2` |
| Embeddings      | `BAAI/bge-base-en-v1.5`              |
| Orchestration   | Plain Python, LangChain utilities                     |
| Retrieval       | FAISS, `rank_bm25`                   |
| Fuzzy matching  | RapidFuzz                            |
| PDF loading     | pypdf                                |
| Web interface   | Streamlit, Cloudflare Tunnel         |
| Model inference | Hugging Face Transformers, PyTorch   |

---

# ⚙️ Installation

The app runs on Kaggle, so nothing needs to be installed on your computer.

1. Upload `dawaya.ipynb` to Kaggle.
2. Turn on **GPU** and **Internet** in the notebook settings.
3. Add the dataset that contains `drug_reference_v2.pdf`. If its path differs, update `DRUG_PDF_PATH` in the last cell.

---

# 🚀 Usage

1. Click **Run All**.
2. Open the `trycloudflare.com` link printed by the last cell.
3. Ask a question, for example: `Side effects of Panadol`.

The first load takes several minutes. The link is temporary, public to anyone who has it, and stops when the session ends.

---

# 📸 Demo

| Question                                           | Behaviour                                              |
| -------------------------------------------------- | ------------------------------------------------------ |
| `Albendazole - Dosage Forms?`                      | Answers: 200 mg tablet, with source pages              |
| `tell me about Amoxicilin side effects`            | Corrects the typo and lists side effects               |
| `I have penicillin allergy, can I take Amoxicillin?` | Reports the label contraindication and advises a doctor |
| `What are the side effects of ZyrtecFakeDrug123?`  | Refuses: drug not found                                |

---

# 📈 Results

Evaluated on 6 test questions:

| Metric           | Score      |
| ---------------- | ---------- |
| Routing accuracy | 6/6        |
| Answer status    | 5/6        |
| Valid JSON       | 5/6        |
| Retrieval purity | 100%       |

These measure routing and output format, not the medical correctness of the answers.

---

# ⚠️ Known Limitations

* The model can produce wrong medical statements. In testing, it wrongly linked Misoprostol ulcer prevention to pregnant women, although pregnancy is a contraindication.
* Personal questions may return `not_found` even when the label has relevant information.
* Do not rely on the answers for medical decisions.

---

# 🔮 Future Improvements

* Make personal-advice questions return consistent answers.
* Expand the evaluation set and check answer faithfulness.
* Add a reranker after hybrid retrieval.
* Deploy to permanent hosting.
* Verify and expand the list of common names.
* Add Arabic question support.

---

# 📚 About the Challenge

This project was developed as part of the [**Tips Hindawi**](https://www.tipshindawi.com/) **Challenge (June–July) 2026**.

[Tips Hindawi](https://www.tipshindawi.com/) is the internships department of [**Edrak for Ai**](https://edrak4ai.com/en), and the challenge encourages participants to build real-world projects, apply practical skills, and showcase their work through GitHub.

For more information about the challenge, training programs, and upcoming batches, visit the official [Tips Hindawi](https://www.tipshindawi.com/) website.

---

# 📄 License

This project is shared for educational and portfolio purposes.
