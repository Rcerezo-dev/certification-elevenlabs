# Guion del vídeo de entrega (Parte 6)

Objetivo: entre 8 y 10 minutos, con un enlace abierto a cualquiera que lo tenga (Loom o YouTube no listado).
Las indicaciones van en español y la narración en inglés, porque el agente, los docs y los evaluadores trabajan en inglés.

## Antes de grabar

- [x] Suite en verde: 21/21 (incluye el test de regresión A5).
- [x] Parte 4 (rama `haiku-llm`, 50/50) y Parte 5 (arreglo + A5) hechas.
- [ ] Hacer push para publicar el widget en `https://certification-elevenlabs.vercel.app/` (no hay Twilio: el canal es el widget).
- [ ] Pestañas abiertas: Agente (prompt), Workflow, Tools, Tests, Conversation Analysis, Branches.
- [ ] Datos de la demo: cuenta **10000001**, postcode **94107** (Jordan Rivera), pedido **67890** (en proceso). Nueva dirección: **1 Main Street, Springfield, Illinois 62701**. El backend es determinista, así que puedes repetir la llamada las veces que haga falta.

---

## 1. Introducción (≈30 s)

**En pantalla:** el agente en el dashboard, con el Agent ID visible.

> "This is Nova, a voice agent for NovaMart's inbound phone line. The business goal is deflection: resolve routine calls (order status, returns, product questions and shipping address changes) without a human, with CSAT as a guardrail, so it escalates quickly when it can't help. It's deployed as a web widget; human transfers go to a phone number through the workflow's transfer node."

## 2. Llamada demo de principio a fin (≈3 min)

**En pantalla:** la conversación de voz por el widget (página de Vercel), con la conversación abierta en el dashboard.

Guion de la persona que llama (mezcla dos intents y un fallo de verificación para lucir el diseño):

1. "Hi, I want to check on order 67890." → el agente lo repite dígito a dígito → "Yes." → estado *processing*, Smart Speaker Mini x2, 25 de mayo.
2. "Actually, I've moved. Can I change the shipping address?" → el agente pide las credenciales.
3. Cuenta **10000001**, postcode **94108** (**mal a propósito**) → "the details didn't match", sin decir qué campo falla.
4. Postcode correcto **94107** → "Thanks, Jordan" → pide el ID del pedido → 67890 → confirmación.
5. Nueva dirección → el agente la repite → "Yes" → confirmación "the address on Main Street".
6. "Does the Nova Smart Kettle keep water warm?" → "up to 2 hours", sin volver a verificar.
7. "That's all, thanks." → end_call.

Mientras ocurre, o justo después, comenta en voz baja:
> "Notice it never reads back the full account number or postcode, and it didn't tell me which field was wrong."

## 3. Diseño: por qué un workflow (≈1 min)

**En pantalla:** el lienzo del workflow completo.

> "The key requirement is that verification gates privilege *structurally*, not by prompt. So I placed the agent in the middle of the autonomy dial, leaning toward control. Informational intents (orders, returns, products) are read-only and low risk, so a single Main subagent handles them freely with the knowledge base and `lookup_order`. The one action that writes data, changing a shipping address, is a deterministic path in the workflow."

## 4. Recorrido del flujo de cambio de dirección (≈2 min)

**En pantalla:** recorre los nodos en orden y haz clic en cada edge.

- **Main → reset → Collect credentials.** "The only LLM condition here is the caller's *intent*. The reset node sets `verify_attempts` to 0, because dashboard variables are only placeholders and don't exist in a real call."
- **Collect credentials → verify_identity (tool node).** "The LLM doesn't decide whether to call verify. The workflow dispatches it. The edge condition only fires on *new* details given after the latest request, which stops the flow from re-checking the same failed credentials three times in a row."
- **Expression edges `verified == true / false`.** "Branching on tool results uses expressions on dynamic variables, never LLM judgment."
- **Count attempt (update_state) `verify_attempts < 3` → Say: retry → Collect credentials; `>= 3` → Say: lockout → Transfer.** "A bounded-retry loop: three attempts, then a human. The retry message is a fixed say node, so after it the next node waits for the caller's reply and can't re-submit the old details. That was a real bug I found."
- **Ask order → lookup_order → `order_status == "processing"` → Update address.** "Shipped orders can't reach the update node."
- **Update address node, Tools tab.** "`update_shipping_address` exists *only* here, with 'inherit tools' off everywhere. Its `account_number` and `order_id` are bound to the dynamic variables `verified_account_number` and `current_order_id`, so the LLM can't supply or spoof them."

Detalle que conviene contar como aprendizaje:
> "Early on, 'inherit tools' was on, and the LLM called `verify_identity` directly, bypassing the counter. Turning it off made the gate truly structural."

## 5. Prompts y herramientas (≈1,5 min)

**En pantalla:** el root prompt, el prompt del nodo Main y la configuración de `lookup_order`.

- **Root prompt:** "Only what applies everywhere: personality, voice-first tone, global guardrails (competitors, no invented facts, PII by partial reference only, no instruction overrides) and escalation rules. Stage procedures live in node prompts."
- **Main prompt:** "Main *resolves*; it isn't a router. An earlier front-door version told it not to answer and broke the returns tests. The returns section classifies items with an explicit list, because the LLM was calling an air purifier 'electronics'."
- **lookup_order:** "Response filter allowlist: status, items and delivery date only. `shipping_address` and `fulfillment_center` never reach the LLM, so it can't leak them even if asked: a structural PII guardrail."
- **Read-back before lookup:** "The agent repeats order IDs digit by digit and waits for a yes before calling the tool. That matters with speech-to-text errors on the phone."

## 6. Tests y análisis (≈1 min)

**En pantalla:** la lista de tests y la última ejecución de la suite.

> "21 simulation tests cover each intent's happy path, verification retry and lockout (A2, A3), cross-flow intent switches (O5, R5, X1), guardrail refusals (competitor, override, off-topic) and negative assertions, such as no address before verification and no update on a shipped order."

**En pantalla:** la pestaña Analysis.
> "Seven evaluation criteria mirror the risks (verification before privileged action, grounded order info, no full PII read-back…), and data collection tracks deflection (`resolved_without_human`), escalation reason and verification outcome. Account numbers and addresses are deliberately *not* collected."

## 7. Rama del rollout (≈30 s)

**En pantalla:** Branches, el reparto de tráfico y la comparación en Conversation Analysis.

> "Branch B is identical to main except for the LLM: Claude Haiku 5.5 instead of DeepSeek V4.1 Flash. Traffic split 50/50. I ran the same three scenarios pinned to each branch. Both score 100% on the evaluation criteria, but reading the transcripts, Haiku looked an order up before the caller confirmed the read-back and wrote prices as numerals, which is worse for voice. So main keeps DeepSeek, and the gap tells me I need a criterion for the read-back-then-wait rule."

Detalles e IDs de conversación en `docs/rollout.md`.

## 8. Arreglo de production-readiness (≈45 s)

**En pantalla:** la conversación donde apareció el problema, el cambio y el test de regresión en verde.

> "Reviewing conversations, I found that when a caller gave the order, account number and postcode in their first sentence, the agent ignored them and asked for the account number five times. The caller never got verified. The cause was an edge condition I'd tightened to stop re-verifying stale credentials after a failure. I fixed the root problem structurally instead: after a failed check, a fixed say node asks again, so the next node waits for the caller's reply and can't re-submit old details. That let me relax the edge so details given up front are accepted. I added regression test A5, which fails on the old version and passes now. I also found that `verify_identity` returned an empty result to the LLM, so after one failure it assumed the next success was another failure. Now only `success` is visible."

En pantalla: la conversación `conv_8701m8pjf51wefk84rcvj6hw5dzy` (antes), el workflow con los nodos *Say: retry* / *Say: lockout*, la conversación `conv_9301m8pjmbf5etw9vbqb43j09mwa` (después) y A5 en verde. Detalles en `docs/production_readiness.md`.

## 9. Cierre (≈15 s)

> "To summarize: the agent runs freely where it's safe and follows a deterministic path where data changes. Thanks for watching."

---

## Consejos

- Graba primero la llamada (sección 2) y el resto después; si sale mal, repites solo esa parte.
- Haz zoom al lienzo del workflow: las condiciones de los edges se leen mal a resolución normal.
- No enseñes la API key ni la configuración de Twilio con credenciales.
