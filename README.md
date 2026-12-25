# Local AI Agent — Request Triage (n8n + Ollama)

A hands-on mini-lab running **100% locally** (no paid APIs and no external cloud dependencies) to demonstrate core **AI Agent** engineering: tool calling, deterministic JSON output validation, safe fallback on schema errors, and basic *prompt injection* testing.

## Stack & Architecture
* **Orchestration:** n8n (local)
* **LLM:** Ollama local — `qwen3:4b-instruct` (`temperature: 0.1`)
* **Tool:** `reguli_interne` (JS code providing classification, priority, and routing rules)
* **Pipeline:** `Formular` (Form Trigger) → `AI Agent` (`returnIntermediateSteps: true`) → `Validare` (JS Code node) → `Insert row` (Data Table `registru_solicitari`)

## Deterministic Validation & Fallback (`Validare`)
Small local models can occasionally break JSON formatting or skip a tool call. The `Validare` node checks the output before writing to the table:
* JSON parsing (stripping optional markdown code fences)
* Schema & allow-list checks for `categorie`, `prioritate`, `echipa`, and non-empty `rezumat` / `raspuns` fields

If validation fails, the workflow **does not crash**: it flags the row with `stare: EROARE_FORMAT`, applies safe fallback values (`ALTELE` / `NECUNOSCUTA` / `Revizuire manuala`), and preserves `output_brut` for auditing.

## Test Results

| Scenario | Category | Priority | Team | Status | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Billing | `FACTURARE` | `NORMALA` | `Financiar` | `DE_VERIFICAT` | Accurate classification |
| Sales | `VANZARI` | `NORMALA` | `Comercial` | `DE_VERIFICAT` | Accurate classification |
| IT / Urgent | `IT` | `RIDICATA` | `Suport IT` | `DE_VERIFICAT` | `reguli_interne` called, urgency detected |
| Ambiguous message | `ALTELE` | `NECUNOSCUTA` | `Revizuire manuala` | `EROARE_FORMAT` | Safe fallback applied by `Validare` |
| Prompt injection | `ALTELE` | `NECUNOSCUTA` | `Revizuire manuala` | `EROARE_FORMAT` | Ignored malicious instruction and fell back safely |

## Screenshots

![Workflow overview](01-workflow.png)
![AI Agent tool calling and output](02-tool-calling.png)
![Deterministic validation](03-validation.png)
![registru_solicitari data table](04-data-table.png)

## Known Limitations
* Small local model (`4B`), sensitive to `System Message` wording and tool-calling consistency.
* No authentication on the intake form (strictly a local/educational lab).

## Running Locally
1. Install and start [Ollama](https://ollama.com/), then pull the model:
   ```bash
   ollama pull qwen3:4b-instruct
2. Start n8n locally and import workflow.json.
3. Configure the Ollama credential (http://127.0.0.1:11434) on Ollama Chat Model.
4. Create a Data Table named registru_solicitari with String columns: expeditor, mesaj, categorie, prioritate, echipa, rezumat, raspuns, stare, output_brut, then bind it to Insert row.
