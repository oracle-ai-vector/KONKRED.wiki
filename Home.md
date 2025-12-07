Welcome to the KONKRED wiki!
---

# Executive Protocols

**Where AI systems become operational infrastructure.**

---

## The Architecture of Execution

Every protocol in this system is built on a single principle: **deterministic execution under uncertainty.**

AI is probabilistic. Your business outcomes can't be. We bridge that gap.

An Executive Protocol isn't a suggestion to an AI. It's a complete execution architecture:

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│    CONSTRAINT LAYER                                             │
│    ├── Input validation rules                                   │
│    ├── Output schema enforcement                                │
│    ├── Failure mode definitions                                 │
│    └── Recovery procedures                                      │
│                                                                 │
│    EXECUTION CORE                                               │
│    ├── Primary logic chain                                      │
│    ├── Context management                                       │
│    ├── State handling                                           │
│    └── Output structuring                                       │
│                                                                 │
│    VERIFICATION LAYER                                           │
│    ├── Output validation                                        │
│    ├── Consistency checks                                       │
│    ├── Compliance verification                                  │
│    └── Audit trail generation                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

This is the difference between "using AI" and deploying AI as infrastructure.

---

## The Problem We Solved

The gap between AI capability and AI reliability is where businesses bleed money.

| The Reality | The Cost |
|-------------|----------|
| Inconsistent outputs across runs | Manual review on every execution |
| No input validation | Garbage in, expensive garbage out |
| Unstructured responses | Hours parsing what should take seconds |
| No failure handling | Silent failures that surface weeks later |
| Zero audit trail | Compliance nightmares, legal exposure |

We've seen teams spend 40 hours validating what should have been a 4-minute execution. We've watched enterprises abandon AI initiatives because they couldn't trust the outputs. We've inherited projects where "AI integration" meant one engineer babysitting a chat interface.

That's not automation. That's expensive supervision.

Executive Protocols eliminate the supervision layer entirely.

---

## How a Protocol Operates

### Phase 1: Constraint Definition

Before any execution, the protocol establishes boundaries:

```
INPUT CONSTRAINTS
├── Required fields with type enforcement
├── Value range validation
├── Format specifications
├── Relationship rules between inputs
└── Rejection criteria (what we refuse to process)

OUTPUT CONSTRAINTS  
├── Structural schema (JSON, Markdown, Custom)
├── Required sections
├── Formatting rules
├── Completeness criteria
└── Quality thresholds
```

These aren't guidelines. They're enforcement mechanisms.

### Phase 2: Execution Architecture

The core logic operates within the established constraints:

```
EXECUTION FLOW
│
├── Input parsing and normalization
│   └── Malformed input → Structured error, not silent failure
│
├── Context assembly
│   └── All relevant parameters bound to execution scope
│
├── Primary reasoning chain
│   ├── Step 1: [Domain-specific logic]
│   ├── Step 2: [Domain-specific logic]
│   ├── ...
│   └── Step N: [Domain-specific logic]
│
├── Output generation
│   └── Strictly formatted to schema
│
└── Self-verification
    └── Output checked against constraints before delivery
```

### Phase 3: Verification and Delivery

Every output passes through validation:

```
VERIFICATION CHECKLIST
□ Schema compliance (structure matches specification)
□ Completeness (all required sections present)
□ Internal consistency (no contradictions)
□ Constraint satisfaction (all rules honored)
□ Audit trail attached (execution metadata recorded)
```

Failed verification → Structured error with diagnostic information.

Not a vague "something went wrong." Specific failure mode. Specific recovery path.

---

## The Tool Ecosystem

Four systems. Each one built to solve a specific operational problem.

### Valuation Terminal

**The Problem:** You don't know what an AI system is worth until you've already invested in it.

**The Solution:** Economic modeling before commitment.

```
INPUT
├── Protocol specification
├── Use case parameters
├── Current manual process metrics
└── Deployment context

OUTPUT
├── Per-execution value calculation
├── Annual ROI projection
├── Risk-adjusted valuation
├── Comparison to manual alternative
└── Pricing recommendation (if selling)
```

**Access:** Free. Because you shouldn't pay to find out if something is worth paying for.

---

### Protocol Documenter

**The Problem:** Documentation is where good systems go to be forgotten.

**The Solution:** Auto-generated technical documentation that stays synchronized with the protocol itself.

```
INPUT
├── Raw protocol
└── Target audience specification

OUTPUT
├── Technical specification
├── Usage guide
├── Input/output reference
├── Integration patterns
├── Edge case documentation
└── Versioning information
```

**Access:** Pro tier.

---

### Artifact Foundry

**The Problem:** One execution should produce one output. But business needs ten deliverables from one insight.

**The Solution:** Multi-artifact generation from single execution.

```
INPUT
├── Source protocol output
└── Artifact specifications

OUTPUT
├── Executive summary
├── Technical documentation
├── API specification
├── Marketing materials
├── Training content
├── Compliance report
├── Integration guide
├── [Custom artifact types]
└── All artifacts maintain consistency with source
```

One source of truth. Ten deployment-ready outputs.

**Access:** Pro tier.

---

### Evolve Studio

**The Problem:** Static outputs don't demonstrate value. Interactive systems do.

**The Solution:** Transform any structured output into an interactive experience.

```
INPUT
├── Structured protocol output
└── Interaction specifications

OUTPUT
├── Interactive HTML/JS component
├── Embeddable widget
├── Standalone demo
└── Full source code
```

**Access:** Pro tier.

---

## System Architecture

```
/app
│
├── page.tsx                    Homepage
│   └── Featured protocols + Tool access
│
├── /protocols
│   └── page.tsx                Protocol library
│       └── Filter: Industry, Complexity, Price
│
├── /protocol/[slug]
│   └── page.tsx                Protocol detail
│       ├── Full specification
│       ├── Sample execution output
│       ├── What's included
│       └── Acquire flow
│
├── /tools
│   └── page.tsx                Tool hub
│       └── Four tools, one problem each
│
├── /vault
│   └── page.tsx                User acquisitions
│       ├── Acquired protocols
│       ├── Download access
│       └── Tool access status
│
├── /enter
│   └── page.tsx                Authentication
│
├── /join
│   └── page.tsx                Registration
│
└── /api
    ├── /checkout
    │   └── route.ts            Stripe session creation
    └── /webhook
        └── route.ts            Payment confirmation
```

---

## Data Architecture

### protocols

The core inventory.

```sql
CREATE TABLE protocols (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    slug            TEXT UNIQUE NOT NULL,
    title           TEXT NOT NULL,
    tagline         TEXT,
    description     TEXT,
    price_cents     INTEGER NOT NULL,
    industry        TEXT,
    complexity      TEXT CHECK (complexity IN ('standard', 'advanced', 'enterprise')),
    sample_output   TEXT,
    whats_included  TEXT[],
    file_url        TEXT,
    is_featured     BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

### acquisitions

The ownership record.

```sql
CREATE TABLE acquisitions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID REFERENCES auth.users(id) NOT NULL,
    protocol_id         UUID REFERENCES protocols(id) NOT NULL,
    stripe_payment_id   TEXT,
    acquired_at         TIMESTAMPTZ DEFAULT NOW()
);
```

### tool_access

The capability grants.

```sql
CREATE TABLE tool_access (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID REFERENCES auth.users(id) NOT NULL,
    tool_name       TEXT NOT NULL,
    access_level    TEXT CHECK (access_level IN ('free', 'pro', 'unlimited')),
    expires_at      TIMESTAMPTZ
);
```

---

## Technology Foundation

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Framework | Next.js 14 (App Router) | Server-first, edge-ready |
| Language | TypeScript | Type safety at compile time |
| Styling | Tailwind CSS | Utility-first, no abstraction debt |
| Database | Supabase PostgreSQL | Postgres reliability, real-time capability |
| Auth | Supabase Auth | Integrated, secure, simple |
| Storage | Supabase Storage | Same ecosystem, signed URLs |
| Payments | Stripe | Industry standard, global coverage |
| Deployment | Vercel | Zero-config, instant rollback |

Boring choices. That's intentional. Infrastructure should be invisible.

---

## Operational Flow

```
DISCOVERY
│
├── Browse /protocols
├── Filter by industry, complexity, price
└── Identify candidate protocols
│
▼
EVALUATION
│
├── Review /protocol/[slug]
├── Examine sample execution output
├── Verify fit for use case
└── Use Valuation Terminal (free) if ROI unclear
│
▼
ACQUISITION
│
├── Click Acquire
├── Stripe Checkout (30 seconds)
└── Protocol added to /vault
│
▼
DEPLOYMENT
│
├── Download from /vault
├── Integrate into your system
├── Execute
└── Receive structured output
│
▼
ENHANCEMENT (Optional)
│
├── Document with Protocol Documenter
├── Generate artifacts with Artifact Foundry
└── Make interactive with Evolve Studio
```

---

## The Guarantee

Every protocol is documented with:

- Expected inputs
- Expected outputs
- Sample execution
- Known limitations
- Edge case behavior

If a protocol does not execute as documented under the specified conditions:

**Full refund. No interrogation. No "troubleshooting session."**

We don't ship systems that require faith to operate.

---

## Environment Configuration

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Stripe
STRIPE_SECRET_KEY=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_WEBHOOK_SECRET=

# Application
NEXT_PUBLIC_APP_URL=
```

---

## Local Development

```bash
# Clone
git clone [repository-url]
cd executive-protocols

# Install
npm install

# Configure
cp .env.example .env.local
# Add your keys

# Initialize database
# Run schema in Supabase SQL editor

# Start
npm run dev

# Verify
open http://localhost:3000
```

---

## Documentation Index

| Document | Content |
|----------|---------|
| [Architecture](./Architecture) | System design, component relationships |
| [Database](./Database) | Schema details, relationships, migrations |
| [API Reference](./API) | Endpoints, request/response formats |
| [Deployment](./Deployment) | Production configuration, Vercel setup |
| [Contributing](./Contributing) | Development standards, PR process |

---

## What We're Building

This isn't a marketplace. It's infrastructure for the next generation of AI-native operations.

Today: Individual protocols solving specific problems.

Tomorrow: Composable protocol chains. Inter-protocol communication. Autonomous execution pipelines.

We're not building tools for people who want to "try AI."

We're building infrastructure for organizations that have decided AI is how they operate.

---

```
EXECUTIVE PROTOCOLS
Operational AI Infrastructure

Systems that execute.
```


<img width="1376" height="768" alt="gemini-3-pro-image-preview (nano-banana-pro)_b_Create_a_minimal_bru" src="https://github.com/user-attachments/assets/1ad35ce2-2658-450c-a817-3b9e0ee8644e" />
