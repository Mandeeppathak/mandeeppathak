<p align="center">
  <img src="./assets/mandeep-pathak-banner.svg" alt="Mandeep Pathak — Backend Software Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/mandeep-pathak-050501229/"><img src="./assets/icons/linkedin.svg" alt="Connect on LinkedIn" /></a>
  &nbsp;
  <a href="https://leetcode.com/u/themandeep_pathak/"><img src="./assets/icons/leetcode.svg" alt="Find me on LeetCode" /></a>
</p>

I'm a Backend Software Engineer at Capgemini, primarily building with Java, Spring Boot and REST APIs. I enjoy tracing a problem across service boundaries—designing event flows, data handling and integrations that stay clear as a system grows. I'm also exploring practical AI workflows and privacy-first applications.

## Featured work

### Fraud Detection Engine — flagship

**Problem:** Assess incoming transactions and route suspicious activity for review.

**Engineering:** A REST API records pending transactions, publishes events to Kafka, and scores five rule-based signals using Redis-backed velocity and user baselines. Decisions and fraud cases are stored in MySQL; flagged or blocked cases can raise WebSocket/STOMP dashboard alerts. Analyst feedback is processed asynchronously and adjusts rule weights.

**Stack:** Java 17 · Spring Boot · Apache Kafka · Redis · MySQL · JWT · WebSocket/STOMP · Docker Compose

[Repository](https://github.com/Mandeeppathak/fraud-engine)

### DocMind

**Problem:** Ask questions about uploaded PDF documents through an API.

**Engineering:** Extracts PDF text, stores overlapping chunks in MySQL, retrieves candidate chunks with keyword search, and sends document context to an LLM API to draft an answer. This is keyword-based retrieval, not vector search.

**Stack:** Java 17 · Spring Boot · PDFBox · MySQL · Spring Security/JWT · Gemini-compatible API

[Repository](https://github.com/Mandeeppathak/docmind13)

### Bills & Renewals

**Problem:** Keep track of household bills, renewal dates and document expiries without sending records to a server.

**Engineering:** A local-first Android app for reminders, document import and on-device OCR, with review steps before saving extracted details. Its source archive includes Java tests for reminder behavior and scan/OCR fixtures.

**Stack:** Java · Android SDK · Tesseract4Android · local storage · Android alarms/notifications

[Repository](https://github.com/Mandeeppathak/bills-and-renewals)

### GhostAPI

**Problem:** Organize personal data-exposure findings and prepare privacy-request drafts.

**Engineering:** A single-page browser tool with user-configured AI provider keys and local browser settings. AI-assisted prompts are sent to the provider selected by the user; it is not a server-side API.

**Stack:** HTML · CSS · JavaScript · browser localStorage · optional Anthropic, OpenAI, Gemini or Groq APIs

[Repository](https://github.com/Mandeeppathak/Ghost-API)

### Theater Seat Booking System — early prototype

**Problem addressed by the project brief:** Prevent conflicting seat reservations when multiple people book the same show.

**Current state:** The repository describes that goal, but its tracked JavaScript/JSX files are placeholders. Conflict handling and the rest of the booking flow are not implemented in the public source yet.

**Stack:** JavaScript/JSX file skeleton; no package manifest is currently present.

[Repository](https://github.com/Mandeeppathak/-Theater-Seat-Booking-System)

## Fraud Engine: transaction flow

```mermaid
flowchart LR
    Client[Transaction client] --> Ingest[Spring Boot REST API]
    Ingest --> Pending[(MySQL pending transaction)]
    Ingest --> Redis[(Redis velocity and baselines)]
    Ingest --> Raw[Kafka transactions.raw]
    Raw --> Scorer[Fraud scorer]
    Redis --> Scorer
    Weights[(MySQL rule weights)] --> Scorer
    History[(MySQL transaction history)] --> Scorer
    Scorer --> Scored[Kafka transactions.scored]
    Scored --> Decision[Spring Boot decision engine]
    Decision --> Results[(MySQL decisions and fraud cases)]
    Decision --> Alerts[WebSocket STOMP alerts]
    Alerts --> Dashboard[Analyst dashboard]
    Analyst[Analyst review] --> FeedbackAPI[REST feedback API]
    FeedbackAPI --> FeedbackTopic[Kafka feedback topic]
    FeedbackTopic --> Feedback[Feedback processor]
    Feedback --> Results
    Feedback --> Weights
```

## Technology toolkit

The compact brand icons below use static SVGs, with technology names retained as text.

### Programming Languages
<p>
  <img height="18" src="https://cdn.simpleicons.org/openjdk" alt="Java" /> Java &nbsp;
  <img height="18" src="https://cdn.simpleicons.org/javascript" alt="JavaScript" /> JavaScript &nbsp;
  <img height="18" src="https://cdn.simpleicons.org/python" alt="Python" /> Python
</p>

### Backend & Frameworks
<p>
  <img height="18" src="https://cdn.simpleicons.org/springboot" alt="Spring Boot" /> Spring Boot / Spring Security &nbsp;
  <img height="18" src="https://cdn.simpleicons.org/fastapi" alt="FastAPI" /> FastAPI &nbsp;
  <img height="18" src="https://cdn.simpleicons.org/flask" alt="Flask" /> Flask &nbsp;
  <img height="18" src="https://cdn.simpleicons.org/express" alt="Express" /> Express &nbsp; REST APIs
</p>

### Databases & Caching
<p>
  <img height="18" src="https://cdn.simpleicons.org/mysql" alt="MySQL" /> MySQL &nbsp;
  <img height="18" src="https://cdn.simpleicons.org/redis" alt="Redis" /> Redis &nbsp;
  <img height="18" src="https://cdn.simpleicons.org/sqlite" alt="SQLite" /> SQLite
</p>

### Messaging & Event Streaming
<p><img height="18" src="https://cdn.simpleicons.org/apachekafka" alt="Apache Kafka" /> Apache Kafka</p>

### DevOps & Tools
<p>
  <img height="18" src="https://cdn.simpleicons.org/docker" alt="Docker" /> Docker &nbsp;
  <img height="18" src="https://cdn.simpleicons.org/apachemaven" alt="Apache Maven" /> Maven &nbsp;
  <img height="18" src="https://cdn.simpleicons.org/gradle" alt="Gradle" /> Gradle &nbsp;
  <img height="18" src="https://cdn.simpleicons.org/git" alt="Git" /> Git
</p>

### AI & Emerging Technologies
Gemini and other LLM APIs · retrieval-augmented generation (RAG) · document OCR

## Connect

[LinkedIn](https://linkedin.com/in/mandeep-pathak-050501229/) · [LeetCode](https://leetcode.com/u/themandeep_pathak/)

I leave activity cards and vanity metrics out of this page; GitHub's built-in contribution graph is the reliable activity view.
