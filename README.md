# Ai-SystemDesign

My study notes for **System Design**, **Software Architecture** and **AI / Machine Learning**, kept in one place so I can come back and review.

مذاكرتي في السيستم ديزاين والـ AI — مترتبة بالترتيب اللي يتذاكر بيه.

**Videos & books to study from / مصادر المذاكرة:** [RESOURCES.md](RESOURCES.md) (Linear Algebra, Statistics, ML & Deep Learning)

---

## Study order / ترتيب المذاكرة

Each folder is numbered, and the files inside are numbered too. Start from `01` and go down.

### 1. System Design Basics — [`01-System-Design-Basics`](01-System-Design-Basics)

- [ ] [System Design Notes](01-System-Design-Basics/01-System-Design-Notes.pdf): what system design is, core concepts
- [ ] [System Design Book](01-System-Design-Basics/02-System-Design-Book.pdf): the longer reference
- [ ] [Software Architect Rules](01-System-Design-Basics/03-Software-Architect-Rules.pdf)
- [ ] [Stateless vs Stateful](01-System-Design-Basics/04-Stateless-vs-Stateful.pdf): JWT vs server sessions, sticky sessions vs Redis, the hybrid design, making Laravel stateless + interview Q&A, design scenario and quiz
- [ ] [Stateless vs Stateful: Q&A](01-System-Design-Basics/05-Stateless-vs-Stateful-QA.pdf): the seven interview questions with English answers and an Egyptian Arabic explanation of where the state lives and what happens if the server dies

### 2. Monolith & Microservices — [`02-Monolith-and-Microservices`](02-Monolith-and-Microservices)

- [ ] [Monolithic Architecture Notes](02-Monolith-and-Microservices/01-Monolithic-Architecture-Notes.pdf)
- [ ] [Monolithic Architecture Book](02-Monolith-and-Microservices/02-Monolithic-Architecture-Book.pdf)
- [ ] [Microservices Book](02-Monolith-and-Microservices/03-Microservices-Book.pdf)
- [ ] [Monolith → Microservices: Steps](02-Monolith-and-Microservices/04-Monolith-to-Microservices-Steps.pdf)
- [ ] [Monolith → Microservices: Notes](02-Monolith-and-Microservices/05-Monolith-to-Microservices-Notes.pdf)
- [ ] [Monolith → Microservices: Notes v2](02-Monolith-and-Microservices/06-Monolith-to-Microservices-Notes-v2.pdf)
- [ ] [Monolith → Microservices: Bilingual Guide (AR/EN)](02-Monolith-and-Microservices/07-Monolith-to-Microservices-Bilingual-Guide.pdf)
- [ ] [Event-Driven Architecture (EDA)](02-Monolith-and-Microservices/08-Event-Driven-Architecture-EDA.pdf): components, Pub/Sub vs Queue, Outbox, Idempotency, Retry + DLQ, Tracing, Eventual Consistency + interview Q&A and quiz
- [ ] [Serverless Architecture](02-Monolith-and-Microservices/09-Serverless-Architecture.pdf): what serverless is, Vapor vs Forge vs Laravel Cloud, Laravel + Lambda image processing (Pre-signed URL, S3, SQS) with code, IaC + interview Q&A and quiz
- [ ] [Kafka & Serverless Q&A](02-Monolith-and-Microservices/10-Kafka-and-Serverless-Interview-QA.pdf): nine questions with the answers explained in Arabic, plus the Lambda timeout correction

### 3. System Design Case Studies — [`03-System-Design-Case-Studies`](03-System-Design-Case-Studies)

- [ ] [Design a URL Shortener](03-System-Design-Case-Studies/01-URL-Shortener.pdf)
- [ ] [Design Instagram (AR/EN)](03-System-Design-Case-Studies/02-Design-Instagram-Bilingual.pdf)
- [ ] [Design Search Autocomplete (AR/EN)](03-System-Design-Case-Studies/03-Design-Search-Autocomplete-Bilingual.pdf)

### 4. AI & Machine Learning — [`04-AI-and-ML`](04-AI-and-ML)

- [ ] [Machine Learning Study Notes](04-AI-and-ML/01-Machine-Learning-Study-Notes.pdf)
- [ ] [AI / ML Study Notes](04-AI-and-ML/02-AI-ML-Study-Notes.pdf)
- [ ] [LLM Notes](04-AI-and-ML/03-LLM-Notes.pdf): comparisons and interview questions
- [ ] [Python AI & Queue Processing](04-AI-and-ML/04-Python-AI-Queue-Processing.pdf)
- [ ] [Python & AI Notes](04-AI-and-ML/05-Python-and-AI-Notes.pdf): why Python leads AI, queues & workers, GPU scaling, idempotency
- [ ] [Neural Networks & Training: Interview Prep](04-AI-and-ML/06-Neural-Networks-Training-Interview-Prep.pdf): full Q&A with answers (AR/EN)
- [ ] [Neural Networks & Training: Quick Review](04-AI-and-ML/07-Neural-Networks-Training-Quick-Review.pdf): short summary for revision before an interview
- [ ] [Perceptron: Core Concepts](04-AI-and-ML/08-Perceptron-Core-Concepts.pdf): weights, bias, net input, decision function, decision boundary + quiz

### 5. Mock Interviews — [`05-Mock-Interviews`](05-Mock-Interviews)

Voice mock interviews with the questions, my answers and the model answers, in Egyptian Arabic. Each one ends with the questions alone so I can be quizzed again.

- [ ] [Databases Interview — 18 Dec 2026 (PDF)](05-Mock-Interviews/01-Databases-Interview-2026-12-18.pdf) · [Markdown](05-Mock-Interviews/01-Databases-Interview-2026-12-18.md): 18 questions on SQL vs NoSQL, DB types, caching & Redis, indexes, locking, replication, denormalization, sharding, consistent hashing and Saga + concept explanations, the two article summaries, my evaluation and a glossary

---

## Adding new files / إضافة ملفات جديدة

1. Put the PDF in the right folder and give it the next number, e.g. `03-System-Design-Case-Studies/04-Design-Chat-App.pdf`.
2. Add a line for it in this README.
3. Push:

```bash
git add .
git commit -m "Add <topic> notes"
git push
```
