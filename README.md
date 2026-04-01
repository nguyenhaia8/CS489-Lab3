# Speaking App — Requirements & Domain Model

AI-assisted English speaking practice: JWT auth, Admin/User roles, topic/question management, OpenAI scoring

---

## 1.1 Functional requirements

- Register with username, email, and password; reject duplicate email.
- Sign in with email/password; issue JWT access and refresh tokens; refresh when the refresh token is still valid.
- Verify email availability before signup (client-side validation support).
- Authenticated users update **theme** (light/dark) and **language** (e.g. en/vi) on profile.
- Protect APIs with Bearer JWT except signup, signin, refresh, and verify-email.
- Enforce **Admin** vs **User**: only **Admin** creates/updates/deletes topics and questions.
- **Admin** and **User** list topics, list questions by topic, submit answers for AI evaluation, and view **own** answer history.
- AI returns **score** (0–100), **feedback**, and **sample answer**; each attempt is persisted.
- Frontend: lazy-loaded routes; guards on protected routes; learning flow (topic → question → input/speech → results); history; profile; **Manage** (CRUD) only for Admin; i18n and light/dark UI.

---

## 1.2 System analysis & design — Domain model

### Classes and main attributes

| Class | Attributes |
|-------|------------|
| **User** | username, email, password, role (Admin/User), refresh_token, expiresAt, theme, language, createdAt, updatedAt |
| **Topic** | name, description, createdAt, updatedAt |
| **Question** | topicId, question, createdAt, updatedAt |
| **Answer** | userId, topic (snapshot), question (snapshot), originalText, aiFeedBack, sampleAnswer, score, createdAt, updatedAt |

### Enumerations

- **Role:** Admin, User  
- **Theme:** light, dark  
- **Language:** en, vi  

### Relationships and roles

- **User** **1** — **\*** **Answer** — role: *owner* / *submits* (one user, many stored evaluations).  
- **Topic** **1** — **\*** **Question** — role: *categorizes* / *contains* (one topic, many questions).  
- **Question** ↔ **Answer:** no mandatory foreign key in the schema; **Answer** stores **topic** and **question** text snapshots for that attempt (wording at submit time; resilient to later edits in the bank).


