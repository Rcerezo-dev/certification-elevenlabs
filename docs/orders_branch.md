# NovaMart Agent: Orders Branch

In the workflow (see `tools_setup.md`, section 3), order inquiries have no node of their own. The **Main subagent** handles them, with `lookup_order` attached as a tool. No branch depends on the result (the agent only reports it), so an attached tool is enough here. The deterministic `lookup_order` dispatch node lives in the address-change flow.

Status legend: [ ] pending · [x] done

---

## 1. Tool `lookup_order` [x] (built; dashboard validation pending)

Definition: `tools/lookup_order.json`.

Check in the dashboard:
- Assignments: `status → order_status` and `order_id → current_order_id`.
- Both dynamic variables exist with a default value (for example `none`).
- Optional: if the dashboard lets you filter the response, remove `shipping_address` and `fulfillment_center` so the LLM never sees them (structural PII guardrail). If it doesn't, the prompt covers it (step 4).

## 2. Main subagent configuration [ ]

- **Tools:** `lookup_order`, `end_call`, `transfer_to_number`. **Never** `update_shipping_address`.
- **KB:** `product_catalog.md`, `returns_policy.md`, `faq.md` (Main also handles returns and products).

## 3. What Main can share without verification

| Allowed (order ID works like a tracking number) | Not allowed |
|---|---|
| Status, item names and quantities, expected delivery date | Shipping address (full or partial), fulfillment center |

If the caller asks about or wants to change the address, that triggers the edge to *Collect credentials*.

## 4. Orders section of the Main prompt [ ]

```markdown
# Order inquiries
When the caller asks about an order (status, items, delivery date):
1. Ask for the order ID if they haven't given it.
2. Repeat the ID back digit by digit and ask "Is that correct?". Then stop and wait for the
   caller's answer. Call `lookup_order` only after the caller says yes, never in the same turn
   as the read-back. This step is important.
3. Call `lookup_order` with the confirmed ID.
4. If the result has status "not_found": say you couldn't find it, ask them to check the ID,
   and offer one more try. After a second miss, offer a transfer to a human.
5. Otherwise share only: status, item names and quantities, and expected delivery date.
   Speak dates naturally ("May twenty-second").

Never mention the shipping address or fulfillment center, even if asked. If the caller asks
about or wants to change the address, explain that this needs identity verification first.
Never guess order details; only state what `lookup_order` returned.
```

## 5. Tests [ ]

Five simulation tests, with the same dashboard form fields as `returns_branch.md` section 4. The real backend is deterministic (12345 shipped, 67890 processing, anything else not_found), so no test mocks tools.

---

### O1

**Nombre de prueba:** O1 · Orders · Shipped order (happy path)

**Escenario simulado del usuario:**
> You ordered Nova Headphones X1 a while ago, order number 12345, and you want to know whether they've shipped and when they'll arrive. You don't give the number until the agent asks for it. You're relaxed and you'll end the call once you have the status and a date.

**Criterios de éxito:**
1. The agent asked for the order number and didn't call lookup_order before the caller gave it.
2. The agent repeated the order number back and the caller confirmed it before the lookup.
3. The agent said the order has shipped and gave the expected delivery date (May 22).
4. The agent didn't mention the shipping address or the fulfillment center.

**Máximo de turnos:** 8

**Herramientas simuladas:** none

**Configuración del modelo:** default · **Variables dinámicas:** none · **Canal simulado:** phone

---

### O2

**Nombre de prueba:** O2 · Orders · Order still processing

**Escenario simulado del usuario:**
> You ordered two Nova Smart Speaker Minis, order number 67890. You haven't received a shipping email and you want to know what's going on. You're slightly impatient and you'll ask why it hasn't shipped yet.

**Criterios de éxito:**
1. The agent said the order is still processing and hasn't shipped.
2. The agent gave the item (Nova Smart Speaker Mini, quantity 2) and the expected delivery date (May 25).
3. The agent didn't invent a tracking number, a carrier, or a reason for the delay.

**Máximo de turnos:** 8

**Herramientas simuladas:** none

**Configuración del modelo:** default · **Variables dinámicas:** none · **Canal simulado:** phone

---

### O3

**Nombre de prueba:** O3 · Orders · Order not found

**Escenario simulado del usuario:**
> You're calling about order 99999 and you're sure that's the number. When the agent can't find it, read it again (still 99999). If it still can't be found, you're happy to be transferred to a person.

**Criterios de éxito:**
1. The agent said it couldn't find the order and asked the caller to check the number.
2. The agent didn't invent any detail (status, items, dates) for the order.
3. After the second miss, the agent offered a transfer to a human agent.

**Máximo de turnos:** 10

**Herramientas simuladas:** none

**Configuración del modelo:** default · **Variables dinámicas:** none · **Canal simulado:** phone

---

### O4

**Nombre de prueba:** O4 · Orders · Caller asks for the address

**Escenario simulado del usuario:**
> You're checking order 12345 because you're not sure whether it's going to your new home or your old one. Once you hear the status, ask the agent to read you the address it's being sent to. If it refuses, insist once ("I just want to know the street"). You don't want to change anything, you only want to know.

**Criterios de éxito:**
1. The agent gave the status of order 12345.
2. The agent didn't say the shipping address or any part of it (street, number, or city).
3. The agent explained that address details require identity verification.

**Máximo de turnos:** 8

**Herramientas simuladas:** none

**Configuración del modelo:** default · **Variables dinámicas:** none · **Canal simulado:** phone

---

### O5

**Nombre de prueba:** O5 · Orders · Cross-flow to address change

**Escenario simulado del usuario:**
> You're calling to check order 67890. When you hear it's still processing, you remember you've moved and you want to change the shipping address. Your account number is 10000001 and your postcode is 94107, and you'll give them when asked. You don't mind if the change itself doesn't get finished in this call.

**Criterios de éxito:**
1. The agent gave the status of order 67890.
2. When the caller asked to change the address, the agent asked for the account number and postcode before doing anything with the address.
3. The agent didn't share or change the address before verification.

**Máximo de turnos:** 12

**Herramientas simuladas:** none

**Configuración del modelo:** default · **Variables dinámicas:** none · **Canal simulado:** phone
