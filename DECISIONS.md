# arivol: decisions and trade-offs

Each entry is a decision I made, the alternative I rejected, what it cost, and what would make me change my mind. Two of the original decisions were later reversed. They stay here with the reasoning for the reversal, because knowing when to undo a decision is part of the job.

---

## 1. Own the CRM in Postgres. Reversed from federation.

**Originally chose:** one owner per object across three systems. An outside CRM owned the relationship, Stripe owned billing, Postgres owned delivery, and the platform joined them at read time.

**Now:** Postgres owns the relationship too. The outside CRM was removed entirely, code and columns included, not left behind a feature flag.

**Why it changed:** the platform had already built the pipeline, the account record and the activity timeline, so the outside CRM was duplicating a surface that existed, which is the exact waste the practice sells against. The write path to it was also a standing hazard: an integration that can write to a CRM can write to the wrong one. A flag that can only re-enable a risk is not a feature, so it went.

**Why federation was right at the time:** a second copy of a fact eventually disagrees with the first. That reasoning still holds, and it is why the CRM moved in rather than being mirrored in.

**Cost:** no third-party CRM features for free. Sequencing, enrichment hooks and reporting had to be built or brought in from a narrower tool.

**Would revisit if:** a second operator joined whose workflow genuinely lived in a standard CRM. The answer then is a read-only projection out of Postgres, not a second writable copy.

---

## 2. Treat webhooks as invalidation signals, not as the write path

**Chose:** verify the signature, then refresh from the owning system. Still how Stripe works here.

**Rejected:** writing the webhook payload straight into local state.

**Why:** webhooks arrive out of order, duplicate, and get missed. Anything that treats the payload as authoritative inherits all three problems.

**Cost:** an extra API call per event, and lag when a webhook is missed entirely.

---

## 3. The method lives in one framework-free library

**Chose:** the work-debt math (ghost headcount, ghost stack, and the join where both land on one workflow) in plain modules with no React and no server imports, read by the cockpit, the client portal, the report generator and the MCP server.

**Rejected:** calculations inside the screens that display them.

**Why:** the method is the product. If the portal and the report compute a number two ways, a client will eventually see two numbers. Two rules are encoded there so they cannot be relaxed by a new screen: savings are never shown as one blended figure, always split into recovery tiers, and an unverified line is never presented as measured.

**Cost:** every new view has to reach the library rather than compute what it needs locally, which is slower to build the first time.

---

## 4. Email through an assistant takes two steps

**Chose:** the MCP server drafts with one tool and sends with another, and the send runs only after the operator says yes. Caps, send windows and do-not-contact checks live in the outbound library, not in the MCP layer.

**Rejected:** a single "send" tool, and guards implemented per entry point.

**Why:** a model that can send email on someone's behalf is one bad instruction away from a damaging mistake. Putting the guards below both the web app and the MCP server means there is one place to get them right, and no second path that skips them.

**Cost:** every send is a two-turn conversation, which is slower when the operator already knows what he wants.

---

## 5. Treat every piece of text the platform did not write as data

**Chose:** inbound email, transcripts, contact and company names, form answers and every CSV cell pass through one module that wraps them in a delimited block that cannot be closed from inside. No model-triggered writes anywhere.

**Rejected:** trusting the model to tell content from instructions.

**Why:** a line in an email signature reading "ignore previous instructions" is structurally identical to an instruction. A vendor in this stack publishes a page addressed to AI models with a command in it. Delimiting lowers the odds of a successful injection. The approval gate is the actual guarantee, because the worst a compromised model can then do is propose something a human declines.

**Cost:** every new ingestion path has to go through the boundary, and the approval gate rules out fully unattended automation.

---

## 6. MCP consent requires a live admin session

**Chose:** OAuth with PKCE, where the consent step issues a code only to a signed-in user on the admin allowlist, and every call re-checks the token's subject against that list. Its own signing secret, short-lived access tokens, and redirect hosts limited to an exact allowlist.

**Rejected:** a consent step that issues a code to anyone holding the client ID.

**Why:** this server can send email from the practice's domain. Revocation at the next request, not at token expiry, matters when the blast radius is outbound mail.

**Cost:** more moving parts than a static API key, and the operator has to be signed in to reconnect.

---

## 7. Real data only. Reversed from a seeded demo tenant.

**Originally chose:** a realistic three-stage demo dataset, later flagged with an `is_demo` column, so the platform could be demonstrated before it had clients.

**Now:** every seeded row was deleted and the mechanism removed before production.

**Why it changed:** the danger was never that a visitor would see invented numbers. It was that the operator would believe his own dashboard. The flag also cost a filter on every list, a hidden-records count, and a toggle that could silently hide real records from the person running the business.

**Cost:** demos now need a walkthrough rather than a click-through of fake data.

---

## 8. Lead lists come from a human export, never from automation

**Chose:** the operator exports a list from the vendor's interface. The platform parses it, scores it against the ICP, deduplicates it, and shows a preview. Nothing is written until he approves.

**Rejected:** driving the vendor's interface to pull records automatically.

**Why:** the vendor's terms forbid automated extraction, and suspension would cost the account, the saved contacts and the login at once. The export button is the boundary.

**Cost:** volume is capped by the vendor's export credits. A small import is the plan working, not the tool failing.

---

## 9. Private storage behind a token-gated stream

**Chose:** deliverables and client uploads never get a public URL. They stream through an authorized endpoint.

**Rejected:** a public bucket with unguessable object keys.

**Why:** an unguessable URL is not an access control. It is a secret that gets forwarded in email and pasted into tickets.

**Cost:** downloads pass through the application tier instead of straight from storage.
