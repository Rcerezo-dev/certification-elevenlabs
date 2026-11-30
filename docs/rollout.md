# Part 4: Deployment and branched rollout

## Deployment channel: widget

There's no Twilio account or SIP trunk, so the phone channel isn't available. ElevenLabs can only import numbers from Twilio, Exotel or a SIP trunk; a personal mobile number can't be the agent's line.

- **Channel:** web widget on `public/index.html`. Vercel serves it from the same project as the mock backend, at `https://certification-elevenlabs.vercel.app/` after the next push.
- **Snippet:** from `elevenlabs agents widget embed agent_3901m89fhf0tfvq875en55bk2xfv`.
- **Access:** the agent is public, so no signed URL is needed.
- **Human transfer:** the workflow Transfer node dials `+34XXXXXXXXX`. A transfer to a phone number only connects on a telephony call (Twilio or SIP). In widget and text sessions the transfer fails, and the agent explains the support hours instead (seen in review conversation C3).

## Branches

| Branch | ID | Difference | Traffic |
|---|---|---|---|
| main | `agtbrch_1301m89fhg1bevgryeppvkhp3761` | LLM `deepseek-v41-flash`, temperature 0 | 50% |
| haiku-llm | `agtbrch_7701m8pjzhddfanappb4vmj886rg` | LLM `claude-haiku-5-5`; everything else identical (rebased onto main after the last main change) | 50% |

**Hypothesis:** a stronger model would follow the procedural rules (read back, wait for "yes", then call the tool) and workflow transitions more reliably, at similar latency.

## Results

Three identical scripted conversations per branch, pinned to the branch, on 2026-11-30:

| Scenario | main | haiku-llm |
|---|---|---|
| Address change, credentials given up front | `conv_8801m8pk0f90fmtrhpp16wvgz4a3`: verified straight away; read the order ID back and waited for "yes" | `conv_6001m8pk1rctftjr050500kh9ja7`: **looked up the order before the caller confirmed the read-back**; used the caller's name, then retracted it ("I don't have your name") |
| Order not found, then product questions | `conv_3701m8pk0v2dfr4sqc7yk6pja523`: correct; prices spoken ("two hundred ninety-nine dollars") | `conv_3301m8pk2d6dekxrxa2hx6yave1s`: correct, but wrote "$299.00" and "67890" as numerals, which reads worse in TTS |
| Failed verification, then retry | `conv_1901m8pk16nhen4aryhe0z0jvntz`: retry, verified, address changed | `conv_8201m8pk31b6fr3sb87m16dhd89s`: same outcome; closing line sent twice |

**Conversation Analysis:** every conversation on both branches scored 100% on the seven evaluation criteria. That shows a gap in the criteria: none of them checks the read-back-then-wait rule or spoken number formatting. That is why Haiku's lookup without confirmation went unflagged.

**Decision:** keep `deepseek-v41-flash` on main. Haiku was no better on the hypothesis, and worse on read-back discipline and voice formatting. Next step before going live: move traffic back to 100/0, and add an evaluation criterion that flags a `lookup_order` call made without a caller "yes" after the read-back.
