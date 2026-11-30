# Pendiente para la próxima sesión (2026-11-30)

## Estado actual
- **Suite: 21/21 en verde** en main (incluye el test de regresión A5).
- **Parte 4:**
  - canal = widget en `public/index.html` (sin Twilio, un móvil no se puede importar)
  - rama `haiku-llm` con reparto 50/50
  - todo documentado en `rollout.md`
- **Parte 5:** revisión de 3 conversaciones, arreglo y A5, documentado en `production_readiness.md`.
- **Nodo Transfer:** llama a `+34XXXXXXXXX`. Solo conecta en llamadas telefónicas.
- **Export:** el agente, las tools y los tests están en `agent_configs/`, `tool_configs/` y `test_configs/`, sincronizados con el CLI (`elevenlabs`, sesión OAuth en Windows Credential Manager).
- **Número enmascarado:** el repo es público, así que el número de transferencia está como `+34XXXXXXXXX` en `agent_configs/`. **Antes de cualquier `elevenlabs agents push`, pon el número real en el nodo Transfer** (o haz `agents pull` antes y no lo commitees), o el agente en vivo se quedará con el número falso.

## Antes de entregar
1. Commit y push. El push publica también el widget en `https://certification-elevenlabs.vercel.app/` (Vercel sirve `public/`). Probar el widget con voz.
2. Grabar el vídeo con `docs/demo_script.md` (las secciones 7 y 8 ya están rellenas).
3. Formulario:
   - Agent ID `agent_3901m89fhf0tfvq875en55bk2xfv`
   - canal: widget
   - diferencia de la rama: el LLM
   - arreglo de la Parte 5: el de C1 y A5
4. Después de la demo, opcional: volver el tráfico a 100/0 en main y añadir un criterio de evaluación para la regla "repetir el ID → esperar el sí → `lookup_order`" (Haiku la incumplió y ningún criterio lo detectó).

## Lecciones
- Cambiar el prompt de Main es arriesgado. Pedirle "just say briefly that you can help" hizo que hablara en vez de tomar el edge, y rompió A1, A3 y A4. Se revirtió.
- Las conversaciones creadas con la API de mensajes (`agents conversations create/send_message`) no se analizan solas. Hay que lanzar `agents conversations analysis run`.
- Con `--dry-run`, `agents init` del CLI crea los archivos de verdad.
- En el nodo phone_number, la API exige `transfer_destination` y rechaza que también vaya `provider_configs`.
- `tools/` (escrito a mano) está obsoleto frente a `tool_configs/`. Hay que decidir si se borra.
