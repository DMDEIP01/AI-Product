# Three-Axis Vulnerability Diagnostic

## Product


**Product:*AI Voice Agent (Ella) for capturing FNOL and replaces call cemtre traffic and can  be expanded  from voice to text to test to text for other channels other than voice*
**Your Role:**

Product Sponsor/ Director of Product

---

## Scores

### Contextual Moat — 3/5


**Score rationale:**
B2B and regulated, which slows generic competitors. But the named threat — clients building it themselves — is exactly the threat that breaks B2B moats: your largest, most strategic accounts have the volume, budget, and regulatory teams to replicate. Voice-specific learnings (latency tuning, claim-handler edge cases, regulated script adherence) are real but transferable to anyone with our transcripts or a 6-month head start.



**Named attacker (from partner challenge):**

Top 3 clients internal IT team

---

### Data Advantage — 3/5

**Score rationale:**
 6 years of non-AI chat transcripts give us claim taxonomy, intent patterns, and edge-case coverage that a cold-start competitor lacks. Caveat: this is a one-time asset, not a compounding one — voice interactions don't currently feed back into a flywheel that an OpenAI-powered competitor couldn't replicate within 12-18 months of live traffic.



**Named attacker (from partner challenge):**
 Any voice-AI vendor with one large insurer client
---

### Platform Exposure — _3/5


**Score rationale:**
OpenAI Realtime, Google's voice agents, and Apple's on-device voice have collapsed the cost and quality gap at the model layer. Our defence is that the FNOL-specific layer — regulated scripts, insurer integrations, claim taxonomy, distressed-caller handling — sits above the model and isn't trivially replicated. We're extending from voice into text-to-text for a true multi-channel FNOL experience, which gives us an adjacent surface to retreat into and expand from if the voice layer commoditises further. Real risk is a CCaaS incumbent (Genesys, Five9, Salesforce) bolting GPT-4o onto an existing multi-channel platform and reaching parity on orchestration before we finish shipping text

**Named attacker (from partner challenge):**

Genesys or Salesforce + OpenAI Realtime
---

## Killer Memo

> You run AI at **[OpenAI / Google / Apple]**. Your OKR: make this product irrelevant.
>
> **3-sentence memo:**
>
> 1. Attack:Ship "Realtime Verticals" — a configurable voice + text agent framework with pre-built compliance modes (FCA, HIPAA, PCI), drop-in integrations for the top 5 claims platforms (Guidewire, Duck Creek, Sapiens, Majesco, EIS), and a prompt library co-developed with two tier-1 insurers in exchange for logo rights. Price at $0.08/minute all-in, with a free tier for under 10k claims/month.
> 2. Wedge :Don't fight Ella at her existing accounts. Land at the second-tier UK and EU insurers who looked at Ella, couldn't justify the price or 6-month implementation, and are still running call centres. Win 3 of them in 6 months, publish the case studies, then walk into Ella's renewal conversations with a 40% lower TCO and a multi-channel story that's already shipped.
> 3. Why users switch: At renewal, the CFO sees a vendor charging premium prices for what looks like a thin wrapper on the same OpenAI models the buyer can now access directly. The CTO sees one vendor across voice, chat, and email vs. Ella's voice-first, text-catching-up. The Chief Claims Officer sees a roadmap that ships GPT-5 capabilities on day one rather than waiting for Ella to integrate. Switching cost is real but amortises in 14 months at the price delta.
---

## Top Vulnerability
A top-3 client's internal AI team replicates Ella in 9 months using OpenAI Realtime + their own claims data, doesn't renew, and publishes a case study that triggers the rest of our book to evaluate building vs. buying.
## Confidence Level
M
