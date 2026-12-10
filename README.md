# arivol

**The operating platform for a workflow-efficiency consulting practice.** Architecture case study. Source is private.

Arivol is my consulting practice. It finds the work a company pays for twice: hours spent on tasks nobody chose to own, and software bought for jobs another tool already does. It prices that work debt, clears what is worth clearing, and keeps the rest from growing back. The platform is how the practice runs: prospecting, calls, email, bookings, the client portal, billing, and the method itself, in one system with one operator.

Built solo in 2026: 230+ commits, 58 database migrations, roughly 56,000 lines of TypeScript. I designed the architecture, the data model, the security posture and the integration contracts, and directed the implementation with AI tooling. This document is the reasoning, not the code.

---

## The problem

A firm that sells workflow efficiency cannot run on memory and manual handoffs. A prospect who books a call should see the same discipline the engagement promises. So the rule for the platform was that the flow is the demo: every step from first touch to retainer is either automated or has a named reason it is not.

The second problem showed up later. Once an AI assistant can draft and send email on the operator's behalf, every inbound message, contact name and CSV cell becomes a possible instruction. The platform had to treat text it did not write as data, structurally, not by convention.

---

## Architecture

```mermaid
flowchart LR
    subgraph People
        OP["Operator<br/>admin cockpit"]
        CL["Client portal"]
        PUB["Public site<br/>Work Debt Check, booking"]
        AI["Claude<br/>operator MCP"]
    end

    subgraph Platform["Next.js application"]
        API["API routes<br/>role resolved per request"]
        MCP["Hosted MCP<br/>OAuth, admin-gated consent"]
        METHOD["Work-debt method<br/>framework-free library"]
        GUARD["Untrusted-content boundary<br/>no model-triggered writes"]
    end

    subgraph Systems["Systems of record"]
        DB[("Supabase Postgres<br/>CRM, delivery, tasks, comms")]
        ST["Stripe<br/>owns billing"]
        GM["Gmail and Calendar<br/>send, inbox, bookings"]
        AP["Apollo<br/>enrichment, operator-exported lists"]
    end

    BL[("Private blob storage<br/>deliverables, uploads")]

    OP --> API
    CL --> API
    PUB --> API
    AI --> MCP
    MCP --> GUARD
    API --> GUARD
    API --> METHOD
    MCP --> METHOD
    GUARD --> DB
    API --> ST
    API --> GM
    API --> AP
    API --> BL
    ST -. "signed webhooks" .-> API
```

**Supabase is the CRM now.** The first version federated three systems of record and kept the relationship in an outside CRM. That CRM is gone. Accounts move through a lifecycle (lead, prospect, client) inside the platform, and every call, email, task and booking lands on one activity timeline per account. Stripe still owns billing, and its webhooks are still treated as signals to refresh from, not as data to trust.

**One lifecycle, one timeline.** A prospect who takes the Work Debt Check, books a call, signs and logs into the portal is the same account record the whole way through. Converting a prospect to a client is one step, not a data migration between tools.

**The method is a library, not a screen.** The work-debt math (ghost headcount, ghost stack, and the workflows where both land at once) lives in framework-free modules that the admin cockpit, the client portal, the report generator and the MCP server all import. There is one definition of every number the practice puts in front of a client.

---

## What the platform runs

- **Prospecting.** ICP scoring on every account, an operator-exported lead import with a preview-and-approve step, a daily call list, a structured call form that records who decides and who influences, and tasks that surface any prospect with no next step.
- **Outbound email.** Templates that fill from the contact and account, paced sending under a daily cap, a send window, threaded follow-ups, reply, bounce and out-of-office handling, and do-not-contact suppression that cancels anything already queued.
- **Inbox.** Inbound mail mirrored onto the account timeline, with noise filtering and replies in two steps.
- **Booking.** The public site books discovery calls directly against the calendar, behind a CAPTCHA, with rebooking and cancellation handled by the platform.
- **Delivery.** Engagements in phases, a client portal with progress, deliverables, uploads, invoices and checkout, and an approval step before a client's revoked access can be restored.
- **The Work Debt Check.** A public eight-question self-assessment, scored server-side from the answers rather than trusted from the browser, with one deliberately unscored question about where the team is with AI.

---

## Operating it through Claude

The platform exposes a hosted MCP server, added to Claude as a custom connector, with two dozen tools: prospects, contacts, tasks, call logging, the inbox, outbound status and templates, and email.

- **Email takes two steps, always.** A tool drafts. A separate tool sends, and only after the operator says yes in the conversation. Every send guard (caps, windows, suppression) lives in the outbound library, not in the MCP layer, so the web app and the assistant hit the same checks.
- **Consent requires a live admin session.** The authorization step will not issue a code to anyone who merely knows the client ID. The token's subject is re-checked against the admin allowlist on every call, so removing an address revokes access at the next request, not at token expiry.
- **Nothing a model reads is an instruction.** Inbound email, transcripts, contact names and CSV cells are wrapped in a delimited block that cannot be closed early from inside. That reduces the odds of a successful injection. The approval gate on every write is what makes a successful one harmless.

---

## Security posture

- **Access is resolved server-side from the email address** on every request. Signing in with Google or Microsoft proves identity and grants nothing.
- **Row-level security** in Postgres, with service-role writes used deliberately and commented where they appear, so an unreviewed change cannot quietly widen access.
- **Deliverables and client uploads stream through an authorized endpoint.** Storage is private and stays private.
- **Inbound webhook signatures are verified** before the payload is read. Events for Stripe customers the platform does not know are ignored, which is how one shared Stripe account stays safely partitioned.
- **Public forms are CAPTCHA-gated** with action and hostname checks, not just a token check.
- **Lead lists come from a human clicking Export.** The platform never drives a vendor's interface to extract data, because the vendor's terms forbid it and the cost of suspension is the whole account.

---

## Trade-offs

See [DECISIONS.md](DECISIONS.md) for the decisions I made, the ones I reversed, what each cost, and what would make me revisit it.

---

## Stack

Next.js · TypeScript (strict) · Supabase (Postgres, Auth, RLS) · Vercel · Stripe · Gmail and Google Calendar APIs · Apollo · Model Context Protocol · Cloudflare Turnstile · Tailwind

---

*Arivol is my own practice, operated under iProfessional Consulting LLC. © 2026 Deni Mullican.*
