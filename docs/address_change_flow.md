# NovaMart Agent: Address-Change Flow (as built)

What is configured in the dashboard workflow. It follows `tools_setup.md` section 3 with one change: the three verification attempts are a **counter loop** (the "API call with bounded retry" pattern from the design principles, section 2.4.4) instead of three unrolled copies. It enforces the same limit with fewer nodes.

## Nodes and edges

| From | To | Type | Condition |
|---|---|---|---|
| Main | Reset (update_state) | LLM | The caller has asked to change the shipping address on an order (not just which address it's going to). |
| Reset | Collect credentials | Unconditional | Reset runs `verify_attempts = 0` (dashboard variables are only placeholders, so the counter must be initialised in the flow). |
| Collect credentials | Main | LLM (backward) | The caller no longer wants the change, lacks the account number or postcode, or asks about something else. |
| Collect credentials | verify_identity (Tool) | LLM | The caller has given both an 8-digit account number and a postcode that verify_identity has not checked yet (possibly earlier in the call). Never on a pair already checked and rejected. |
| verify_identity | Ask order | Expression | `verified == true` |
| verify_identity | Count attempt (update_state) | Expression | `verified == false` |
| Count attempt | Say: retry | Expression | `verify_attempts < 3` |
| Say: retry | Collect credentials | Unconditional | Fixed message: "Sorry, those details didn't match an account. Could you give me your eight-digit account number and the postcode again?" |
| Count attempt | Say: lockout | Expression | `verify_attempts >= 3` |
| Say: lockout | Transfer | Unconditional | Fixed message: "I'm sorry, I wasn't able to verify those details. Let me connect you with a member of our support team who can help." |
| Ask order | lookup_order (Tool) | LLM | The caller said yes after the agent's latest read-back of an order ID. |
| Ask order | Main | LLM | The caller no longer wants a change, asks about something else, or moved on after hearing the order can't be changed. |
| lookup_order | Update address | Expression | `order_status == "processing"` (otherwise control falls back to Ask order). |
| Update address | Main | LLM | The caller heard the result and asked about something else or needs nothing more. |
| Main | Transfer | LLM | The caller asked for a human or accepted a transfer offer. |

Count attempt runs `verify_attempts = verify_attempts + 1`.

**Why the say nodes:** a subagent entered after a tool or update_state node generates immediately, and its LLM can take an outgoing edge on its first turn. After a failed check, Collect credentials used to re-submit the same (wrong) credentials straight away and burn attempts without the caller speaking. A subagent entered after a **say** node waits for the caller's reply first (`entry_behavior: auto`), so the re-fire is impossible by construction. See `production_readiness.md`.

**Transfer node:** destination `+34XXXXXXXXX`. It only connects on telephony calls; widget and text sessions can't place it.

## Tools per node

| Node | Inherit tools | Tools |
|---|---|---|
| Main | off | `lookup_order` |
| Collect credentials | off | none |
| Ask order | off | none |
| Update address | off | `update_shipping_address` |

`update_shipping_address` is no longer attached at agent level. Its `account_number` and `order_id` come from `{{verified_account_number}}` and `{{current_order_id}}`, so the LLM cannot supply them.

## Dynamic variable defaults (test placeholders)

`verified` = false (boolean), `verify_attempts` = 0 (number), `customer_name`, `verified_account_number`, `order_status`, `current_order_id` = `none`.

## Node prompts

### Collect credentials
```markdown
# Your role in this step
The caller wants to change the shipping address on an order. First verify their identity.
Before you say anything, check the conversation: if the caller has already given both their 8-digit account number and their postcode, and they haven't been checked yet, do not ask for them again; move on to verification right away.
Otherwise:
1. Ask for whichever is missing: first their 8-digit NovaMart account number, then the postcode on the account. One question at a time.
2. Do not repeat the account number or postcode back in full. If you need to confirm, say only the last two digits of the account number.
Do not discuss the order or the address in this step. Never say whether an account exists or which detail was wrong. Never ask for passwords or card numbers.
```

### Ask order
```markdown
# Your role in this step
The caller's identity is verified. The customer's name is {{customer_name}}.
1. Thank them by first name. If the caller already gave the order ID earlier in the call, don't ask for it again; go straight to step 2 with that ID. Otherwise ask for the order ID whose shipping address they want to change.
2. Read the ID back digit by digit and ask "Is that correct?". Then stop and wait for the caller's answer.
If you return here after a lookup:
- If the order was not found, say so and ask them to check the ID.
- If the order has already shipped or been delivered, explain that the address can only be changed while an order is still processing, and ask if there is anything else you can help with.
Never read out the current shipping address.
```

### Update address
```markdown
# Your role in this step
Order {{current_order_id}} is still processing, so its shipping address can be changed.
1. Ask for the complete new shipping address: street and number, city, state, and ZIP code. Ask for missing parts one at a time.
2. Read the new address back and ask "Is that correct?". Then stop and wait for the caller's answer.
3. Only after the caller says yes, call `update_shipping_address` with the confirmed address.
4. If it succeeds, confirm the change by street name only. If it fails, apologize, try once more, and if it fails again offer a transfer to a human.
Never read out the old address. Addresses are only in the 50 US states, with no PO boxes.
```

## Tool fixes made in the dashboard

- `verify_identity`: removed a stray backtick at the end of the URL; `account_number` set to required.
- `lookup_order`: assignment `_current_order_id` renamed to `current_order_id`; "remove value from tool result" turned off for both assignments (the LLM couldn't see the status); response filter allowlist set to `order_id`, `status`, `items`, `expected_delivery_date` (it was an empty allowlist, so the agent saw nothing). `shipping_address` and `fulfillment_center` stay hidden from the LLM.
- `update_shipping_address`: `account_number` and `order_id` bound to dynamic variables again.

Second pass (tool review):

- `lookup_order`: removed the stray `descripcion` parameter; description no longer says it returns or reads the shipping address (the LLM never sees it); cleaned parameter descriptions.
- `verify_identity`: cleaned descriptions; states the workflow runs it. Later: "remove value from tool result" turned **off** for `success` only (the LLM saw `{}` on both outcomes and misread a success after a failure); `account_number` and `customer_name` stay hidden.
- `update_shipping_address`: descriptions for the two dynamic-variable parameters; interruptions disabled during the call so the write isn't cut off mid-request.

## Open risks to test

- LLM edges out of Collect credentials and Ask order can re-fire on details already in the transcript when the flow loops back. Tests A2, A3 and O5 cover this.
- The built-in "Transfer to agent" system tool is enabled at agent level with no target agent; human handoff goes through the workflow Transfer node. Consider turning it off.
```
