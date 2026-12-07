# Stav práce

Zapsáno 7. 12. 2026. Větev: `local/anthropic-model`.

## Spuštění na jiném počítači

Potřebné nástroje: [Git](https://git-scm.com/) a [uv](https://docs.astral.sh/uv/getting-started/installation/).

```bash
git clone https://github.com/xkraust/lca-langsmith-essentials.git
cd lca-langsmith-essentials
git switch local/anthropic-model
```

### Soubor `.env`

V Gitu není (obsahuje klíče), je potřeba ho vytvořit v kořeni repozitáře:

```
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=<klíč z LangSmith>
LANGSMITH_PROJECT=langslice-pizza-agent
ANTHROPIC_API_KEY=<klíč z Anthropic>
DATASET_NAME=langslice-dataset
PIZZA_AGENT_MODEL=anthropic:claude-sonnet-5-5
PIZZA_AGENT_REASONING_EFFORT=
```

- `PIZZA_AGENT_REASONING_EFFORT` nechat prázdné.
- Klíče nikdy necommitovat, repozitář je veřejný.
- Při regionu mimo US doplnit i `LANGSMITH_ENDPOINT` (viz `.env.example`).

### Instalace a spuštění

```bash
cd langgraph-agent
uv sync
uv run python check_setup.py
uv run langgraph dev
```

`check_setup.py` může upozorňovat na chybějící `OPENAI_API_KEY`, protože ho uvádí `.env.example`. S Anthropic modelem ho agent nepotřebuje.

- Chat: http://127.0.0.1:2024/ (otevřít ručně)
- Studio se otevře samo
- Terminálový chat: `uv run run_agent.py --show-tools`

## Co je hotovo

- Model `langgraph-agent` přepnut na Anthropic.
- Chat UI kontroluje API klíč podle poskytovatele modelu (dřív vyžadovalo OpenAI).
- Přidán `CLAUDE.md`.
- Prošli jsme: smyčku agenta, nástroje a jejich schéma, `thread_id`, cestu zprávy z UI k agentovi, čtení traces.
- Nalezena **chyba 1**: `add_pizza_to_order` nekontroluje `stock_units`. Ověřeno v traces (ananas, `stock_units: 0`).
- V LangSmith vytvořen dataset `langslice-dataset` s 1 příkladem:
  „Jmenuji se <jméno>, osobní odběr. Chci velkou pizzu na tenkém těstě s ananasem.“
- Evaluace s chybou: experiment `stock-baseline-3256cf5e`, skóre **0.00**.

Dataset, traces a experimenty jsou uložené v LangSmith, takže doma budou dostupné pod stejným účtem. Rozdělané objednávky v paměti se nepřenášejí.

## Kde pokračovat

1. V `langgraph-agent/agent.py`, funkci `add_pizza_to_order`, odkomentovat **tři** bloky `FIX`:
   - `out_of_stock: list[str] = []`
   - `elif ingredient["stock_units"] <= 0:` a `out_of_stock.append(requested)`
   - `if out_of_stock:` s celým `return`

   Blok `FIX` v `confirm_order` zatím nechat.
2. V `langgraph-agent/eval.py` vrátit `experiment_prefix="stock-fixed"` (teď je `"stock-baseline"`).
3. Ve složce `langgraph-agent` spustit `uv run python eval.py`. Očekávané skóre je 1.00.
4. V datasetu na záložce **Experiments** porovnat oba běhy.
5. V chatu v nové konverzaci zopakovat objednávku s ananasem.

## Další témata

- Oprava z bloků `FIX` neřeší `modify_pizza`, kterým lze vyprodanou surovinu stále přidat.
- Přidat do datasetu i příklad, kde je vše skladem.
- **Chyba 2**: `confirm_order` počítá minimum pro rozvoz jen z příloh. Vyvolat objednávkou s rozvozem za více než 25 $ bez příloh.
- Hodnocení nálady zákazníka pomocí LLM (verze 1 a 2 v `README.md`); vyžaduje `OPENAI_API_KEY` jako secret v LangSmith.
- Opravy případně přenést i do `claude-sdk-agent/`.
