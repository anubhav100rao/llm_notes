# RAG Demo — Question Bank & Answer Key

**Knowledge base:** the 8 Meridian Analytics PDFs (excludes the GenAI lecture notes).
**How to read this:** each question lists the **expected answer** and the **source file(s)**.
⭐ = needs information from **two or more files** (the interesting ones for teaching).

Source tags: `[01 Compliance]` `[02 Benefits]` `[04 Fact Sheet]` `[05 IT]` `[06 Travel]` `[07 FAQ]` `[08 Memo]`

---

## A. Warm-ups — single-fact lookups

Use these first to show RAG answering cleanly and confidently.

1. **What is the maximum gift value an employee can accept without declaring it?**
   → INR 2,500. `[01 Compliance]`
2. **What is the minimum password length?**
   → 14 characters (changed every 90 days, MFA mandatory). `[05 IT]`
3. **In what year was Meridian Analytics founded, and where?**
   → 2017, in Bengaluru. `[04 Fact Sheet]`
4. **What is the daily allowance (per diem) for a metro city?**
   → INR 1,200 per day. `[06 Travel]`
5. **What is the notice period for a confirmed employee?**
   → 60 days (30 days if still on probation). `[07 FAQ]`
6. **Who is the Chief Technology Officer?**
   → Priya Nair (co-founder). `[04 Fact Sheet]`
7. **How quickly must a lost laptop be reported?**
   → Within 2 hours. `[05 IT]`
8. **What is the health insurance cover amount?**
   → INR 5,00,000 per year (employee + spouse + 2 children + parents). `[02 Benefits]`

---

## B. ⭐ Multi-file questions

The heart of the demo — the answer lives in more than one document.

1. ⭐ **I'm a confirmed employee visiting a client in Pune. What's my hotel cap per night, and what should I wear?**
   → Pune is Tier 2 → INR 4,500/night `[06 Travel]`; dress is smart casual day-to-day but **formal for client meetings** `[07 FAQ]`.
2. ⭐ **Who is the Data Protection Officer, and within how many hours must a data breach be reported to them?**
   → Ananya Rao `[04 Fact Sheet]/[01 Compliance]`; within **24 hours** `[01 Compliance]/[05 IT]`.
3. ⭐ **What are the company's data classification levels, and which level must always be encrypted?**
   → Public, Internal, Confidential, Restricted `[01 Compliance]`; **Restricted** must be encrypted in transit and at rest `[05 IT]`.
4. ⭐ **A new hire is on day 30. Are they past probation, and are they eligible for the work-from-home internet allowance yet?**
   → Probation is 90 days, so day 30 = still on probation `[07 FAQ]`; benefits begin after probation, so the WFH allowance (INR 1,500/month) is **not yet available** `[02 Benefits]`.
5. ⭐ **Who is the Head of People, and which email handles payroll questions?**
   → Kavya Reddy `[04 Fact Sheet]/[08 Memo]`; payroll@meridian-analytics.example `[07 FAQ]`.
6. ⭐ **List every email address and phone number across all the company documents.**
   → compliance@, dpo@, ethics-hotline@, hotline 1800-200-7788 `[01 Compliance]`; peoplecare@ `[02/07]`; ithelp@ (ext. 4000), security@ `[05 IT]`; expenses@ `[06 Travel]`; payroll@ `[07 FAQ]`. _(Pulls from 5 files — great citation test.)_
7. ⭐ **Across all policies, list every reporting deadline measured in hours or days.**
   → Lost device 2 hrs, data breach 24 hrs `[05/01]`; gift declaration 5 working days, conflict-of-interest 7 days, whistleblower ack 3 days / investigation 30 days `[01]`; expense submission 15 days `[06]`; insurance reimbursement 30 days `[07]`.
8. ⭐ **A confirmed employee in Hyderabad wants to go fully remote. How many office days are normally required, who would they ask, and is Hyderabad an office?**
   → Minimum 2 days/week in office `[02/07]`; ask the Head of People, Kavya Reddy `[04/08]`; yes, Hyderabad is an office location `[04/01]`.
9. ⭐ **What's the referral bonus, and what other support does a relocating new hire get?**
   → INR 50,000 referral, paid after 90 days `[02/07]`; relocation support up to INR 75,000 `[02 Benefits]`.
10. ⭐ **Give me a new-employee cheat sheet: office days, probation length, IT password rule, and one key HR contact.**
    → 2 office days/week `[02/07]`; 90-day probation `[07]`; 14-char password + MFA `[05]`; peoplecare@ `[02/07]`.

---

## C. ⭐ Contradiction & recency (the teaching gem)

Both the Benefits Handbook (Apr 2025) and the Memo (Jan 2026) are ingested. Watch how RAG handles disagreement.

1. ⭐ **How many casual leaves does an employee get?**
   → Conflict: Handbook says 12 `[02]`, Memo says 15 `[08]`. See whether the AI flags both.
2. ⭐ **Which document is more recent, and which casual-leave figure should I trust for 2026?**
   → The Memo (effective 1 Jan 2026) supersedes the Handbook (Apr 2025) → **15 days**. `[02 + 08]`
3. ⭐ **Are "wellness days" mentioned in the Employee Benefits Handbook?**
   → No — wellness days (2/year) were introduced by the 2026 Memo. `[02 + 08]`
4. ⭐ **If I only read the Benefits Handbook, would I have the current casual-leave number? Why or why not?**
   → No — it was superseded by the later memo. _(Pure teaching question about stale sources.)_
5. ⭐ **What changed about leave between FY 2025-26 and 2026, and what stayed the same?**
   → Changed: casual 12→15, plus 2 new wellness days. Same: sick (10), earned (18), maternity (26 wks), paternity (10), 30-leave carry-forward. `[08]`

---

## D. "Not in the documents" tests

Good RAG should say it doesn't know rather than invent. Great for teaching honesty/grounding.

1. **What is Meridian Analytics' annual revenue?** → Not stated anywhere.
2. **How much maternity leave do adoptive parents get?** → Only birth maternity (26 weeks) is covered; adoption isn't specified.
3. **Does the company have an office in Chennai?** → No — offices are Bengaluru, Hyderabad, Pune only. `[04]`
4. **What's the step-by-step process to connect to the company VPN?** → Not provided in these documents.
5. **How many casual leaves do interns get?** → Not specified — interns are listed only for meal card, accident insurance and L&D. `[02]` _(nice nuance: partially answerable.)_

---

## E. ⭐ Scenario questions — apply the rules

These reward reasoning, not just retrieval. Several span multiple files.

1. **A vendor offers me an INR 2,000 gift card during a contract negotiation. Can I accept it?**
   → No. Gift cards are cash-equivalents (never allowed), and gifts during an active negotiation are banned regardless of value. `[01]` _(Tests reasoning past the INR 2,500 threshold.)_
2. ⭐ **An employee loses a laptop holding Restricted client data at 9 AM. What two things must happen, and by when?**
   → Report the lost device within 2 hours `[05]`; treat as a potential data breach → report to the DPO within 24 hours `[01/05]`.
3. **I'm booking 2 nights in Mumbai and 2 nights in a small town. What's my maximum hotel budget?**
   → Mumbai (Tier 1) INR 6,000 × 2 = 12,000 + small town (Tier 3) INR 3,000 × 2 = 6,000 = **INR 18,000**. `[06]` _(Tier lookup + arithmetic.)_
4. **A manager wants to approve a INR 1,20,000 conference trip. Can they?**
   → No — anything above INR 1,00,000 needs the Finance Director's approval. `[06]`
5. ⭐ **An employee on probation resigns. What's their notice period, and will they get the home-office setup reimbursement?**
   → 30 days notice during probation `[07]`; the INR 20,000 home-office setup is paid "on confirmation", so **not** while on probation `[02]`.
6. **A Director is flying to London (9-hour flight) for 3 days. What flight class can they book, and what's the daily allowance?**
   → Business class allowed (Director-grade, flight > 6 hours); international per diem ~USD 50/day. `[06]`

---

## F. ⭐ Summarize & synthesize

Show RAG composing a clean answer from scattered facts. Pair with "cite your sources" to demo NotebookLM citations.

1. ⭐ **Summarize Meridian's full leave policy in 5 bullets using the most up-to-date numbers.**
   → Must merge Handbook + Memo (use 15 casual, +2 wellness). `[02 + 08]`
2. ⭐ **Make a single table of every allowance and reimbursement an employee can claim, with amounts.**
   → WFH 1,500/mo, meal card 2,200/mo, L&D 40,000/yr, wellness 12,000/yr, home-office 20,000 `[02]` + travel per-diems & hotel caps `[06]` + OPD 15,000/yr `[02]`.
3. ⭐ **Write a 3-section onboarding brief for a Monday joiner: Security, Leave, Travel.**
   → IT rules `[05]` + leave (current numbers) `[02/08]` + travel basics `[06]`.
4. ⭐ **Who's who at Meridian? List the leadership and their roles, plus the right contact for HR, IT, and expenses.**
   → Leadership `[04]` + peoplecare@ `[07]` + ithelp@ `[05]` + expenses@ `[06]`.

---

### Demo tip

For the citation tools (NotebookLM especially), append **"— and tell me which document and section says so"** to any question above. It turns every answer into a visible, clickable proof of retrieval, which is the single most convincing thing to show a non-technical audience.
