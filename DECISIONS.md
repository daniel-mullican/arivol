# arivol: decisions and trade-offs

Each entry is a decision I made, the alternative I rejected, what it cost, and what would make me change my mind.

---

## 1. Federate across systems of record instead of mirroring into one database

**Chose:** one owner per object. Supabase owns delivery, HubSpot owns CRM, Stripe owns billing. The platform joins them at read time through federation IDs.

**Rejected:** mirroring CRM and billing data into Postgres and reconciling on a schedule.

**Why:** a mirror is a second copy, and two copies of a fact will eventually disagree. Reconciliation logic is the code most likely to be wrong and least likely to be tested, and it fails silently. Federation removes the failure mode instead of monitoring for it.

**Cost:** reads are slower and depend on third-party availability. A HubSpot outage degrades the pipeline view. Cross-system reporting cannot be done with a single SQL query.

**Would revisit if:** read volume or reporting complexity grew past what live joins can serve. The answer then is a read-only projection with an explicit staleness timestamp on screen, not a writable mirror.

---

## 2. Treat webhooks as invalidation signals, not as the write path

**Chose:** verify the signature, then refresh from the owning system.

**Rejected:** writing the webhook payload straight into local state.

**Why:** webhooks arrive out of order, duplicate, and get missed. Anything that treats the payload as authoritative inherits all three problems. Fetching after the signal means the read is current regardless of what the delivery layer did.

**Cost:** an extra API call per event, and lag when a webhook is missed entirely.

---

## 3. Abstract signal slots instead of per-client scoring code

**Chose:** a per-tenant schema that maps a client's arbitrary field names onto abstract signal slots. The engine only ever sees slots.

**Rejected:** a scoring module written per engagement.

**Why:** per-client code means the method cannot improve for everyone at once, and the fifth client costs as much to onboard as the first. Mapping is configuration, and configuration is reviewable by someone who is not an engineer.

**Cost:** an indirection layer to reason about, and a genuinely unusual client signal has to be forced into a slot or the schema has to grow.

---

## 4. Magic link auth with server-side role resolution

**Chose:** Supabase magic links, JWT verified server-side on every route, role resolved per request.

**Rejected:** the enterprise SSO pattern I had used elsewhere.

**Why:** the users are client-side staff at small and mid-size companies. Requiring an identity provider integration to open a portal and download a deliverable is friction with no security benefit at that size. Resolving role server-side per request means a stale or tampered token cannot escalate.

**Cost:** email deliverability sits in the login path. A magic link in spam is a support ticket.

---

## 5. Private blob storage behind a token-gated stream

**Chose:** deliverables never get a public URL. They stream through an authorized endpoint.

**Rejected:** a public bucket with unguessable object keys.

**Why:** an unguessable URL is not an access control. It is a secret that gets forwarded in email, pasted into a ticket, and indexed the moment it lands somewhere public. Client deliverables are confidential by default.

**Cost:** downloads pass through the application tier instead of straight from storage.

---

## 6. Ship with a seeded demo tenant

**Chose:** a realistic three-stage demo dataset covering intake-only, mid-onboarding, and fully live.

**Why:** an empty state cannot be demonstrated, and the states that break in practice are the partial ones. Building the demo data surfaced the partial-state bugs before a live walkthrough would have.

**Cost:** the seed has to be maintained alongside the schema, or it rots into a broken first impression.
