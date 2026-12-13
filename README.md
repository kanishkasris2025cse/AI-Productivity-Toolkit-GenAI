# AI Productivity Toolkit & Prompt Engineering Evaluation

**Intern:** Kanishka Sri S  
**Module 02:** Prompt Engineering & AI Productivity  
**Google Colab Notebook:** https://colab.research.google.com/drive/1zM4DjQwxTmAHXDPaMkjoKeEy4Uh-DtvA?usp=sharing

---

## 1. Prompt Engineering Techniques Implemented
- **Zero-Shot Prompting:** Direct task instructions without prior examples.
- **Few-Shot Prompting:** Providing 2-3 input-output demonstrations to enforce strict output formatting and higher classification accuracy.
- **Role, Context & Constraints:** Assigning persona (Senior Technical Editor), background context, and hard word/format constraints.
- **Structured Outputs (JSON):** Extracting entities into deterministic JSON schemas for downstream API consumption.

---

## 2. Reusable AI Productivity Workflows (Prompt Templates)

### A. Executive Summarization Template
- **Role:** Senior Technical Analyst
- **Context:** Summarizing lengthy reports for leadership review.
- **Instruction:** Summarize the following text into 3 concise bullet points highlighting key metrics and action items.
- **Constraints:** Maximum 15 words per bullet. Use objective, professional language.
- **Input Text:** [INSERT TEXT]

### B. Professional Email Drafting Template
- **Role:** Software Engineering Intern
- **Context:** Sending a weekly project status update to a technical mentor.
- **Instruction:** Draft a polite, structured email covering completed milestones, blockers, and next week's plan.
- **Constraints:** Keep under 120 words. Include a clear subject line.
- **Details:** [INSERT MILESTONES]

### C. Resume Bullet Optimizer (STAR + ATS Format)
- **Role:** Technical Recruiter & ATS Specialist
- **Context:** Optimizing software engineering resume bullets for product-based tech roles.
- **Instruction:** Rewrite the raw project description using strong action verbs and quantifiable impact.
- **Constraints:** Single sentence, max 25 words, include tech stack keywords.
- **Raw Description:** [INSERT PROJECT DETAIL]

### D. Code Debugging & Research Assistant Template
- **Role:** Senior Python & Java Developer
- **Context:** Reviewing student code for edge-case bugs and time complexity.
- **Instruction:** Identify root causes of failure (empty inputs, ZeroDivisionError), provide corrected code, and state Big-O complexity.
- **Code Snippet:** [INSERT CODE]

---

## 3. Prompt Evaluation & Testing Report

| Test Case | Prompt Strategy | Model Tested | Output Quality | Observation |
| :--- | :--- | :--- | :--- | :--- |
| Sentiment Classification | Zero-Shot | google/flan-t5-base | Moderate | Occasionally outputs full sentences instead of single labels. |
| Sentiment Classification | Few-Shot (2 examples) | google/flan-t5-base | High | Strictly follows Positive / Negative / Neutral schema. |
| Technical Summarization | Role + Word Constraint | google/flan-t5-base | High | Concise, removes filler words, respects length bounds. |
| Edge-Case Debugging | Structured Instruction | google/flan-t5-base | High | Accurately flags empty-list division error and suggests guard check. |
