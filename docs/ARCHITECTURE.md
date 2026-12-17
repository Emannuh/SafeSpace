# SafeSpace Architecture Diagrams

Visual companion to [05-architecture.md](05-architecture.md), which explains the design reasoning, and [06-data-model.md](06-data-model.md) and [07-safety-and-privacy.md](07-safety-and-privacy.md). The rule behind every diagram here: **the AI model is never the source of legal truth.** It can only explain records that people have already verified.

---

## System overview

```mermaid
flowchart LR
    U["Young person<br/>mobile-first, no account"] --> FE

    subgraph FE["Next.js 16 frontend · Vercel"]
        P1["/ and /journeys<br/>rights by topic"]
        P2["/ask<br/>question form"]
        P3["/safety<br/>safety check"]
        P4["/support<br/>services directory"]
        QX["Quick Exit"]
    end

    FE -- "NEXT_PUBLIC_API_BASE_URL<br/>CORS: frontend origin only" --> API

    subgraph BE["Django 6 + DRF · Render / Railway"]
        API["/api/v1/"]
        SAFE["Safety layer<br/>RiskRule patterns"]
        RET["Retrieval<br/>VERIFIED + active only"]
        ANS["Answer service<br/>fixed pipeline"]
        AIP["AI provider<br/>only module that calls an LLM"]
        API --> SAFE
        API --> RET
        API --> ANS
        ANS --> SAFE
        ANS --> RET
        ANS --> AIP
    end

    RET --> DB[("PostgreSQL<br/>LegalSource, RightsRecord,<br/>ActionPath, SupportService, RiskRule")]
    SAFE --> DB
    AIP -. "optional, evidence only" .-> OAI["OpenAI API<br/>gpt-4o-mini by default"]
    REV["Human legal review"] -- "marks records VERIFIED" --> DB
```

## Ask pipeline

The order is fixed in `backend/core/services/answer_service.py`. The AI step can never run before safety and retrieval, and can never downgrade a safety classification.

```mermaid
flowchart TB
    Q["POST /api/v1/ask/"] --> V["1. Validate input"]
    V --> S{"2. Deterministic safety<br/>classification"}
    S -- "IMMEDIATE risk" --> SP["Safety pathway<br/>support services, no AI"]
    S -- "otherwise" --> T["3. Journey and topic<br/>keyword classification"]
    T --> R["4. Retrieve VERIFIED,<br/>active evidence"]
    R --> E{"5. Enough evidence?"}
    E -- "no" --> NO["Says it does not yet have<br/>enough verified information<br/>AI is not called"]
    E -- "yes" --> AI{"6. AI configured<br/>and reachable?"}
    AI -- "no" --> DET["Verified records shown directly"]
    AI -- "yes" --> EXP["Grounded explanation<br/>from supplied evidence only"]
    EXP --> OV["7. Output validation"]
    OV --> OUT["8. Structured response<br/>answer, sources with verified date,<br/>action steps, support services"]
    DET --> OUT
    SP --> OUT
    NO --> OUT
```

## Data provenance

```mermaid
flowchart LR
    J["Journey"] --> T["Topic"]
    LS["LegalSource<br/>legislation, policy,<br/>institutional guidance"] --> RR["RightsRecord<br/>plain-language right"]
    LS --> AP["ActionPath<br/>concrete next step"]
    T --> RR
    T --> AP
    AP --> SS["SupportService<br/>verified contact"]
    RR --> ST{"VERIFIED<br/>and active?"}
    AP --> ST
    ST -- "yes" --> API["Returned by the API<br/>with source and verified date"]
    ST -- "no" --> HID["Never returned"]
```

## Deployment

```mermaid
flowchart LR
    GH["GitHub repo"] --> VC["Vercel<br/>frontend build"]
    GH --> BK["Backend host<br/>Render demo, railway.json ready"]
    BK --> BUILD["pip install"]
    BUILD --> MIG["migrate"]
    MIG --> CS["collectstatic"]
    CS --> GU["gunicorn 2 workers"]
    GU --> HC["Health check<br/>/api/v1/health/"]
    BK --> PGS[("Managed PostgreSQL")]
```

No CI workflow is configured yet. Backend tests run with `python manage.py test` and frontend tests with Jest (`npm test`).
