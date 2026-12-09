# Stav práce

Aktualizováno 9. 12. 2026. Pracovní větev: `main`. Nové větve nezakládat.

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
- Modul 4: vytvořen online evaluátor `sentiment` s Claude, nahráno 10 konverzací z `traces-2.json`, ověřeno 10 úspěšných hodnocení (8× 0, 2× 1) v Logs, přes API i ve sloupci Feedback v Threads (9. 12.).

Dataset, traces a experimenty jsou uložené v LangSmith, takže doma budou dostupné pod stejným účtem. Rozdělané objednávky v paměti se nepřenášejí.

## Kde pokračovat

**Pokračovat modulem 4.** Zobrazení feedbacku v Threads je 9. 12. 2026 vyřešené: sloupec Feedback ukazuje skóre u všech 10 nahraných vláken (viz session 9. 12.). Hlášení LangSmith není potřeba.

1. Ručně posoudit dvě pozitivně hodnocené konverzace (Ray a Meera) a odůvodnění soudce z Traces/Logs. Soudce je hodnotí kladně kvůli klidnému tónu, přestože objednávka nebyla dokončena — kandidáti na falešná pozitiva.
2. Poté annotation queue a verze 2 promptu (tón i výsledek, sekce „Version 2“ v `README.md`). Verze 2 zatím nebyla nastavena.
3. Konfigurace evaluátoru: Enabled, Threads, sampling 100 %, ChatAnthropic `claude-opus-5-5`, prompt verze 1. Skutečné idle time nebylo ověřeno (postup požadoval 2 minuty).
4. Tipy k UI: v Threads je sloupec Feedback až úplně vpravo (posunout tabulku). Výchozí rozsah je „Last 1 day“; nahraná vlákna z 7.–8. 12. jsou celá vidět až s „Last 7 days“. Retence projektu je 14 dní.
5. API přístup funguje přes existující `.env` a Python v `langgraph-agent/traces/.venv/Scripts/python.exe` (preferovat `client.threads.query()`, `client.runs.query()`; klíč nevypisovat). Ovládání prohlížeče (Claude in Chrome) 9. 12. fungovalo s přihlášeným účtem.

### Referenční postup — krok 1: založení evaluátoru (dokončeno)

1. **Tracing** → projekt `langslice-pizza-agent` → záložka **Online Evaluators** → **+ Evaluator** → **LLM-as-a-Judge Evaluator** (pod **Create from scratch**).
2. Název: `sentiment`.
3. **Trigger On / Source:** **Threads**.
4. **Sampling Rate:** 100 % (hodnota `1`), bez filtrů.
5. **Advanced → Thread Idle Time:** 2 minuty (výchozí 10). Platí pro celý projekt.
6. **Model:** poskytovatel Anthropic; uživatel vybral `claude-opus-5-5`, potvrzeno screenshotem i metadaty výsledků v API.
7. **Prompt:** verze 1 z `README.md` (sekce „Version 1, tone only (4.1)“). Proměnnou `{{{human_ai_pairs}}}` namapovat na pole vlákna `human_ai_pairs`.
8. **Feedback:** key `sentiment`, popis `Customer sentiment score as 1 (clearly positive) or 0 (negative)`, typ **Boolean**.
9. **Create**.

### Referenční postup — krok 2: upload konverzací (dokončeno, výsledky ověřeny přes API)

Agent už chybu 2 nemá, takže nespokojené konverzace sám nevytvoří. Proto se nahrávají připravené konverzace z kurzu, které ji obsahují:

```bash
cd langgraph-agent/traces
uv sync
uv run python upload_traces.py --input traces-2.json
```

Upload míří do `LANGSMITH_PROJECT` (`langslice-pizza-agent`). Hodnocení se spouští po nakonfigurovaném idle time a následném zpracování. V této session jsou výsledky ověřené v Logs, Traces a API, ale tabulka Threads má prázdný Feedback; nejde o důvod opakovat upload.

### Krok 3 a dál

- Projít výsledky, ruční kontrola v annotation queue, pak **verze 2** promptu (tón i výsledek, sekce „Version 2“ v `README.md`).
- Pokud se evaluátor nespustí: **Logs** u řádku evaluátoru.

### Poznámky k modulu 4

- Prompt v README je vyladěný na OpenAI, s Claude se hodnocení může od lekce lišit.
- V uživatelově účtu online evaluátor s Anthropic prokazatelně funguje; obecná dostupnost podle tarifů nebyla ověřována.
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
- Hodnocení nálady zákazníka pomocí LLM: verze 1 s Claude již běží; zbývá ruční posouzení výsledků a verze 2 z `README.md`.
- Opravy případně přenést i do `claude-sdk-agent/`.

## Session 8. 12. 2026 — načtení aktuálního stavu

- Načteny `AGENTS.md`, `stav.md`, `README.md`, `BUGS.md` a poslední lokální commity. Ověřena větev `main`, poslední commit `552a416` a čistý pracovní strom před tímto zápisem. Podle lokálních referencí je `main` shodná s `origin/main`; vzdálený server nebyl dotazován.
- Kontrolou kódu potvrzeny obě opravy pouze v `langgraph-agent/` a prefix evaluace `stock-fixed`. SHA256 potvrdil shodu obou kopií `database.py` i `stock_evaluator.py`.
- Opravena zastaralá poznámka v dalších tématech: zvoleným soudcem je Claude s Anthropic secretem, nikoli povinně OpenAI.
- Testy, agent ani evaluace nebyly spouštěny; aktuální stav LangSmith nebyl ověřován. Údaje o experimentech a uloženém secretu vycházejí z předchozích záznamů.
- Pokračování beze změny: modul 4, nejdřív založit sentiment evaluátor verze 1, potom nahrát `traces-2.json`, zkontrolovat výsledky a následně přejít na verzi 2.

## Session 8. 12. 2026 — postup vytvoření sentiment evaluátoru

- Pro uživatele připraven postup podle README a aktuální oficiální dokumentace: https://docs.langchain.com/langsmith/online-evaluations-multi-turn a https://docs.langchain.com/langsmith/online-evaluations-llm-as-judge.
- Dokumentace potvrzuje cestu Online Evaluators → + Evaluator → LLM-as-a-Judge Evaluator, volbu Threads a minimální idle time 2 minuty. Idle time je společný pro prostředí, nikoli jen pro jeden evaluátor.
- Upřesněno: `human_ai_pairs` předává jen zprávy uživatele a asistenta; vynechává systémové zprávy, volání nástrojů a jejich výsledky. Pro kurz zachovat prompt verze 1 a jeho mapování podle README.
- Odstraněno neověřené doporučení konkrétních verzí modelů z postupu. Dostupnost Anthropic a modelů v uživatelově účtu zůstává neověřená.
- Evaluátor nebyl vytvořen, traces nebyly nahrány a žádná evaluace neběžela. Dalším krokem je ruční vytvoření evaluátoru v UI podle předaného postupu.

## Session 8. 12. 2026 — chybná cesta při uploadu traces

- Uživatel spustil upload ze složky `langgraph-agent`; Python skončil na chybě chybějícího `langgraph-agent/upload_traces.py`. Tento pokus se ke spuštění skriptu ani k uploadu nedostal.
- Ověřena existence `langgraph-agent/traces/upload_traces.py` i `traces-2.json`. Podsložka `traces` má vlastní uv projekt.
- Předán opravený postup s absolutní cestou: přejít do `langgraph-agent/traces`, spustit `uv sync` a `uv run python upload_traces.py --input traces-2.json`. Zmíněný Python 3.14 není příčinou této chyby cesty.
- Kód nezměněn, upload nebyl v této session spuštěn. Zbývá zopakovat příkaz ze správné složky a ověřit výsledky; vytvoření evaluátoru uživatel zatím výslovně nepotvrdil.

## Session 8. 12. 2026 — potvrzení uploadu traces

- Uživatel potvrdil, že traces byly nahrány. Jde o potvrzení uživatele; výstup skriptu, počet nahraných běhů ani stav v LangSmith nebyly nezávisle zkontrolovány.
- Aktualizován aktuální další krok: po idle time a zpracování otevřít Threads v projektu `langslice-pizza-agent`, zkontrolovat `sentiment` a odůvodnění skóre. Při chybějících výsledcích zkontrolovat Online Evaluators a Logs.
- Zatím zůstat u promptu verze 1; před přechodem na verzi 2 ručně porovnat skóre s obsahem konverzací, zejména klidné zákazníky s nevyřešenou objednávkou.
- Žádný další upload ani běh evaluace nebyl asistentem spuštěn; změněn pouze tento záznam.

## Session 8. 12. 2026 — skóre pouze u některých traces

- Ze screenshotu ověřen aktivní pohled Traces (57 traces); viditelná skóre `sentiment` 1.00 u zpráv „no. just the pizzas.“ a „hm, still? ok. I gu…“ a 0.00 u „I'm done. this is …“.
- Vysvětlen rozdíl mezi tahem (trace) a celou konverzací (thread). Dokumentace potvrzuje hodnocení jednou za dokončené vlákno a přiřazení feedbacku ke vláknu; chybějící skóre u jednotlivých tahů samo neznamená nevyhodnocenou konverzaci. Rozložení na screenshotu odpovídá tomuto chování, příslušnost řádků k vláknům nebyla přímo ověřena.
- Další krok: přepnout vlevo nahoře z Traces na Threads a porovnat skóre s obsahem celých konverzací. Teprve pokud chybí skóre u celých vláken, kontrolovat Logs a nastavení evaluátoru.
- Zdroje ověřeny v oficiální dokumentaci online-evaluations-multi-turn a online-evaluations-llm-as-judge. Kód ani nastavení služby nebyly měněny.

## Session 8. 12. 2026 — prázdný Feedback v Threads

- Nový screenshot ukazuje 11 vláken a prázdný sloupec Feedback. Předchozí závěr, že stačí přepnout pohled, byl příliš jistý; aktuální příčina nebyla ověřena.
- Zkontrolován import: `upload_traces.py` umí přehrát feedback přes `create_feedback(run_id=...)`, ale aktuální `langgraph-agent/traces/traces-2.json` obsahuje 0 běhů s neprázdným feedbackem. Import předpřipravených skóre z tohoto souboru tedy pozorovaná skóre nevysvětluje.
- Další diagnostika vyžaduje nastavení evaluátoru (zejména Threads vs. Runs/Traces) a jeho Logs. Dokumentace potvrzuje Logs jako místo pro kontrolu historie spuštění; z dosavadních screenshotů nelze odlišit problém nastavení od zobrazení výsledků.
- Kód ani služba nebyly změněny, upload nebyl opakován. Vyžádat screenshot nastavení nebo logů a pokračovat podle konkrétních výsledků.

## Session 8. 12. 2026 — ověření konfigurace evaluátoru ze screenshotu

- Screenshot Configure Evaluator potvrzuje název `sentiment`, Enabled, zdroj Production, Trigger On = Threads, sampling 100 %, model ChatAnthropic `claude-opus-5-5` a Boolean feedback. Viditelná část promptu odpovídá verzi 1 (tón).
- Sample data obsahuje naplněné `human_ai_pairs` i náhled `trajectory`; samotné zobrazení obou náhledů nedokazuje chybu mapování. Konec promptu a kompletní mapování nejsou na screenshotu vidět. Advanced je sbalené, idle time nebyl ověřen.
- Nastavení Threads ani vzorkování nevysvětluje chybějící Feedback. Doporučen další krok: vrátit se do projektové záložky Online Evaluators a otevřít Logs u sentiment. Nastavení nyní neměnit; pokud nebylo upraveno, editor lze zavřít přes Cancel.
- Příčina zůstává neověřená; kód, nastavení služby ani data nebyly změněny.

## Session 8. 12. 2026 — úspěšné evaluace potvrzené v Logs

- Screenshot Automation Logs for sentiment (1d) ukazuje v intervalu 18:10:00–18:11:01 deset záznamů se zelenou fajfkou: osm skóre 0.00 a dvě 1.00. Tím je doloženo úspěšné spuštění a vytvoření výsledků; nejde o pouhé čekání na evaluaci.
- Prázdný sloupec Feedback v Threads proto není důkaz selhání evaluátoru. Přesná příčina nezobrazení výsledků v tomto přehledu nebyla ověřena; funkční přístup k výsledkům je přes Logs a hodnocené řádky v Traces.
- Další krok: otevřít dvě konverzace se skóre 1.00 a jejich odůvodnění, porovnat klidný tón s úspěchem objednávky. Případná falešná pozitiva ručně potvrdit před přechodem na verzi 2; samotné skóre zatím jejich chybnost nedokazuje.
- Nastavení, kód ani nahraná data nebyly měněny. Není potřeba opakovat upload kvůli prázdnému přehledu Threads.

## Session 8. 12. 2026 — očekávané zobrazení nuly v Threads

- Uživatel chce dořešit chybějící skóre v Threads před pokračováním kurzu. Ověřena přímo sekce View feedback: https://docs.langchain.com/langsmith/threads#view-feedback. Dokumentace výslovně uvádí skóre ve sloupci Feedback tabulky Threads, tedy prázdné buňky nelze vydávat za očekávané chování.
- Screenshot Threads neukazuje ani nuly, ani jedničky; nejde o doložené speciální potlačení hodnoty 0. Logs potvrzují výsledky, příčina jejich chybějícího zobrazení není známa.
- Nejbližší krok: obnovit stránku Threads po dokončených evaluacích (Ctrl+R). Pokud zůstane prázdná, dál zkoumat načtení/zobrazení feedbacku; chyba UI či zpoždění jsou pouze hypotézy. Zatím nepřecházet automaticky k verzi 2 ani neopakovat upload.

## Session 8. 12. 2026 — přímé ověření LangSmith přes API

- Uživatel autorizoval vzdálené připojení a ověření. Browser/Computer Use hlásí nedostupný browser host a native pipe. Přes UI proto nebylo možné nic zkontrolovat ani změnit.
- Použit existující LangSmith klient a klíč z ignorovaného `.env`, bez výpisu klíče. První síťový dotaz sandbox zablokoval (WinError 10013); následné povolené dotazy mimo sandbox uspěly. Všechny operace vůči LangSmith byly pouze čtecí, žádné modelové volání ani upload nebyly spuštěny.
- Projekt `langslice-pizza-agent`: API potvrzuje 10 sentiment feedbacků, průměr 0.2, 8 nul a 2 jedničky, errors=0. Zdroj feedbacku je auto_eval s modelem `claude-opus-5-5`.
- Nové API `client.threads.query()` pro 7.–8. 12. vrací všech 10 nahraných vláken se skóre v `feedback_stats.sentiment.avg`, n=1 a `contains_thread_feedback=true`. Další tři starší vlastní konverzace v tomto širším časovém rozsahu feedback nemají. Prázdné buňky v uživatelově screenshotu tedy nelze vysvětlit chybějícími výsledky pro nahraná vlákna.
- Ověřeno přes API evaluátoru: `sentiment`, typ llm, správný projekt, `group_by=thread_id`, `variable_mapping={"human_ai_pairs":"human_ai_pairs"}`, trace_count=10. Dosavadní vykázaná útrata pravidla 0.149824 USD; kontrola sama evaluátor nespouštěla.
- Zjištěn nesoulad: projektový `feedback_stats.sentiment.contains_thread_feedback=false`, ale jednotlivé běhy a souhrny vláken mají true. Souvislost s prázdným sloupcem je hypotéza; bez UI nebo síťových odpovědí konkrétní stránky nebyla příčina prokázána.
- Čtení jednoho interního evaluačního běhu odkazovaného z feedbacku vrátilo NotFound; důvod nebyl určen. Samotné výsledky i slovní odůvodnění jsou přes feedback API dostupné. Kladné výsledky patří Rayovi a Meeře; soudce vysvětluje skóre klidným/přátelským tónem navzdory problému s objednávkou.
- Ověření skončilo bez změn nastavení či dat LangSmith. Přesná příčina a oprava zobrazení v prohlížeči zůstávají otevřené; kód projektu se neměnil. `git diff --check` prošel.

## Session 8. 12. 2026 — další postup po ověření API

- Doporučen krátký test zobrazení: v Threads provést tvrdé obnovení Ctrl+Shift+R; pokud Feedback zůstane prázdný, otevřít stejný projekt v anonymním okně a přihlásit se. Výsledek těchto kroků zatím není znám.
- Pokud skóre v anonymním okně uvidíme, problém je v původní relaci/prohlížeči. Pokud zůstanou prázdná, připravit hlášení LangSmith s doloženým rozdílem mezi UI a API, bez označení konkrétní neověřené příčiny za jistou.
- Podklady hlášení: evaluátor Threads, 100 %; Logs 10 úspěchů, 8× 0 a 2× 1; threads/query vrací skóre všech 10 vláken; sloupec Feedback v Threads je prázdný. Přiložit screenshoty, nikoli API klíč. Žádné hlášení nebylo odesláno.
- Evaluátor neměnit, traces znovu nenahrávat. Pokud uživatel zvolí pokračování kurzu, výsledky a odůvodnění lze číst přes Traces/Logs; aktuální priorita zůstává ověření zobrazení v UI.

## Uzavření session 8. 12. 2026 — předání na 9. 12.

- Uživatel potvrdil, že skóre v Threads stále nejsou vidět, a ukončil práci s pokračováním zítra. Diagnostika se dnes dál neprovádí. Přesná příčina prázdného Feedbacku zůstává otevřená; úspěšné evaluace a dostupnost skóre přes API jsou ověřené.
- Veškerý dnešní postup, opravy předchozích předpokladů, výsledky kontrol i zbývající kroky jsou v tomto souboru. Úvodní přehled a sekce „Kde pokračovat“ aktualizovány; starší záznamy ponechány jako historie tehdejších zjištění.
- Změněn pouze `stav.md`; kód agenta, evaluátor, nahraná data ani tajné údaje nebyly při diagnostice měněny. Žádné hlášení podpoře nebylo odesláno a verze 2 nebyla nasazena.
- Validace dokumentace: `git diff --check`. Stav uložen do lokálního commitu na `main`; push v této session není součástí uložení.

## Session 9. 12. 2026 — zobrazení feedbacku v Threads vyřešeno

- Ovládání prohlížeče (Claude in Chrome) tentokrát fungovalo; uživatel byl v LangSmith přihlášen. V UI se pouze četlo, nic se neměnilo.
- Projekt `langslice-pizza-agent` → Tracing → Threads: sloupec Feedback (úplně vpravo, je nutné posunout tabulku) zobrazuje `sentiment` u všech nahraných vláken. S rozsahem „Last 1 day“ bylo vidět 7 vláken, s „Last 7 days“ 14 vláken, z toho 10 nahraných se skóre: Ray a Meera 1.00, Sasha, Denise, Alina, Nadia, Cole, Tom, Dana a Owen 0.00. Čtyři vlastní konverzace z 3.–7. 12. skóre nemají (byly před založením evaluátoru). Souhrn v panelu Stats: Thread Feedback sentiment µ 0.20 — odpovídá API.
- Příčina včerejšího prázdného sloupce nebyla zjištěna. Nejpravděpodobnější je zpožděná agregace feedbacku na úrovni vláken v LangSmith, která se mezitím dopočítala; jde o hypotézu. Hlášení podpoře se neposílá.
- Kód, evaluátor ani data nebyly měněny. Dalším krokem je ruční posouzení konverzací Ray a Meera a verze 2 promptu.
