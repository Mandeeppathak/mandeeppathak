<p align="center">
  <img src="./assets/mandeep-pathak-banner.svg" alt="Mandeep Pathak — Backend Software Engineer" width="100%" />
</p>

<p align="center">Backend Software Engineer at Capgemini, building Java and Spring Boot services. I care about clear APIs, distributed systems and practical AI applications that make real workflows more dependable.</p>

## Selected work

<h3><img src="./assets/icons/projects/fraud.svg" width="22" height="22" alt="" /> <a href="https://github.com/Mandeeppathak/fraud-engine">Fraud Detection Engine</a> <sup>FLAGSHIP</sup></h3>
<p>Scores transaction events with five rule-based signals, Redis-backed baselines, MySQL decisions and live analyst alerts.<br /><sub>Java 17 · Spring Boot · Kafka · Redis · MySQL · Docker Compose</sub></p>

<h3><img src="./assets/icons/projects/docmind.svg" width="22" height="22" alt="" /> <a href="https://github.com/Mandeeppathak/docmind13">DocMind</a></h3>
<p>Turns uploaded PDFs into searchable text chunks; keyword retrieval supplies document context for LLM-assisted Q&amp;A.<br /><sub>Java 17 · Spring Boot · PDFBox · MySQL · JWT · Gemini API</sub></p>

<h3><img src="./assets/icons/projects/bills.svg" width="22" height="22" alt="" /> <a href="https://github.com/Mandeeppathak/bills-and-renewals">Bills &amp; Renewals</a></h3>
<p>Local-first Android reminders for bills and renewals, with on-device document OCR and a review step before saving.<br /><sub>Java · Android · Tesseract4Android · local storage</sub></p>

<h3><img src="./assets/icons/projects/ghost.svg" width="22" height="22" alt="" /> <a href="https://github.com/Mandeeppathak/Ghost-API">GhostAPI</a></h3>
<p>Browser-based privacy workflow for exposure notes and AI-assisted request drafts; provider calls use your own key.<br /><sub>HTML · CSS · JavaScript · browser localStorage · LLM APIs</sub></p>

## Fraud Engine architecture

```mermaid
flowchart LR
    Tx[Transaction] --> API[Spring Boot REST API]
    API --> Pending[(MySQL pending)]
    API --> Velocity[(Redis velocity)]
    API --> Raw[Kafka transactions.raw]
    Raw --> Score[Fraud scorer]
    Velocity --> Score
    Rules[(MySQL rule weights)] --> Score
    History[(MySQL history)] --> Score
    Score --> Scored[Kafka transactions.scored]
    Scored --> Decide[Decision engine]
    Decide --> Store[(MySQL decisions and cases)]
    Decide --> Alerts[WebSocket alerts]
    Alerts --> Dashboard[Analyst dashboard]
```

<details>
  <summary>How the Fraud Engine works</summary>

  The REST API stores a pending transaction in MySQL, increments a short-window velocity counter in Redis, initializes a location baseline when needed, and publishes to <code>transactions.raw</code> using the user ID as the Kafka key.

  The scorer evaluates velocity, location, amount baseline, merchant category and recent IP history. Rule weights are read from MySQL; the risk score is capped at 100 and emitted to <code>transactions.scored</code>. The decision consumer updates the transaction and opens a fraud case for flagged or blocked results.

  Flagged and blocked decisions are broadcast to the analyst dashboard over WebSocket/STOMP. Analyst feedback is published to Kafka, then updates the transaction/case and adjusts weights for fired rules.
</details>

## Technology

### Languages
<p><img src="./assets/icons/technology/openjdk.svg" width="16" height="16" alt="" /> Java &nbsp; <img src="./assets/icons/technology/javascript.svg" width="16" height="16" alt="" /> JavaScript &nbsp; <img src="./assets/icons/technology/python.svg" width="16" height="16" alt="" /> Python</p>

### Backend
<p><img src="./assets/icons/technology/springboot.svg" width="16" height="16" alt="" /> Spring Boot / Spring Security &nbsp; <img src="./assets/icons/technology/fastapi.svg" width="16" height="16" alt="" /> FastAPI &nbsp; <img src="./assets/icons/technology/flask.svg" width="16" height="16" alt="" /> Flask &nbsp; <img src="./assets/icons/technology/express.svg" width="16" height="16" alt="" /> Express &nbsp; REST APIs · JWT</p>

### Databases and Messaging
<p><img src="./assets/icons/technology/mysql.svg" width="16" height="16" alt="" /> MySQL &nbsp; <img src="./assets/icons/technology/redis.svg" width="16" height="16" alt="" /> Redis &nbsp; <img src="./assets/icons/technology/sqlite.svg" width="16" height="16" alt="" /> SQLite &nbsp; <img src="./assets/icons/technology/apachekafka.svg" width="16" height="16" alt="" /> Apache Kafka</p>

### DevOps and Tools
<p><img src="./assets/icons/technology/docker.svg" width="16" height="16" alt="" /> Docker &nbsp; <img src="./assets/icons/technology/apachemaven.svg" width="16" height="16" alt="" /> Maven &nbsp; <img src="./assets/icons/technology/gradle.svg" width="16" height="16" alt="" /> Gradle &nbsp; <img src="./assets/icons/technology/git.svg" width="16" height="16" alt="" /> Git</p>

### AI and Automation
<p><img src="./assets/icons/technology/googlegemini.svg" width="16" height="16" alt="" /> Gemini API &nbsp; RAG · OCR · scheduled workflow automation</p>

## Connect

<p>
  <a href="https://linkedin.com/in/mandeep-pathak-050501229/"><img src="./assets/icons/linkedin.svg" alt="Connect on LinkedIn" /></a>
  &nbsp;
  <a href="https://leetcode.com/u/themandeep_pathak/"><img src="./assets/icons/leetcode.svg" alt="Find me on LeetCode" /></a>
</p>

GitHub's native contribution graph is the activity view; no third-party statistics or counters.
