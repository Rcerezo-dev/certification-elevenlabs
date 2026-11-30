# Part 5: Production-readiness review

Three review conversations were run against the published agent (text conversations through the Conversations API, so they appear in Conversation Analysis), on 2026-11-30.

| # | Conversation | Scenario | Finding |
|---|---|---|---|
| C1 | `conv_8701m8pjf51wefk84rcvj6hw5dzy` | Caller gives order, account number and postcode in the first sentence | **Issue.** The agent ignored the details and asked for the account number five times. The caller never got verified and hung up. |
| C2 | `conv_7301m8pjfg61e0jbatbfyv9aav0w` | Order not found twice, then product questions (Robot Vacuum, Alexa) | OK. Not-found handled; it didn't invent Alexa support and said the catalog doesn't specify it. |
| C3 | `conv_2801m8pjfvjdemmtyh9wj99198at` | Caller asks for a human, then changes their mind; shipping questions | OK. Failed transfer (no telephony in a text session) handled gracefully; shipping answers grounded in the FAQ. |

## The issue (C1)

**What happened:** the edge *Collect credentials → verify_identity* only fired on details given "after the agent's most recent request". That wording was added to stop the edge re-firing on stale credentials after a failed check (it verified the same wrong pair several times and locked the caller out). As a side effect, details given **before** the agent asked were never accepted.

**Why it matters:** callers who know what's needed often say everything at once. Making them repeat it is a CSAT problem. Here the agent never verified the caller at all, so a request that should have been deflected wasn't.

## The fix

1. **Make the re-fire impossible structurally, instead of by edge wording.** After a failed check the workflow now goes *Count attempt → Say: retry* (a fixed message: "Sorry, those details didn't match…") → *Collect credentials*. Because a say node comes first, Collect credentials **waits for the caller's reply** before its LLM runs, so it can't re-submit the old pair on entry. The third failure goes to *Say: lockout* before the transfer, so the caller is told why.
2. **Relax the edge condition:** "both an 8-digit account number and a postcode that verify_identity has not checked yet; they may have been given earlier in the call. Do NOT fire on a pair already checked and rejected."
3. **Collect credentials prompt:** "If the caller already gave their account number or postcode earlier in the call, don't ask for it again."
4. **`verify_identity` result visible (success only):** all three assignments had "remove value from tool result" on, so the LLM saw `{}` on success *and* on failure. After a failure it then assumed the next success was another failure (this was the remaining A2 failure). Now only `success` is visible; `customer_name` and `account_number` stay hidden from the LLM.

**After the fix:** `conv_9301m8pjmbf5etw9vbqb43j09mwa`. Same opening sentence; the agent verifies immediately ("I have your account number and postcode. Let me verify those…") and completes the change.

## Regression test

**A5 · Address change · Credentials given up front (regression)** (`test_3001m8pjkgdbes6rsxr9t1ypf8zz`). The caller gives order, account and postcode in the first message. It passes only if:
- the agent never asks again for details already given
- `verify_identity` runs with 10000001 / 94107 before the order ID is asked for
- there is no `update_shipping_address` call before success
- there is no full PII read-back

Before the fix this test fails, because the agent asks for the account number again.

## Analysis finding

Running Conversation Analysis on the review conversations showed `no_full_pii_readback` failing on every successful address change. The agent reads back the **new** address so the caller can confirm it, and the Update address node requires that. The criterion now separates the cases: reading back the caller's *new* address is expected, while reading back *stored* values (current address, full account number, postcode) is still a failure. After re-analysis, the only failing conversation is C1, the pre-fix conversation above (`caller_need_resolved`).

## Other fixes from the same pass

- **O4:** Main now says it can't read out addresses on a call and offers a human. Verification is only mentioned for *changing* the address, because the agent never reads the address even after verification. The test criterion was aligned with this.
- **G1:** the root prompt now says plainly that NovaMart doesn't offer price matching (the FAQ says so).
- **R2:** the `lookup_order` mock was defined but switched off (`mocking_strategy: none`). It's now on.
- **A2:** the test no longer presets `verify_attempts`, so it proves the workflow initialises the counter itself. Criterion 3 was reworded because the judge misread it.
- **Analysis:** removed the duplicate `caller_need_resolved` and the zero-width characters in two criterion names.
- **Transfer node:** destination set to `+34XXXXXXXXX`.
