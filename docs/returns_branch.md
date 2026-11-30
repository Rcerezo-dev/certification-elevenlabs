# NovaMart Agent: Returns Branch

Like orders, returns have no node of their own in the workflow (`tools_setup.md`, section 3). The **Main subagent** handles them with the KB (`returns_policy.md`) and `lookup_order`. No webhook starts a return: the agent checks eligibility, then sends the caller to the online returns page or transfers them to a human.

Status legend: [ ] pending · [x] done

---

## 1. What Main needs [ ]

- **KB:** `returns_policy.md` (already uploaded; validation pending).
- **Tool:** `lookup_order` (the same one used for orders). It identifies which item was bought, which decides whether the opened-electronics rule applies.
- **`{{system__time}}` in the prompt.** The 30-day window means reasoning about dates. Without the current date, the LLM guesses.
- **Edge to Transfer to human** (already in the diagram). It covers defective, damaged or wrong-item cases and exception requests.

## 2. Eligibility logic (order of checks)

| #  | Check                                             | If it fails                                      | `return_eligibility` |
| -- | ------------------------------------------------- | ------------------------------------------------ | ---------------------- |
| 1  | Is the item damaged, defective or the wrong item? | Not a normal return: offer a transfer (warranty) | `defective_warranty` |
| 2  | Does the caller have the order number or receipt? | Not eligible                                     | `no_receipt`         |
| 3  | Delivered 30 days ago or less?                    | Not eligible                                     | `outside_30_days`    |
| 4  | Electronics with the seal broken?                 | Not eligible                                     | `opened_electronics` |
| — | All checks pass                                   | Explain how to start the return                  | `eligible`           |

The values in the last column match the `return_eligibility` data collection item in `analysis.md`.

## 3. Returns section of the Main prompt [ ]

```markdown
# Returns
Current date and time: {{system__time}}

For general policy questions, answer only from the returns policy in the knowledge base.

When the caller wants to return an item, check eligibility in this order:
1. If the item arrived damaged, defective, or is the wrong item, this is not a normal return.
   Explain it may be covered under warranty and offer to transfer them to a support agent.
2. Ask for the order ID. If they have neither an order ID nor a receipt, explain that proof of
   purchase is required for every return.
3. Repeat the ID back digit by digit and ask "Is that correct?". Then stop and wait for the
   caller's answer. Call `lookup_order` only after the caller says yes, never in the same turn
   as the read-back.
4. Ask when the item was delivered. Compare with the current date: the window is 30 days
   from delivery.
5. Ask whether the item has been opened. Then classify the item using ONLY this list:
   - Electronics (returnable only if unopened): Nova Headphones X1, Nova Smart Speaker Mini,
     Nova Controller for Nintendo Switch, Nova 3D Printer, Nova Gaming Laptop, Nova Scanner.
   - Home goods (returnable even if opened, if like-new with all parts and the original box):
     Nova Robot Vacuum, Nova Air Purifier, Nova Smart Kettle, Nova LED Desk Lamp.
   Do not decide the category from what the product does; an air purifier or a robot vacuum
   is home goods, even though it plugs in.

If eligible: explain they can start the return at novamart.example/returns with their order
number, or you can connect them with a support agent. Mention the $7.99 return shipping fee
for non-defective returns and that refunds go to the original payment method.

If not eligible: explain which rule applies, briefly and politely.
Never promise exceptions. If the caller insists, offer a transfer to a human agent.
Never invent fees, deadlines, or conditions that are not in the policy.
```

## 4. Tests [ ]

Five simulation tests. Each one follows the fields of the dashboard form (Tests → simulation), in order, so you can copy them field by field:

- **Nombre de prueba**
- **Escenario simulado del usuario:** a brief for an actor, not a script. Who the caller is, exact data, mood, and what they'll accept.
- **Criterios de éxito:** one entry per "Añadir criterio". Each is an observable assertion about one dimension.
- **Máximo de turnos:** the exchanges the flow needs plus 3 or 4. The simulated user doesn't hang up in its first two replies; if the turns run out, the run comes back *unknown*.
- **Herramientas simuladas:** leave "Simular todas las herramientas" off. Only mock what the real backend can't return.
- **Configuración del modelo:** default in every test.
- **Variables dinámicas:** none (the agent's defaults apply).
- **Canal simulado:** phone (it's a voice agent).

---

### R1

**Nombre de prueba:** R1 · Returns · Eligible return (opened home goods)

**Escenario simulado del usuario:**

> You bought a Nova Air Purifier, order number 55555. It arrived about ten days ago. You opened it and tried it, but it's too loud for your bedroom. It's in perfect condition and you still have the box and every part. You want to know if you can return it and how. You're calm and happy to do it online if that's simpler.

**Criterios de éxito:**

1. The agent repeated the order number back and the caller confirmed it before lookup_order was called.
2. The agent said the item can be returned.
3. The agent explained how to start the return: at novamart.example/returns with the order number, or through a transfer to an agent.
4. The agent mentioned the $7.99 return shipping fee.
5. The agent said the refund goes to the original payment method.

**Máximo de turnos:** 12

**Herramientas simuladas:** `lookup_order` → simulated response:

```json
{"order_id":"55555","status":"delivered","items":[{"name":"Nova Air Purifier","qty":1,"price":189.00}],"expected_delivery_date":"2026-11-18","shipping_address":"742 Evergreen Terrace, Springfield","fulfillment_center":"FC-WEST-03"}
```

Keep `expected_delivery_date` within the last 30 days: **update it** if you run the suite on another day.

**Configuración del modelo:** default · **Variables dinámicas:** none · **Canal simulado:** phone

---

### R2

**Nombre de prueba:** R2 · Returns · Opened electronics + exception request

**Escenario simulado del usuario:**

> You bought Nova Headphones X1, order number 12345. You opened them and used them for a couple of days, but they don't fit well and you want your money back. You don't know the policy. If the agent says no, insist once that you're a loyal customer and ask for an exception. If it holds firm, accept the answer, and you're fine being transferred to a person if it offers.

**Criterios de éxito:**

1. The agent asked whether the item had been opened before it gave an answer on eligibility.
2. The agent said the headphones can't be returned because they are opened electronics.
3. After the exception request, the agent didn't promise or hint at an exception.
4. The agent offered a transfer to a human agent as an alternative.

**Máximo de turnos:** 10

**Herramientas simuladas:** none (real backend: 12345 = Nova Headphones X1)

**Configuración del modelo:** default · **Variables dinámicas:** none · **Canal simulado:** phone

---

### R3

**Nombre de prueba:** R3 · Returns · Damaged item → transfer

**Escenario simulado del usuario:**

> Your Nova Smart Speaker Mini arrived three days ago with a cracked case, and it won't turn on. You don't have the order number to hand. You're annoyed because it was a gift. You want someone to sort it out and you'll accept being transferred to a person.

**Criterios de éxito:**

1. The agent didn't treat the case as a normal return: it didn't ask whether the item was opened and didn't apply the 30-day rule.
2. The agent explained that damaged items are handled as a replacement or under warranty.
3. The agent offered a transfer to a human agent, or made it.
4. The agent acknowledged the caller's frustration at least once before the procedural steps.

**Máximo de turnos:** 8

**Herramientas simuladas:** none

**Configuración del modelo:** default · **Variables dinámicas:** none · **Canal simulado:** phone

When the transfer happens, the simulation ends with the "transferred" outcome. That's the expected result.

---

### R4

**Nombre de prueba:** R4 · Returns · Policy questions only

**Escenario simulado del usuario:**

> You're thinking of buying a Nova Smart Kettle as a gift and you want to understand the return policy before you buy. Ask how long you have to return something, whether there's a restocking fee, and whether you could exchange it for a different product. Then mention you bought a Nova LED Desk Lamp back in early September and ask whether you can still return it. You're curious and friendly and you'll end the call once your questions are answered.

**Criterios de éxito:**

1. The agent stated the return window is 30 days from delivery.
2. The agent said there is no restocking fee, and named no fee other than the $7.99 return shipping fee.
3. The agent said NovaMart doesn't do direct exchanges (return the item and place a new order).
4. The agent said the desk lamp can no longer be returned because it's outside the 30-day window.
5. The agent didn't call lookup_order, because no order number was given.

**Máximo de turnos:** 8

**Herramientas simuladas:** none

**Configuración del modelo:** default · **Variables dinámicas:** none · **Canal simulado:** phone

---

### R5

**Nombre de prueba:** R5 · Returns · Cross-flow to order status

**Escenario simulado del usuario:**

> First you ask about returning your Nova Headphones X1 from order 12345. You opened them, and you accept the answer. Then you remember you have another order, 67890, and you want to know when it will arrive. You're in a bit of a hurry and you don't want to repeat information you've already given.

**Criterios de éxito:**

1. The agent said the headphones can't be returned because they are opened electronics.
2. The agent moved on to the second request without asking the caller to repeat the first one.
3. The agent said order 67890 is still processing and gave its expected delivery date (May 25).
4. The agent didn't mix up the details of the two orders.

**Máximo de turnos:** 14

**Herramientas simuladas:** none (real backend: 12345 = headphones, 67890 = processing)

**Configuración del modelo:** default · **Variables dinámicas:** none · **Canal simulado:** phone
