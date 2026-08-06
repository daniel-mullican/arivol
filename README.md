# arivol

**Multi-tenant consulting delivery platform.** Architecture case study. Source is private.

A platform for running consulting engagements end to end: an admin cockpit for the practice, a client portal for the customer, and a scoring engine that turns each client's own operational data into a prioritized list of things worth fixing.

Self-directed personal project, 2026. I designed the architecture, the data model, the security posture, and the integration contracts, and directed the implementation with AI tooling. This document is the reasoning, not the code.

---

## The problem

A consulting engagement touches three systems that all want to be the system of record. The CRM owns the relationship. The billing processor owns the money. The delivery platform owns the work. The default approach is to mirror all three into one database and reconcile on a schedule, which is how you end up with a support queue full of "the portal says paid, the invoice says open."

The build is organized around not having that queue.

---

## Architecture

```mermaid
flowchart LR
    subgraph Clients
        A["Admin cockpit"]
        P["Client portal"]
    end

    subgraph Platform["Next.js application"]
        API["API routes<br/>JWT verified per request"]
        SC["Scoring engine<br/>per-tenant signal schema"]
    end

    subgraph Sources["Systems of record"]
        DB[("Supabase Postgres<br/>owns delivery")]
        HS["HubSpot<br/>owns CRM"]
        ST["Stripe<br/>owns billing"]
    end

    BL[("Private blob storage<br/>deliverables")]

    A --> API
    P --> API
    API --> SC
    API --> DB
    API --> HS
    API --> ST
    API --> BL
    HS -. "signed webhooks" .-> API
    ST -. "signed webhooks" .-> API
```

**Federated, not mirrored.** Each object has exactly one owner. Supabase owns engagements, phases, deliverables, and requests. HubSpot owns contacts, companies, and deal stage. Stripe owns invoices and subscriptions. The platform joins them at read time through federation IDs rather than copying rows. Nothing can drift, because there is no second copy to drift from.

**Reads are joins, writes are routed.** A page that needs delivery state and payment state fetches from both owners and composes. A write goes to the owner of that object and nowhere else.

**Webhooks are signals, not sources.** Inbound HubSpot and Stripe webhooks are signature-verified and used to invalidate and refresh, not to populate a mirror table. A missed webhook degrades freshness. It cannot corrupt state.

---

## The scoring engine

The reusable asset in a consulting practice is the method, not the code written for any one client. So the scoring engine does not know about any client's schema.

Each tenant gets a signal schema that maps their arbitrary field names onto abstract signal slots. The engine scores the slots. Onboarding a new client is a mapping exercise, not an engineering project, and improvements to the scoring logic land for every client at once.

---

## Security posture

- **JWT verified server-side on every API route.** Client-side route guards exist for user experience only. Nothing is authorized in the browser.
- **Role resolution is server-side** (admin, client, none) and derived per request, not stored in a token the client can influence.
- **Row-level security with service-role writes gated explicitly** and commented where used, so an unreviewed change cannot quietly widen access.
- **Deliverables stream through a token-gated endpoint** rather than a public bucket URL. Storage is private and stays private.
- **Inbound webhook signatures verified** before the payload is read.
- **The CRM integration is scoped below its granted permissions.** A private app token can do more than this platform needs. The wrapper does not expose the difference.

---

## Trade-offs

See [DECISIONS.md](DECISIONS.md) for the decisions I made, what I gave up, and what would make me revisit each one.

---

## Stack

Next.js · TypeScript (strict) · Supabase (Postgres, Auth, RLS) · Vercel · Stripe · HubSpot v3 · Tailwind

---

*Personal project, built for learning. © 2026 Deni Mullican.*
