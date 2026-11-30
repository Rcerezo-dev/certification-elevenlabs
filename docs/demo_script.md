# Guion del vídeo de entrega (Parte 6)

**Duración objetivo:** 10–12 minutos. **Formato:** Loom o YouTube no listado, con el enlace abierto a cualquiera que lo tenga.
**Idioma:** narración en inglés (el agente, la KB y los evaluadores trabajan en inglés). Las indicaciones están en español.

El vídeo tiene que demostrar dos cosas: que **el agente funciona** (la llamada) y que **sabes por qué está diseñado así** (el recorrido). Los evaluadores puntúan sobre todo lo segundo: el *porqué* de cada decisión.

---

## Estructura

| # | Bloque | Duración | Pantalla |
|---|---|---|---|
| 1 | Introducción | 0:30 | Página del widget |
| 2 | Llamada demo | 3:00 | Widget (voz) |
| 3 | Por qué un workflow | 0:45 | Lienzo del workflow |
| 4 | Recorrido del flujo de verificación | 2:00 | Workflow, nodo a nodo |
| 5 | Tools: el guardrail estructural | 1:00 | Pestaña Tools |
| 6 | Prompts | 1:00 | Agent → System prompt y nodo Main |
| 7 | Tests y análisis | 1:15 | Tests y Analysis |
| 8 | Rollout por ramas | 0:45 | Branches |
| 9 | Arreglo de production-readiness | 1:15 | Conversaciones + workflow + A5 |
| 10 | Cierre | 0:15 | Workflow |

---

## Preparación (antes de pulsar grabar)

**Pestañas abiertas, en este orden:**
1. https://certification-elevenlabs.vercel.app/ (el widget)
2. Dashboard → agente → **Agent** (system prompt)
3. Dashboard → agente → **Workflow**, con zoom para que se lean los nodos
4. Dashboard → **Tools** → `verify_identity` (y `lookup_order` en otra pestaña)
5. Dashboard → agente → **Tests**, con la última ejecución (21/21) abierta
6. Dashboard → agente → **Analysis** (criterios de evaluación y data collection)
7. Dashboard → agente → **Branches** / despliegue (reparto 50/50)
8. **Conversations** → `conv_8701m8pjf51wefk84rcvj6hw5dzy` (C1, antes del arreglo)
9. **Conversations** → `conv_9301m8pjmbf5etw9vbqb43j09mwa` (C1, después del arreglo)

**Datos para la llamada (tenlos en un papel, no en pantalla):**
- Cuenta `10000001`, postcode **`94108` (mal a propósito)**, después **`94107`** (el correcto).
- Pedido `67890` (en proceso).
- Nueva dirección: `1 Main Street, Springfield, Illinois 62701`.

**Comprobaciones:**
- [ ] Micrófono en una sala sin ruido; auriculares para que el agente no se oiga a sí mismo.
- [ ] Una llamada de prueba completa antes de grabar. El backend siempre responde igual, así que se puede repetir sin límite.
- [ ] Oculta marcadores, notificaciones y cualquier API key.
- [ ] El reparto de tráfico está al 50/50, así que tu llamada puede caer en cualquiera de las dos ramas. Si quieres que sea siempre main, ponlo a 100/0 antes de grabar y vuelve a 50/50 para la sección 8 (o enséñalo desde la página de Branches sin cambiarlo).

**Consejo:** graba la sección 2 (la llamada) por separado. Si sale mal, solo repites eso.

---

## 1. Introducción (0:30)

**Pantalla:** la página del widget.

> "Hi, I'm Rubén. This is Nova, a voice agent for NovaMart, a fictional online retailer. It handles five intents: order status, returns, product questions, changing the shipping address on a pending order, and escalation to a human.
>
> The business goal is **deflection**: resolve routine calls without a human. **CSAT is the guardrail**: when the agent can't help, it hands off fast instead of guessing. It's deployed as a web widget, which is what you see here."

---

## 2. Llamada demo (3:00)

**Pantalla:** el widget. Haz clic en el botón y habla con naturalidad.

Esta llamada recorre a propósito **tres intents**, un **fallo de verificación con reintento** y una **pregunta de producto después de verificar**, para que se vea casi todo el diseño en una sola conversación.

| Tú dices | Lo que tiene que pasar | Por qué importa |
|---|---|---|
| "Hi, can you tell me the status of order 67890?" | Repite "six, seven, eight, nine, zero. Is that correct?" y **espera** | Confirma el ID antes de buscar: errores del reconocimiento de voz |
| "Yes." | Processing, 2× Nova Smart Speaker Mini, fecha prevista | Datos sacados de la tool, no inventados |
| "Actually, I've moved. Can I change the shipping address?" | Pide el número de cuenta | Pasa al flujo verificado |
| "10000001" | Pide el postcode | Una pregunta cada vez |
| "94108" ← **mal** | "Sorry, those details didn't match an account. Could you give me…" | No dice qué campo falla. Es un mensaje fijo (nodo say) |
| "Sorry, it's 10000001 and 94107" | "Thanks, Jordan, you're verified" y pide el ID del pedido (o reutiliza el que ya diste) | El nombre solo aparece **después** de verificar |
| (confirma 67890 si lo pide) | "Still processing, so we can change it" y pide la dirección | Solo los pedidos en proceso llegan al nodo de actualización |
| "1 Main Street, Springfield, Illinois 62701" | La repite y pregunta "Is that correct?" | Confirmación antes de escribir datos |
| "Yes." | "Updated to Main Street" | Confirma solo con el nombre de la calle |
| "Does the Nova Smart Kettle keep water warm?" | "Yes, up to 2 hours", **sin volver a verificar** | Cambio de intent; la verificación se mantiene |
| "That's all, thanks, bye." | Despedida y fin de llamada | `end_call` |

Al terminar, con la pantalla aún en la llamada:
> "A few things to notice: it never read back my full account number or postcode, it didn't tell me *which* detail was wrong, and it only used my name after verification succeeded."

**Si algo sale raro:** no pares. Si el agente hace algo inesperado, puedes comentarlo en la sección 9 ("this is exactly the kind of thing the review process catches") o regrabar solo esta sección.

---

## 3. Por qué un workflow (0:45)

**Pantalla:** el workflow completo, sin zoom.

> "The key requirement is that verification must gate the privileged action **structurally**, not by prompt instruction.
>
> So on the autonomy-versus-control dial, this agent sits in the middle, leaning toward control. The informational intents (orders, returns, products) are read-only and low risk, so a single **Main** subagent handles them freely, with the knowledge base and `lookup_order` attached.
>
> The one action that writes data, the address change, runs through a deterministic path. A wrong address change costs a real delivery and exposes customer data, so it can't depend on the LLM following instructions."

---

## 4. Recorrido del flujo de verificación (2:00)

**Pantalla:** haz zoom y sigue los nodos en orden, haciendo clic en cada edge para que se vea su condición.

1. **Main → Reset → Collect credentials**
   > "The only LLM-judged edge here is about the caller's *intent*: do they want to change an address. Then an update-state node resets the attempt counter to zero. Dashboard variables are only placeholders, so the flow has to initialise its own counter."

2. **Collect credentials → verify_identity (tool node)**
   > "The LLM never decides to call `verify_identity`. It's a dispatch tool node. The LLM only collects the details, and the workflow runs the check."

3. **Edges `verified == true` / `verified == false`** (clic en uno para enseñar la expresión)
   > "Routing on the tool result is an **expression** on a dynamic variable set from the response. No LLM interprets whether verification passed."

4. **Count attempt → Say: retry → Collect credentials**, y **Count attempt → Say: lockout → Transfer**
   > "Three attempts, then a human. The retry message is a fixed **say** node, and that's deliberate: a subagent entered after a say node waits for the caller to speak, so it can't re-submit the old, wrong credentials on entry. That was a real bug I found; I'll come back to it."

5. **Ask order → lookup_order → `order_status == "processing"` → Update address**
   > "Same pattern for the order: deterministic routing on the status. A shipped order can never reach the update node."

6. **Clic en el nodo Update address → pestaña de tools**
   > "`update_shipping_address` is attached **only** here, and 'inherit tools' is off everywhere. Its account number and order ID aren't even LLM parameters. They're bound to dynamic variables set by the verified tool calls, so the LLM can't supply or spoof them."

**Aprendizaje que conviene contar aquí:**
> "Early on, 'inherit tools' was on, and the LLM called `verify_identity` directly from the conversation, bypassing the counter. Turning it off is what made the gate truly structural."

---

## 5. Tools: el guardrail estructural (1:00)

**Pantalla:** `lookup_order` → response filter / asignaciones.
> "`lookup_order` returns the shipping address and fulfillment center, but a response filter only lets the LLM see the status, items and delivery date. The agent can't leak the address even if asked, because it never sees it. That's a structural PII guardrail."

**Pantalla:** `verify_identity` → asignaciones.
> "`verify_identity` writes `verified`, the account number and the customer name into dynamic variables. Only `success` stays visible to the LLM; the name and account are hidden. Originally all three were hidden, so the LLM saw an empty result on both success and failure, and after one failure it assumed the next success was another failure."

---

## 6. Prompts (1:00)

**Pantalla:** Agent → System prompt (desplázate despacio).
> "The root prompt only holds what applies everywhere: personality, voice-first tone (short replies, one question at a time, numbers spoken naturally) and global guardrails. Those are: no competitors, no invented facts, PII only by partial reference, and no instruction overrides. Stage procedures live in the node prompts."

**Pantalla:** nodo Main → prompt adicional.
> "Main *resolves*; it isn't a router. An earlier version told it not to answer and just route, and that broke the returns tests. The returns section classifies items from an explicit list, because the model kept calling an air purifier 'electronics', which changes whether an opened item can be returned."

---

## 7. Tests y análisis (1:15)

**Pantalla:** Tests → la última ejecución, 21/21.
> "21 simulation tests: the happy path for each intent; verification retry and lockout; intent switches mid-call; guardrail refusals for competitors, override attempts and off-topic requests; and **negative assertions**, where the failure is the agent doing something it shouldn't, like calling the privileged tool before verification or reading out an address."

Abre **A3** y enseña su transcripción un momento:
> "This one gives three wrong pairs and checks there's no fourth attempt and no update call."

**Pantalla:** Analysis → criterios de evaluación y data collection.
> "Seven evaluation criteria mirror the risks: verification before privileged action, grounded order data, no full PII read-back, policy accuracy, guardrails, correct escalation and caller need resolved. Data collection tracks the business metrics: `resolved_without_human` for deflection, intent, escalation reason and verification outcome. Account numbers and addresses are deliberately **not** collected."

---

## 8. Rollout por ramas (0:45)

**Pantalla:** Branches / despliegue con el 50/50.
> "Branch `haiku-llm` is identical to main except for one thing, the LLM: Claude Haiku 5.5 instead of DeepSeek V4.1 Flash, on a 50/50 split. I ran the same three scenarios pinned to each branch.
>
> Both scored 100% on the evaluation criteria, but reading the transcripts, Haiku looked an order up *before* the caller confirmed the read-back, and it wrote prices as numerals, which sounds worse in TTS. So main keeps DeepSeek. The bigger lesson is that none of my criteria caught the read-back violation, so the next criterion I'd add is exactly that."

**Si te sobra tiempo:** enseña en Conversations dos conversaciones del mismo escenario, una de cada rama, filtrando por rama.

---

## 9. Arreglo de production-readiness (1:15)

**Pantalla:** `conv_8701m8pjf51wefk84rcvj6hw5dzy` (antes).
> "Reviewing conversations, I found this: the caller gives the order, account number and postcode in their very first sentence, and the agent ignores them and asks for the account number five times. The caller never gets verified."

**Pantalla:** workflow → edge *credentials given* y el nodo *Say: retry*.
> "The cause was an edge condition I'd tightened earlier to stop the flow re-verifying stale credentials after a failure. It fixed one bug and created another. So I fixed the root problem structurally: the say node after a failure means the re-fire can't happen. Then I could relax the edge to accept details given up front."

**Pantalla:** `conv_9301m8pjmbf5etw9vbqb43j09mwa` (después).
> "Same opening sentence: now it verifies immediately."

**Pantalla:** Tests → **A5** en verde.
> "And regression test A5 replays that exact situation. It fails on the old version and passes now."

---

## 10. Cierre (0:15)

**Pantalla:** el workflow completo.
> "To sum up: the agent runs freely where it's safe, follows a deterministic path where data changes, and every fix ends up as a test. Thanks for watching."

---

## Si vas justo de tiempo (versión de 7 min)

Sigue el orden normal, pero con estos recortes:

| Sección | Qué hacer |
|---|---|
| 1 | Mantener |
| 2 | Mantener |
| 3 | Mantener |
| 4 | Solo los pasos 2, 3, 4 y 6 |
| 5 | Solo `lookup_order` |
| 6 | Quitar |
| 7 | Solo la pantalla 21/21 y una frase sobre el análisis |
| 8 | Mantener |
| 9 | Mantener |
| 10 | Mantener |

Los evaluadores piden explícitamente el *porqué* del workflow, los prompts y las tools, y la Parte 5. No recortes las secciones 4 ni 9.

## Lo que NO hay que enseñar

- La API key o la configuración de la cuenta.
- Tu número real en el nodo Transfer: haz clic en el nodo, pero no amplíes el campo del número.
- Los IDs internos largos (`agtbrch_…`, `test_…`): mejor los nombres.
