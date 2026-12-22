<img src="banner.svg" alt="Oluwatobi Akinola, AI engineer in Lagos. The model handles the language. Code keeps the rules." width="100%">

<p align="center">
  <a href="https://oluwatobi-akinola.vercel.app"><img src="https://img.shields.io/badge/Portfolio-0f1b2d?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/oluwatobi-akinola"><img src="https://img.shields.io/badge/LinkedIn-0f1b2d?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://oluwatobi-akinola.vercel.app/Oluwatobi-Akinola-CV.pdf"><img src="https://img.shields.io/badge/CV-0f1b2d?style=for-the-badge" alt="CV"></a>
  <a href="mailto:tobiakinola04@gmail.com"><img src="https://img.shields.io/badge/Email_me-f5b942?style=for-the-badge" alt="Email me"></a>
</p>

# Hi, I'm Tobi 👋

I build LLM agents and RAG systems for situations where a confident wrong answer costs someone something: a trader's money, a missed licence, a bad citation. So I let the model handle the language and keep the rules in code.

I recently finished an AI engineering internship at Qucoon and graduated as Best Graduating Student in AI, TeSA Cohort 6. **I'm looking for a remote AI engineer role.**

## What changed when I tested my work

<img src="results.svg" alt="Navigator: missed registrations fell from 12 of 60 to 1 of 60. Safe House Lock: accuracy on my own photos rose from 69.0% to 82.8%. UrbanCart: 67% of churners caught, against 0% for predicting nobody leaves." width="100%">

## Projects I'd show you first

<table>
<tr>
<td width="50%" valign="top">

### [Business Licensing Navigator](https://oluwatobi-akinola.vercel.app/projects/business-licensing-navigator)
Tells Nigerian entrepreneurs which registrations they need, in what order, with official sources, in English or Pidgin.

`Python` `Strands Agents` `Bedrock` `Neo4j`

</td>
<td width="50%" valign="top">

### [Agentic RAG assistant](https://oluwatobi-akinola.vercel.app/projects/agentic-rag-literature)
Finds computer science papers, reads them and answers with citations. If the evidence is thin, it searches again.

`Python` `FastAPI` `ChromaDB` `Gemini`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Safe House Lock](https://github.com/Thatguy-tobi/safe-house-lock)
A prototype door lock you open by spelling a word in American Sign Language. It asks again when it isn't sure.

`Python` `CNN` `ONNX` `Next.js`

</td>
<td width="50%" valign="top">

### [UrbanCart churn](https://github.com/Thatguy-tobi/Urbancart-churn-prediction)
Flags customers about to leave, when only 7.8% do and accuracy would have picked the worst model.

`Python` `scikit-learn` `pandas`

</td>
</tr>
</table>

### [Chowly](https://github.com/Thatguy-tobi/Chowly): try it live

A restaurant ordering app, from the menu to the kitchen to the bill. [Open the live app](https://chowly-red.vercel.app).

<p align="center">
  <img src="https://raw.githubusercontent.com/Thatguy-tobi/Chowly/main/docs/screenshots/03-menu.png" width="32%" alt="Chowly menu">
  <img src="https://raw.githubusercontent.com/Thatguy-tobi/Chowly/main/docs/screenshots/06-waiter-order.png" width="32%" alt="Chowly waiter view">
  <img src="https://raw.githubusercontent.com/Thatguy-tobi/Chowly/main/docs/screenshots/11-dashboard.png" width="32%" alt="Chowly dashboard">
</p>

## How the Navigator answers a question

```mermaid
flowchart LR
    Q[Question in English or Pidgin] --> A[Agent on Claude Haiku]
    A --> G[(Knowledge graph)]
    A --> S[(Official pages)]
    A --> F[(Checked fees)]
    G --> C{Do the amounts match?}
    S --> C
    F --> C
    C -->|Yes| R[Answer with sources]
    C -->|No| X[Sentence replaced]
    X --> R
```

## What I'm working on now

- **Emporo:** WhatsApp assistants that take orders and keep the books for small Nigerian businesses.
- **WhatsApp Property Listing Reader:** turns years of messy property group chats into structured listings.

The code for these two is private, but I'm happy to walk you through how they work.

## What I work with

<img src="https://skillicons.dev/icons?i=python,ts,fastapi,react,nextjs,postgres,sqlite,docker,aws,sklearn,pytorch,git" alt="Python, TypeScript, FastAPI, React, Next.js, PostgreSQL, SQLite, Docker, AWS, scikit-learn, PyTorch, Git">

Also: agents and tool calling, RAG, evaluation, guardrails and human approval steps. I hold the Google Cybersecurity Certificate and Cisco Ethical Hacker.

If you're hiring, or you just want to argue about whether something needs an agent at all, [email me](mailto:tobiakinola04@gmail.com).
