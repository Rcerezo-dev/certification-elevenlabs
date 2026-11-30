# Importar el agente NovaMart en otro PC

El export está en el repo:

| Ruta                                                       | Contenido                                                 |
| ---------------------------------------------------------- | --------------------------------------------------------- |
| `agent_configs/Rubén-Cerezo-Nova-Customer-Support.json` | Agente completo: prompts, LLM, voz, workflow, analysis    |
| `tool_configs/*.json`                                    | Las 3 webhook tools                                       |
| `test_configs/*.json`                                    | Los 20 tests de simulación                               |
| `agents.json`, `tools.json`, `tests.json`            | Índices que asocian cada archivo con su ID en ElevenLabs |
| `knowledge_base/*.md`                                    | Los 3 documentos de la KB                                 |

Hay dos casos según la **cuenta** de ElevenLabs, no el PC:

- **Caso A: misma cuenta.** Solo quieres trabajar desde otro ordenador. Son 5 minutos.
- **Caso B: otra cuenta o workspace.** Hay que recrear todo y cambiar los IDs.

---

> **Número de transferencia enmascarado.** En el repo, el nodo Transfer del workflow tiene `+34XXXXXXXXX`. El agente en vivo tiene el número real. Si haces `agents push` desde el repo sin hacer antes `agents pull`, el agente en vivo se queda con el número falso. En el caso B, pon el número de soporte que corresponda antes del push.

## 0. Preparar el PC (los dos casos)

1. Instala Git y Node.js LTS (v20 o superior). Con nvm en Windows:
   ```powershell
   nvm install lts
   nvm use lts
   ```
2. Clona el repo y entra:
   ```powershell
   git clone <url-del-repo> "certification elevenlabs"
   cd "certification elevenlabs"
   ```
3. Instala el CLI e inicia sesión (abre el navegador):
   ```powershell
   npm install -g @elevenlabs/cli
   elevenlabs auth login
   elevenlabs auth status      # debe salir "logged_in": true
   ```

   Si no puedes usar el navegador, crea una API key en *Developers → API Keys* y usa `$env:ELEVENLABS_API_KEY = "sk_..."`. **Nunca la commitees**: si la guardas en `.env`, el `.gitignore` ya lo excluye.

> Ojo: en la versión 1.14.2 del CLI, `--dry-run` **no** es de prueba con `agents init` y crea los archivos de verdad.

---

## Caso A: misma cuenta

El agente ya existe en la cuenta, así que no hay que importar nada. Solo se sincroniza.

```powershell
elevenlabs agents pull --agent agent_3901m89fhf0tfvq875en55bk2xfv --update --yes
elevenlabs tools pull --update --yes
elevenlabs tests pull --update --yes
git diff        # cambios hechos en el dashboard desde el último pull
```

Para subir cambios locales:

```powershell
elevenlabs agents push --agent agent_3901m89fhf0tfvq875en55bk2xfv --version-description "qué cambié"
elevenlabs tools push
elevenlabs tests push
```

**Regla:** haz siempre `pull` antes de editar. Si alguien cambió el dashboard y haces `push` sin `pull`, pisas sus cambios.

---

## Caso B: otra cuenta (importación completa)

Los IDs de tools, tests, documentos de la KB y del propio agente pertenecen a la cuenta original. En la cuenta nueva no existen, así que hay que crear cada pieza, anotar su ID nuevo y sustituirlo en los configs. Sigue el orden: **tools → KB → tests → agente**, porque cada paso depende de los IDs del anterior.

### B1. Guardar los IDs antiguos

```powershell
Copy-Item tools.json tools.old.json
Copy-Item tests.json tests.old.json
Copy-Item agents.json agents.old.json
```

### B2. Crear las tools

Vacía los IDs para que el CLI cree las tools en vez de intentar actualizar unas que no existen:

```powershell
$t = Get-Content tools.json -Raw | ConvertFrom-Json
$t.tools | ForEach-Object { $_.id = "" }
$t | ConvertTo-Json -Depth 5 | Set-Content tools.json -Encoding utf8
elevenlabs tools push
Get-Content tools.json      # ahora cada tool tiene un id nuevo
```

Si la URL del backend cambia (otro despliegue de Vercel), edita `api_schema.url` en `tool_configs/*.json` **antes** del push. El backend actual es `https://certification-elevenlabs.vercel.app/api`.

### B3. Subir la knowledge base

```powershell
foreach ($f in "product_catalog.md","returns_policy.md","faq.md") {
  elevenlabs agents knowledge-base documents create_from_file --file "knowledge_base/$f" --name $f --format json
}
```

Anota el `id` que devuelve cada uno.

### B4. Tabla de equivalencias

Crea `remap.ps1` en la raíz (no lo commitees) y rellena los IDs nuevos de la KB:

```powershell
$map = @{}

# Tools y tests: por ruta del config, entre el índice antiguo y el nuevo
foreach ($kind in "tools","tests") {
  $old = (Get-Content "$kind.old.json" -Raw | ConvertFrom-Json).$kind
  $new = (Get-Content "$kind.json"     -Raw | ConvertFrom-Json).$kind
  foreach ($o in $old) {
    $n = $new | Where-Object config -eq $o.config
    if ($n.id -and $n.id -ne $o.id) { $map[$o.id] = $n.id }
  }
}

# Knowledge base: IDs antiguos → los que devolvió B3
$map["Hy7l2gFgvoZfWumrqfqs"] = "<id nuevo product_catalog.md>"
$map["XiyCIR6sPUoQ1JgSBPjp"] = "<id nuevo returns_policy.md>"
$map["cjcSQo3jfCxyR27IMd71"] = "<id nuevo faq.md>"

# Sustituir en los configs del agente y de los tests
$files = Get-ChildItem agent_configs, test_configs -Filter *.json
foreach ($f in $files) {
  $txt = Get-Content $f.FullName -Raw
  foreach ($k in $map.Keys) { $txt = $txt.Replace($k, $map[$k]) }
  Set-Content $f.FullName $txt -Encoding utf8 -NoNewline
}
$map
```

Ejecuta `.\remap.ps1` **después de B2 y B3**. Mientras no hayas subido los tests, solo sustituye tools y KB; en B6 se ejecuta otra vez para los tests.

### B5. Crear los tests

Algunos tests (R1, R2) simulan `lookup_order` y referencian su ID, por eso van después del remapeo de tools:

```powershell
$t = Get-Content tests.json -Raw | ConvertFrom-Json
$t.tests | ForEach-Object { $_.id = "" }
$t | ConvertTo-Json -Depth 5 | Set-Content tests.json -Encoding utf8
elevenlabs tests push
```

### B6. Crear el agente

```powershell
.\remap.ps1                 # otra vez: ahora también cambia los IDs de los tests
$a = Get-Content agents.json -Raw | ConvertFrom-Json
$a.agents | ForEach-Object { $_.id = ""; $_.branch_id = $null; $_.version_id = $null }
$a | ConvertTo-Json -Depth 5 | Set-Content agents.json -Encoding utf8
elevenlabs agents push
Get-Content agents.json     # ID del agente nuevo
```

Comprueba que no queda ningún ID antiguo (no debe salir nada):

```powershell
Select-String -Path agent_configs\*.json, test_configs\*.json -Pattern "tool_3401m89|tool_5001m89|tool_7801m89|Hy7l2gFg|XiyCIR6s|cjcSQo3j|test_[0-9]{4}m8hn"
```

### B7. Lo que el CLI no migra (hazlo en el dashboard)

| Qué                                          | Por qué                                                     | Cómo                                                           |
| --------------------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------- |
| **Voz** `cjVigY5qzO86Huf0OWal`        | Puede no estar en la biblioteca de la cuenta nueva           | Añádela desde Voice Library o elige otra en la pestaña Voice |
| **Número de teléfono (Twilio)**       | Las credenciales de Twilio y el número son de cada cuenta   | *Phone Numbers → Import* y asigna el agente nuevo            |
| **Número de transferencia**            | El nodo Transfer del workflow guarda el número de destino   | Revísalo en el nodo                                            |
| **Secretos**                            | Nunca se exportan; las tools actuales no usan autenticación | Si añades auth, recrea los secretos en *Secrets*             |
| **Variables dinámicas**                | Van en el config, pero revisa que tengan valores por defecto | Agent → Variables                                              |
| **Ramas / reparto de tráfico**         | El export solo incluye la rama principal                     | Recréalas en *Branches*                                      |
| **Conversaciones e historial de tests** | No se exportan                                               | —                                                              |

### B8. Verificar

1. Abre el agente en el dashboard y revisa el workflow: todos los nodos deben tener sus tools (sobre todo *Update address* con `update_shipping_address` y los dos nodos tool).
2. Ejecuta la suite:
   ```powershell
   elevenlabs agents test <nuevo_agent_id>
   ```
3. Haz una llamada de prueba (A1: cuenta 10000001, postcode 94107, pedido 67890).
4. Borra los archivos temporales: `Remove-Item *.old.json, remap.ps1`.
5. Commitea `agents.json`, `tools.json`, `tests.json` y los configs con los IDs nuevos. Hazlo en otra rama si quieres conservar la versión de la cuenta original.
