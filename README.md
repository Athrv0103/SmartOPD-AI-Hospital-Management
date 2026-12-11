# 🏥 SmartOPD AI
### AI-Powered OPD Management & Patient Assistance Prototype

<p align="center">
  <b>Smarter OPD Operations • Live Queue Monitoring • AI-Powered Assistance</b>
</p>

---

## 📌 Project Overview

**SmartOPD AI** is an AI-assisted Outpatient Department (OPD) management prototype designed to demonstrate how Artificial Intelligence can support hospital front-desk operations, patient assistance and operational decision-making.

The application combines a live OPD token-tracking interface, department queue monitoring, administrative analytics and an integrated multilingual AI chatbot.

Built as an academic prototype using synthetic hospital data, SmartOPD AI demonstrates how hospital staff and patients can access operational information through a unified digital interface.

## 🎯 Project Objectives

- Improve visibility of OPD token status and estimated waiting times.
- Demonstrate AI-powered assistance for common non-clinical patient queries.
- Support receptionists with access to token and department queue information.
- Provide administrators with an operational analytics interface.
- Demonstrate multilingual interaction in English, Hindi and Hinglish.
- Apply privacy and safety guardrails to AI-generated responses.

---

## ✨ Key Features

### 1. 👨‍⚕️ Patient Assistant

A patient-facing interface designed to provide access to basic OPD information.

**Features include:**
- Live token status and waiting-time display.
- Active token identification.
- Patients-ahead information.
- Department and room details.
- Quick-access options for OPD timings and assistance.
- Integrated SmartOPD AI chatbot.

### 2. 🏥 Receptionist Desk

A dedicated interface for demonstrating OPD front-desk workflow support.

It is designed to help reception staff access token-related information and monitor patient queue activity.

### 3. 📊 Admin Analytics

An administrative view for monitoring OPD operational information.

The module demonstrates how hospital management can use consolidated operational data to understand department-level workload and patient-flow patterns.

### 4. 🗂️ Dataset & Guardrails

A dedicated section for the synthetic dataset and AI safety controls.

It demonstrates the importance of:
- Using synthetic data for academic testing.
- Restricting access to sensitive personal identifiers.
- Applying non-clinical response boundaries.
- Using verified hospital information for operational answers.

### 5. 🤖 Integrated SmartOPD AI Chatbot

A site-wide AI assistant available across the application's major sections.

**Key capabilities:**
- Multi-turn conversational interaction.
- Context-aware responses based on the active application section.
- Automatic token ID detection, such as `MED-104`.
- Conversation memory during the interaction.
- English, Hindi and Hinglish language options.
- Quick prompts for checking token waiting time, OPD timings and Hindi assistance.

**Example queries:**
- "Check MED-104 wait time."
- "What are the OPD timings?"
- "Hindi mein help karo."
- "Which department has a longer queue?"

### 6. ⏱️ Live Token & Queue Monitoring

The application demonstrates token-based OPD queue tracking.

Example token records displayed in the demo:

| Token ID | Department |
|---|---|
| MED-102 | General Medicine |
| MED-103 | General Medicine |
| MED-104 | General Medicine |
| MED-105 | General Medicine |
| ORT-102 | Orthopaedics |

The interface displays token status, patients ahead, current serving token and department information.

---

## 🛡️ AI Safety, Privacy & Guardrails

SmartOPD AI follows a non-clinical, safety-focused approach.

- **No medical advice:** The chatbot does not provide diagnosis, prescriptions or treatment recommendations.
- **Personal data protection:** Phone-number and Aadhaar-like personal identifier patterns are blocked before reaching the AI.
- **Clinical query restrictions:** Symptom and medicine-related queries are restricted.
- **Server-side API handling:** Gemini API requests are routed through a backend Express endpoint, keeping API credentials on the server rather than exposing them in the frontend.
- **Verified information:** Responses are grounded in available hospital SOPs, live queue information and computed KPI figures.
- **Human oversight:** The prototype is intended to support hospital operations, not replace healthcare professionals.

> ⚠️ **Important Disclaimer:** SmartOPD AI is an academic prototype developed using synthetic data for educational and demonstration purposes. It is not a validated medical device and must not be used for clinical diagnosis, medical triage, patient-care decisions or real-world hospital deployment.

---

## ⚙️ Technology Stack

| Technology | Purpose |
|---|---|
| Google Gemini API | AI-powered chatbot responses |
| Express.js | Backend API routing |
| JavaScript | Application and chatbot functionality |
| Synthetic Hospital Dataset | Simulated OPD and token information |
| Google AI Studio | AI application development and prototyping |

---

## 🏗️ Application Architecture

```text
             SMARTOPD AI APPLICATION
                       |
        +--------------+--------------+
        |              |              |
   Patient         Receptionist    Admin
  Assistant          Desk         Analytics
        |              |              |
        +--------------+--------------+
                       |
              Integrated AI Chatbot
                       |
              Backend Express Route
                       |
                Gemini API
                       |
          Context-Aware AI Responses
                       |
          Safety & Privacy Guardrails
```

The chatbot uses a server-side backend route for Gemini API communication. It receives the relevant application context and uses available operational information to generate non-clinical responses.

---

## 🖥️ Application Modules

| Module | Main Purpose |
|---|---|
| Patient Assistant | Patient-facing token and OPD assistance |
| Receptionist Desk | Front-desk operational support |
| Admin Analytics | Hospital operational monitoring |
| Dataset & Guardrails | Synthetic data and AI safety controls |
| SmartOPD AI Chatbot | Multilingual, multi-turn non-clinical assistance |

---

## 🚀 How to Explore the Demo

1. Open the SmartOPD AI application.
2. Navigate through Patient Assistant, Receptionist Desk and Admin Analytics.
3. Explore the live token status and queue information.
4. Open the integrated chatbot.
5. Try the suggested questions or enter a token ID such as `MED-104`.
6. Switch between English, Hindi and Hinglish.
7. Explore the Dataset & Guardrails section to understand the safety approach.

🔗 **Live Demo:** [Open SmartOPD AI on Google AI Studio](https://ai.studio/apps/92db7272-ab04-4642-98f8-863fed3db40c)

---

## 📈 Expected Impact

SmartOPD AI demonstrates the potential of AI-assisted digital tools to:

- Improve access to routine OPD information.
- Make token and queue information easier to understand.
- Reduce repetitive non-clinical front-desk queries.
- Improve operational visibility for hospital administrators.
- Encourage responsible adoption of AI in healthcare management.

These are intended benefits of the prototype and have not been established through a real-world hospital deployment study.

---

## ⚠️ Limitations

- The application uses synthetic demonstration data.
- Token status and queue information represent a simulated environment.
- AI responses depend on the available context and configured hospital information.
- The prototype has not been validated for real hospital operations.
- It does not replace hospital information systems or professional clinical judgement.

---

## 🎓 Academic Project

**Project Name:** SmartOPD AI  
**Programme:** MBA – Healthcare Management  
**Institution:** Chitkara Business School, Chitkara University  
**Domain:** Healthcare Management | Artificial Intelligence | OPD Operations  
**Development Platform:** Google AI Studio  

---

## 💡 Conclusion

SmartOPD AI demonstrates how Artificial Intelligence can be integrated into outpatient department workflows through patient assistance, token tracking, receptionist support and administrative analytics.

The project highlights the role of AI in improving access to operational information while maintaining privacy, safety and human oversight.

**Building smarter OPD workflows through responsible AI.** 🚀
