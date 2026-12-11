# 🏥 Sunrise Multispeciality Hospital – 48-Hour AI Challenge

**📚 Course:** Prompt Engineering, AI & ML  
**🎓 Programme:** MBA Healthcare Management  
**🏫 Institution:** Chitkara Business School  
**👩‍💻 Author:** Shubhra Kumari  
**📍 Case Location:** Ludhiana, Punjab  
**📅 Project Date:** December 2026

---

## 📌 1. Project Overview

The Sunrise Multispeciality Hospital 48-Hour AI Challenge is an academic project that explores the practical applications, limitations and risks of Artificial Intelligence in healthcare management.

The project is based on a fictional 250-bed multispeciality hospital in Ludhiana. As a Management Trainee, the objective is to evaluate different AI tools, test their accuracy, identify errors and understand how AI can support hospital operations and management decisions.

The project focuses on four important hospital management challenges, including research verification, patient communication, complaint classification and financial feasibility analysis.

## 🎯 2. Project Objectives

- Understand the practical applications of AI in hospital management.
- Compare the performance of ChatGPT, Gemini and Claude.
- Learn zero-shot and few-shot prompting techniques.
- Apply the R-T-C-F-C prompt engineering framework.
- Identify incorrect or unsupported AI-generated information.
- Verify AI-generated financial calculations using Google Sheets and Excel.
- Evaluate the feasibility of a proposed dialysis unit.
- Understand the importance of human judgement in healthcare decisions.

## 🚀 3. Four AI Challenge Missions

### 🔍 Mission 1: The Trust Test – Comparing AI Tools

**Objective:** Evaluate the reliability of ChatGPT, Gemini and Claude by asking them to identify two published Indian studies on dialysis patient outcomes.

**Activities performed:**
- Asked all three AI tools the same research question.
- Compared their responses, authors, publication years and journals.
- Checked the references using Google Scholar and PubMed.
- Identified missing links, outdated references and verification issues.

**Key Findings:**
- Gemini provided the most complete and verifiable references in the recorded comparison.
- Claude was cautious about unverified information but included an outdated study.
- ChatGPT provided real studies but had citation-link and publication-year inconsistencies.

**Learning:** AI-generated research must always be verified through reliable academic sources.

### 📝 Mission 2: The Patient Letter – Zero-Shot Prompting

**Objective:** Prepare clear pre-surgery fasting instructions in English and Punjabi for Sunrise Hospital patients.

**Activities performed:**
- Tested a basic one-line prompt.
- Developed a structured prompt using R-T-C-F-C:
  - Role
  - Task
  - Context
  - Format
  - Constraints
- Compared the quality, clarity and safety of both outputs.

**Key Findings:**
- The basic prompt produced a lengthy and generic response of approximately 260 words.
- The improved structured prompt produced a bilingual handout under 165 words.
- The improved version clearly separated the 6-hour solid-food restriction from the 2-hour plain-water window.
- A translation consistency issue involving chewing gum was identified for further correction.

**Learning:** Clear instructions and appropriate constraints improve the quality of AI-generated patient communication.

### 📊 Mission 3: The Complaint Pile – Few-Shot Prompting

**Objective:** Classify 10 fictional patient complaints into five hospital management categories.

**Categories:**
1. Billing
2. Waiting Time
3. Staff Behaviour
4. Cleanliness
5. Clinical Care

**Activities performed:**
- Applied zero-shot prompting without examples.
- Applied few-shot prompting using three solved examples.
- Compared the classification accuracy of both approaches.

**Key Findings:**

| Prompting Method | Correct Classification |
|---|---:|
| Zero-Shot Prompting | 9/10 (90%) |
| Few-Shot Prompting | 10/10 (100%) |

The most challenging complaint involved a seven-hour cashless approval delay. The zero-shot model classified it as Waiting Time, whereas the correct category was Billing. Few-shot examples helped the AI classify it correctly.

**Learning:** Providing examples helps AI understand hospital-specific classification rules and improves consistency.

### 💰 Mission 4: The Dialysis Decision – Financial Feasibility Analysis

**Objective:** Evaluate whether Sunrise Hospital should establish a 10-machine dialysis unit.

**Financial assumptions:**
- Number of machines: 10
- Sessions per machine per day: 3
- Working days per month: 26
- Average bill per session: ₹2,500
- Variable cost: 45% of revenue
- Monthly fixed cost: ₹6,00,000
- Total setup cost: ₹1.50 crore

**Financial Comparison:**

| Financial Metric | 70% Occupancy | 55% Occupancy |
|---|---:|---:|
| Monthly Sessions | 546 | 429 |
| Monthly Revenue | ₹13,65,000 | ₹10,72,500 |
| Variable Cost | ₹6,14,250 | ₹4,82,625 |
| Fixed Cost | ₹6,00,000 | ₹6,00,000 |
| Net Profit/Loss | ₹1,50,750 | -₹10,125 |

**Important Findings:**
- Break-even requires approximately 437 sessions per month.
- Break-even occupancy is approximately 55.94%.
- Verified capital investment payback at 70% occupancy is approximately 99.50 months (8.29 years).
- At 55% occupancy, the hospital experiences a monthly loss of ₹10,125.
- A PM-JAY package rate of ₹1,500 with a variable cost of ₹1,125 leaves only ₹375 contribution per session.

**AI Errors Identified:**
- ChatGPT made a 10-times payback calculation error, reporting 995.02 months instead of 99.50 months.
- ChatGPT incorrectly calculated the contribution at a ₹1,500 package rate as ₹825 instead of ₹375.

**Final Management Recommendation: GO WITH CONDITIONS**

The hospital should not immediately install all 10 machines without confirming sufficient patient volume. It should first explore Punjab SHA PM-JAY package viability, corporate and TPA tie-ups, and the possibility of starting with 6–8 machines.

**Learning:** Financial decisions in healthcare must be based on verified calculations, realistic occupancy assumptions and local market conditions.

## 🛠️ 4. Tools and Technologies Used

- **ChatGPT:** Prompt testing, analysis and comparison.
- **Google Gemini:** AI response comparison and financial calculations.
- **Claude:** Research verification comparison.
- **Google Scholar:** Academic research verification.
- **PubMed:** Medical literature verification.
- **Google Sheets / Microsoft Excel:** Financial calculations and audit.
- **GitHub:** Project documentation and file management.

## 📂 5. Project Repository Structure

| File Name | Description |
|---|---|
| README.md | Project overview and documentation |
| AI_Diary_Sunrise_Hospital.xlsx | AI prompt diary, responses, errors and scores |
| Note_to_Dr_Kavita_Bedi.docx | One-page evidence-based briefing note to the CEO |
| LICENSE | Repository license information |

## 💡 6. Key Learning Outcomes

Through this project, the following concepts were understood:

- AI can support hospital operations and administrative decision-making.
- Prompt engineering improves the quality and relevance of AI responses.
- Few-shot prompting can improve classification accuracy.
- AI-generated medical research and references require independent verification.
- Financial calculations must be cross-checked before making investment decisions.
- Healthcare AI requires human supervision, accuracy and accountability.

## ⚠️ 7. Disclaimer

Sunrise Multispeciality Hospital and all individuals described in this case study are fictional. All financial assumptions and patient complaints are created for academic purposes.

This project is intended for educational purposes and does not constitute clinical, financial or investment advice. AI-generated information must be independently verified before real-world healthcare use.

---

**👩‍💻 Created by Shubhra Kumari**  
MBA Healthcare Management  
Chitkara Business School

**🏥 Project:** 48-Hour AI Challenge – Sunrise Multispeciality Hospital
