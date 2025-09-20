# **IntelliDocs** 📝🤖  
🚀 **AI-powered Multi-Agent RAG system for intelligent document querying with fact verification**  

---

## **📌 Overview**  

**IntelliDocs** is a **multi-agent Retrieval-Augmented Generation (RAG) system** designed to help users query **long, complex documents** with **accurate, fact-verified answers**. Unlike traditional chatbots like **ChatGPT or DeepSeek**, which **hallucinate responses and struggle with structured data**, IntelliDocs **retrieves, verifies, and corrects** answers before delivering them.  

💡 **Key Features:**  
✅ **Multi-Agent System** – A **Research Agent** generates answers, while a **Verification Agent** fact-checks responses.  
✅ **Hybrid Retrieval** – Uses **BM25 and vector search** to find the most relevant content.  
✅ **Handles Multiple Documents** – Selects the most relevant document even when multiple files are uploaded.  
✅ **Scope Detection** – Prevents hallucinations by **rejecting irrelevant queries**.  
✅ **Fact Verification** – Ensures responses are accurate before presenting them to the user.  
✅ **Web Interface with Gradio** – Allowing seamless document upload and question-answering.  

---

## **🛠️ How IntelliDocs Works**  

### **1️⃣ Query Processing & Scope Analysis**  
- Users **upload documents** and **ask a question**.  
- IntelliDocs **analyzes query relevance** and determines if the question is **within scope**.  
- If the query is **irrelevant**, IntelliDocs **rejects it** instead of generating hallucinated responses.  

### **2️⃣ Multi-Agent Research & Retrieval**  
- **Docling** parses documents into a structured format (Markdown, JSON).  
- **LangChain & ChromaDB** handle **hybrid retrieval** (BM25 + vector embeddings).  
- Even when **multiple documents** are uploaded, **IntelliDocs finds the most relevant sections** dynamically.  

### **3️⃣ Answer Generation & Verification**  
- **Research Agent** generates an answer using retrieved content.  
- **Verification Agent** cross-checks the response against the source document.  
- If **verification fails**, a **self-correction loop** re-runs retrieval and research.  

### **4️⃣ Response Finalization**  
- **If the answer passes verification**, it is displayed to the user.  
- **If the question is out of scope**, IntelliDocs informs the user instead of hallucinating.  

🚀 **IntelliDocs is built for enterprise-grade document intelligence, research, and compliance workflows.**  

---

## 🖥️ Usage Guide  

1️⃣ **Upload one or more documents** (PDF, DOCX, TXT, Markdown).  

2️⃣ **Enter a question** related to the document.  

3️⃣ **Click "Submit"** – IntelliDocs retrieves, analyzes, and verifies the response.  

4️⃣ **Review the answer & verification report** for confidence.  

5️⃣ **If the question is out of scope**, IntelliDocs will inform you instead of fabricating an answer.  

---

## 📜 License  

This project is licensed under a Customed Non-Commercial License – check LICENSE for more details.
