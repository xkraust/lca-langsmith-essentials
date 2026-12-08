# Stav práce

Aktualizováno 8. 12. 2026. Pracovní větev: `main`. Nové větve nezakládat.

## Spuštění na jiném počítači

Potřebné nástroje: [Git](https://git-scm.com/) a [uv](https://docs.astral.sh/uv/getting-started/installation/).

```bash
git clone https://github.com/xkraust/lca-langsmith-essentials.git
cd lca-langsmith-essentials
git switch main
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
- Nalezena a následně opravena **chyba 1** v `langgraph-agent/agent.py`: `add_pizza_to_order` nově kontroluje `stock_units` a odmítá vyprodané suroviny. Oprava zatím není přenesena do `claude-sdk-agent/`.
- V LangSmith vytvořen dataset `langslice-dataset` s 1 příkladem:
  „Jmenuji se <jméno>, osobní odběr. Chci velkou pizzu na tenkém těstě s ananasem.“
- Evaluace s chybou: experiment `stock-baseline-3256cf5e`, skóre **0.00**.
- Opravena **chyba 2** v `confirm_order` (minimum pro rozvoz počítá i pizzy). Do `claude-sdk-agent/` nepřeneseno.
- Modul 3 (nasazení přes `langgraph deploy`) přeskočen: vyžaduje placený plán LangSmith (Plus).
- V LangSmith uložen `ANTHROPIC_API_KEY` jako workspace secret pro LLM-as-a-judge (podle uživatele).

Dataset, traces a experimenty jsou uložené v LangSmith, takže doma budou dostupné pod stejným účtem. Rozdělané objednávky v paměti se nepřenášejí.

## Kde pokračovat

**Další krok: Modul 4, sentiment evaluátor (LLM-as-a-judge), verze 1.** Obě chyby jsou opravené jen v `langgraph-agent`, modul 3 je přeskočený a Anthropic klíč je v LangSmith uložený. Pořadí je důležité: **nejdřív založit evaluátor, pak nahrát traces.** `upload_traces.py` posouvá časy konverzací na „teď“, takže je evaluátor bere jako nové.

### Krok 1: založit evaluátor v LangSmith (ručně v UI)

1. **Tracing** → projekt `langslice-pizza-agent` → záložka **Online Evaluators** → **+ Evaluator** → **LLM-as-a-Judge Evaluator** (pod **Create from scratch**).
2. Název: `sentiment`.
3. **Trigger On / Source:** **Threads**.
4. **Sampling Rate:** 100 % (hodnota `1`), bez filtrů.
5. **Advanced → Thread Idle Time:** 2 minuty (výchozí 10). Platí pro celý projekt.
6. **Model:** poskytovatel Anthropic, model Claude (Haiku 5.5 je levný, Sonnet 5.5 přesnější). Pokud Anthropic v nabídce není, řešit dál.
7. **Prompt:** verze 1 z `README.md` (sekce „Version 1, tone only (4.1)“). Proměnnou `{{{human_ai_pairs}}}` namapovat na pole vlákna `human_ai_pairs`.
8. **Feedback:** key `sentiment`, popis `Customer sentiment score as 1 (clearly positive) or 0 (negative)`, typ **Boolean**.
9. **Create**.

### Krok 2: nahrát konverzace z kurzu

Agent už chybu 2 nemá, takže nespokojené konverzace sám nevytvoří. Proto se nahrávají připravené konverzace z kurzu, které ji obsahují:

```bash
cd langgraph-agent/traces
uv sync
uv run python upload_traces.py --input traces-2.json
```

Nahraje se do `LANGSMITH_PROJECT` (`langslice-pizza-agent`). Asi po 2 minutách nečinnosti vlákna se v záložce **Threads** objeví hodnocení `sentiment`.

### Krok 3 a dál

- Projít výsledky, ruční kontrola v annotation queue, pak **verze 2** promptu (tón i výsledek, sekce „Version 2“ v `README.md`).
- Pokud se evaluátor nespustí: **Logs** u řádku evaluátoru.

### Poznámky k modulu 4

- Prompt v README je vyladěný na OpenAI, s Claude se hodnocení může od lekce lišit.
- Neověřeno: zda jsou online evaluátory dostupné na free plánu (u záložky na screenshotu štítek Plus nebyl) a zda nabídka modelů obsahuje Anthropic.
- Evaluátor se 100 % vzorkováním hodnotí i vlastní konverzace z chatu, každá stojí pár volání modelu.
- Zdroj: https://docs.langchain.com/langsmith/online-evaluations-multi-turn

### Ostatní otevřené body

- Chybu 2 případně ověřit v chatu objednávkou s rozvozem jen s pizzami (zatím jen lokální test bez modelu).
- Případně zopakovat objednávku s ananasem v chatu (ruční ověření chyby 1 nebylo doloženo).
- Offline evaluace: `uv run python eval.py` ze složky `langgraph-agent` (server nemusí běžet).
- Na jiném počítači po naklonování lze znovu zablokovat push do `upstream`, pokud se přidá: `git remote set-url --push upstream DISABLED`.

## Session 7. 12. 2026 — merge, oprava zásob a rozbor evaluace

### Provedené změny a ověření

- Ověřen remote `https://github.com/xkraust/lca-langsmith-essentials.git` a stav větví. Jediná větev s chybějícími změnami byla `local/anthropic-model`; ostatní změny už byly v `main` přes merge nebo squash.
- Uživatel provedl merge ve VS Code. Konflikt v `langgraph-agent/uv.lock` byl vyřešen zachováním `anthropic` 2.12.0 z `main`. Merge byl ověřen i na GitHubu.
- Uživatel ručně aktivoval všechny tři bloky opravy v `add_pizza_to_order`. Při kontrole mezikroku se zjistilo, že samotné rozpoznání vyprodané suroviny bez odmítacího bloku by ji pouze tiše vynechalo.
- Přímý lokální test izolované funkce prošel: ananas → `out_of_stock`, dostupné pepperoni → `added`, neznámá surovina → `unknown_topping`. U odmítnutí nebyla přidána pizza. Test nevolal model ani externí API.
- Přidán `AGENTS.md`; do něj i `CLAUDE.md` zapsáno pravidlo pracovat vždy na `main` bez zakládání větví.
- `langgraph-agent/eval.py` používá `experiment_prefix="stock-fixed"`. Oprava, průvodce, prefix i pravidlo větve byly commitnuty a pushnuty; poslední ověřený commit před tímto zápisem je `ae0e027`.
- Nyní do obou souborů pokynů přidána povinnost na konci session aktualizovat `stav.md`, včetně shrnutí analýzy a zkoumání.

### Co jsme analyzovali a zjistili

- Prošli jsme `eval.py`: funkce `evaluate` propojuje dataset, `evaluation_target` a `ingredient_stock_evaluator`. Target spouští agenta pro uživatelské zprávy a vrací historii včetně výsledků nástrojů.
- Rozlišili jsme argumenty volání nástroje (požadovaná pizza) a jeho výsledek (přijetí či odmítnutí). Na uživatelem sdíleném screenshotu experimentu `stock-fixed-95cefc8a` bylo skóre **1.00** a odmítnutí ananasu s `reason: "out_of_stock"`. Experiment `stock-fixed-f261f063` byl zmíněn, jeho konkrétní trace jsme neověřovali.
- Evaluátor prochází výstupní zprávy odzadu a hodnotí nejnovější výsledek nástroje obsahující `order`. Kontroluje suroviny v `order["pizzas"]` proti skladovému katalogu.
- Odmítnutí vyprodané suroviny neobsahuje `order`, proto evaluátor může dojít až k prázdné objednávce ze `start_order`. Pro prázdný seznam pizz nevolá `get_ingredient` a vrátí skóre 1. I při úplné absenci objednávky vrací 1 s komentářem `No order found.`
- Skóre 1 tedy samo nedokazuje správný důvod odmítnutí. Neodhalí například vynechání požadované suroviny nebo neprovedení objednávky. Viditelné volání `get_ingredient` v tomto trace patřilo nástroji `add_pizza_to_order`.
- Probrán návrh přesnějšího testu: ověřit požadované toppings, jejich nedostupnost, spojit volání a výsledek přes `tool_call_id`, potvrdit odmítnutí `out_of_stock` a nepřidání pizzy. Doplnit také pozitivní případ se skladovou surovinou.
- **Rozhodnutí uživatele:** evaluátor zatím neměnit. Rozšíření zůstává námětem pro další práci.

## Session 8. 12. 2026 — přepojení `main` na fork

### Zjištění

- Lokální `main` sledovala `upstream/main` (repozitář kurzu), ne `origin/main` (fork), takže v ní chyběla vlastní práce.

### Provedené změny a ověření

- Lokální `main` nastavena na `origin/main` (`460d66b`) a sleduje ji. Před tím ověřeno, že neobsahovala žádné commity mimo `upstream/main`.
- Push do `upstream` zablokován (`git remote set-url --push upstream DISABLED`). Jde o lokální nastavení, na jiném počítači je potřeba ho zopakovat.
- `uv sync` v `langgraph-agent/` proběhl (`anthropic` 2.11.0 → 2.12.0).
- `check_setup.py` spadl na `UnicodeEncodeError` (`cp1250`) při přesměrovaném výstupu; s `PYTHONUTF8=1` doběhl. Jediné upozornění: `OPENAI_API_KEY`.
- Ověřeno, že `ANTHROPIC_API_KEY` je v `.env` vyplněný. Agent ani evaluace spuštěny nebyly.

### Filtrování traces v LangSmith

- Podle dokumentace se v tomto zobrazení filtruje přes lištu `Search…` (např. `input:~"ananas"`, `latency:>5`, `status:error`). Rozsah vlevo (`in root run`) omezuje hledání na kořenový běh; pro vnořené nástroje přepnout na `Any run` nebo pohled `Runs`.
- V účtu uživatele zatím neověřeno. Zdroj: https://docs.langchain.com/langsmith/filter-traces

### Graf stavu toppings v UI (zamítnuto)

- Zvažováno zobrazit po potvrzení objednávky graf `stock_units`, případně přes OpenUI (https://github.com/thesysdev/openui).
- OpenUI je generativní UI: graf by popisoval model ve své odpovědi. Znamenalo by to změnu systémového promptu (a tím traces i nutnost zrcadlit do `claude-sdk-agent`) a CDN balíček o velikosti asi 3 MB. Jako jednodušší varianta navržen endpoint `/ui/stock` a SVG graf v `ui/index.html`.
- Zjištěno: `confirm_order` zásoby neodečítá, `stock_units` jsou v `database.py` pevné. Graf by se tedy po objednávkách neměnil.
- **Rozhodnutí uživatele:** nedělat.

### Oprava chyby 2

- V `confirm_order` (`langgraph-agent/agent.py`) se minimum pro rozvoz nově počítá z `db.order_summary(order)["subtotal"]` (pizzy, přílohy i nápoje), ne jen z příloh. Použita připravená oprava `FIX`. Do `claude-sdk-agent/` zatím nepřeneseno.
- Uživatel se rozhodl vyvolání chyby v traces přeskočit.
- Přímý lokální test nástrojů bez modelu prošel: rozvoz jen s pizzami za 43 $ → `confirmed`; rozvoz za 11 $ → `rejected`, `order_subtotal: 11.0`, `short_by: 14.0`; osobní odběr za 11 $ → `confirmed`.
- Agent ani evaluace přes model po opravě spuštěny nebyly.

### Příprava modulu 4

- Ověřeno v `README.md`: sentiment evaluátor je online LLM-as-a-judge v LangSmith UI, hodnotí celá vlákna, prompty mají dvě verze.
- Rozhodnutí uživatele: soudce poběží na Claude místo OpenAI. Probráno, že klíč z `.env` LangSmith nevidí a musí být uložen jako workspace secret. Uživatel ho uložil.
- Modul 3 přeskočen kvůli placenému plánu.
- Ověřeno v `traces/upload_traces.py`: časy nahraných běhů se posouvají k aktuálnímu času. Z toho plyne pořadí: nejdřív evaluátor, pak upload.
- Postup je v sekci „Kde pokračovat“. Evaluátor zatím nebyl založen a `traces-2.json` nebyl nahrán.

### Zbývá (volitelné)

- Převzít novinky z `upstream/main` (Gateway autentizace, aktualizace `opentelemetry-api` kvůli CVE-2026-126360) přes `git merge upstream/main`.
- Zkušební merge hlásil konflikty v `langgraph-agent/`: `pyproject.toml`, `uv.lock`, `run_agent.py`, `ui/app.py`, `ui/index.html`.
- Navržené řešení (zatím neodsouhlaseno): ponechat `langchain-anthropic>=1.7.12`, vzít `langchain-openai>=1.4.1`, `uv.lock` přegenerovat a u zbylých tří souborů převzít verzi z kurzu (bez kontroly API klíče).

## Další témata

- Oprava z bloků `FIX` neřeší `modify_pizza`, kterým lze vyprodanou surovinu stále přidat.
- Přidat do datasetu i příklad, kde je vše skladem.
- Hodnocení nálady zákazníka pomocí LLM (verze 1 a 2 v `README.md`); vyžaduje `OPENAI_API_KEY` jako secret v LangSmith.
- Opravy případně přenést i do `claude-sdk-agent/`.
