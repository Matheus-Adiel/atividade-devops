# Codebase Research: `atividade-devops` (loja)

## High-level summary

This repository is a small Python project named `loja` (version `0.1.0`, requires Python >=3.10) representing a small online store codebase (`README.md:1-18`, `pyproject.toml:1-13`). The package provides two domain behaviors: (1) sales reporting that aggregates order totals by day from Unix timestamps (`loja/relatorio.py:1-21`) and (2) discount calculation with validation (`loja/descontos.py:1-8`). A CLI entry point (`python -m loja`) reads a JSON orders file (defaulting to `dados/pedidos.json`) and prints daily totals formatted as BRL-like values (`loja/__main__.py:1-23`, `dados/pedidos.json:1-5`).

The test suite contains 5 tests across two files: 3 tests for discount behavior and 3 tests for sales-by-day reporting (`tests/test_descontos.py:1-17`, `tests/test_relatorio.py:1-30`). Tooling/configuration is minimal: `ruff` lint rules (`E`, `F`, `I`, line length 100) and pytest `testpaths=["tests"]` are configured in `pyproject.toml` (`pyproject.toml:6-13`); runtime/dev dependencies are listed as `pytest>=8` and `ruff>=0.6` (`requirements.txt:1-2`). The repository currently contains no GitHub Actions workflow and no `Dockerfile` (top-level listing shows `README.md`, `ENUNCIADO.md`, `DIAGNOSTICO.md`, `pyproject.toml`, `requirements.txt`, `dados/`, `loja/`, `tests/`; no `.github/` or `Dockerfile` present). Git history contains a single commit: `a544738 Initial commit` on `main`.

## Repository structure (as present)

- `loja/` — Python package (`loja/__init__.py:1`)
  - `loja/__init__.py` — package docstring only (`loja/__init__.py:1`)
  - `loja/__main__.py` — CLI entry point for `python -m loja` (`loja/__main__.py:1-23`)
  - `loja/descontos.py` — discount rule (`loja/descontos.py:1-8`)
  - `loja/relatorio.py` — sales report/date bucketing logic (`loja/relatorio.py:1-21`)
- `tests/` — pytest tests (`tests/__init__.py` empty)
  - `tests/test_descontos.py` — discount tests (`tests/test_descontos.py:1-17`)
  - `tests/test_relatorio.py` — report tests (`tests/test_relatorio.py:1-30`)
- `dados/pedidos.json` — sample order data used by default CLI run (`dados/pedidos.json:1-5`)
- `pyproject.toml` — project metadata + ruff/pytest config (`pyproject.toml:1-13`)
- `requirements.txt` — dependency list (`requirements.txt:1-2`)
- `README.md` — local run instructions and project context (`README.md:1-18`)
- `ENUNCIADO.md` — assignment instructions (mentions creating `.github/workflows/ci.yml` and a root `Dockerfile` as tasks) (`ENUNCIADO.md:1-57`)
- `DIAGNOSTICO.md` — diagnosis template with required section headings (`DIAGNOSTICO.md:1-24`)
- `.gitignore` — ignores Python caches, venv, and `.env` (`.gitignore:1-5`)

## Detailed findings by component/area

### 1. Package metadata and tooling configuration

- Project metadata declares `name = "loja"`, `version = "0.1.0"`, `requires-python = ">=3.10"` (`pyproject.toml:1-4`).
- Ruff is configured with `line-length = 100` and lint rule selection `["E", "F", "I"]` (`pyproject.toml:6-10`).
- Pytest is configured to discover tests under `tests` (`pyproject.toml:12-13`).
- `requirements.txt` lists `pytest>=8` and `ruff>=0.6` (`requirements.txt:1-2`).
- `README.md` documents local commands: `ruff check .`, `pytest`, and `python -m loja` (report from `dados/pedidos.json`) (`README.md:8-17`).

### 2. CLI entry point (`python -m loja`)

- Module docstring states usage as `python -m loja [caminho/para/pedidos.json]` (`loja/__main__.py:1-4`).
- Imports: `json`, `sys`, `pathlib.Path`, and `vendas_por_dia` from `loja.relatorio` (`loja/__main__.py:6-10`).
- Default data file path is computed as `Path(__file__).resolve().parent.parent / "dados" / "pedidos.json"` (`loja/__main__.py:12`).
- `main()` selects CLI arg 1 as path when provided, otherwise uses `ARQUIVO_PADRAO` (`loja/__main__.py:15-16`).
- It reads the JSON file as UTF-8 text and parses it with `json.loads(...)` (`loja/__main__.py:17`).
- It iterates over `vendas_por_dia(pedidos).items()` and prints each line as `"{dia}  R$ {total / 100:>10.2f}"` (centavos converted to a decimal display with 2 places, right-aligned width 10) (`loja/__main__.py:18-19`).
- The module executes `main()` under the `__main__` guard (`loja/__main__.py:22-23`).

### 3. Sales report logic (`loja.relatorio`)

- Module docstring: "Relatórios de vendas da loja." (`loja/relatorio.py:1`).
- Imports: `defaultdict` from `collections` and `datetime` from `datetime` (`loja/relatorio.py:3-4`).

#### `data_do_pedido(criado_em: int) -> str`
- Docstring states it returns the date (`AAAA-MM-DD`) on which the order enters the report, and that `criado_em` is the order instant in seconds since Unix epoch as recorded by the payment system (`loja/relatorio.py:7-12`).
- Implementation: `datetime.fromtimestamp(criado_em).date().isoformat()` (`loja/relatorio.py:13`).
- The conversion uses `datetime.fromtimestamp(...)` without an explicit timezone argument (`loja/relatorio.py:13`).

#### `vendas_por_dia(pedidos: list[dict]) -> dict[str, int]`
- Docstring states it sums order values (in centavos) by day, in date order (`loja/relatorio.py:16-17`).
- Implementation builds a `defaultdict(int)` named `totais` (`loja/relatorio.py:18`).
- For each order, it reads `pedido["criado_em"]` and `pedido["valor_centavos"]`, buckets by `data_do_pedido(...)`, and accumulates the cent value (`loja/relatorio.py:19-20`).
- Returns `dict(sorted(totais.items()))`, producing a dict ordered by date key (`loja/relatorio.py:21`).

### 4. Discount logic (`loja.descontos`)

- Module docstring: "Regras de desconto." (`loja/descontos.py:1`).
- `apply_discount(valor_centavos: int, percentual: int) -> int` docstring states it applies a percentage discount (0 to 100) and rounds down (`loja/descontos.py:4-5`).
- Validation: raises `ValueError("percentual deve estar entre 0 e 100")` when `percentual` is outside `0 <= percentual <= 100` (`loja/descontos.py:6-7`).
- Calculation: returns `valor_centavos * (100 - percentual) // 100` (integer floor division) (`loja/descontos.py:8`).

### 5. Tests

#### `tests/test_descontos.py`
- Imports `pytest` and `apply_discount` (`tests/test_descontos.py:1-3`).
- `test_desconto_simples`: asserts 10% off 10000 centavos yields 9000 (`tests/test_descontos.py:6-7`).
- `test_desconto_arredonda_para_baixo`: asserts 10% off 999 centavos yields 899 (`tests/test_descontos.py:10-11`).
- `test_percentual_invalido` is parametrized with `-1` and `101` and asserts `ValueError` is raised (`tests/test_descontos.py:14-17`).

#### `tests/test_relatorio.py`
- Imports `datetime, timezone` and `vendas_por_dia` (`tests/test_relatorio.py:1-3`).
- Helper `instante(ano, mes, dia, hora, minuto=0)` builds a UTC datetime (`tzinfo=timezone.utc`) and returns its Unix timestamp as `int` seconds; docstring says "Instante em UTC, no formato gravado pelo sistema de pagamentos." (`tests/test_relatorio.py:6-8`).
- `test_pedidos_no_meio_do_dia_somam_no_mesmo_dia`: two orders on 2026-03-10 15:00 and 18:00 UTC (same calendar day in the constructed inputs) sum to 3500 for `2026-03-10` (`tests/test_relatorio.py:11-16`).
- `test_pedido_feito_a_noite_conta_no_dia_da_loja`: constructs an instant as `instante(2026, 3, 2, 1, 30)` (2026-03-02 01:30:00 UTC per the helper) with comment "Pedido feito às 22h30 do dia 1º de março no horário da loja." and expects the report bucket `2026-03-01` with value 4990 (`tests/test_relatorio.py:19-22`).
- `test_dias_saem_em_ordem`: provides orders on 2026-03-12 then 2026-03-11 and asserts keys are emitted in ascending date order (`["2026-03-11", "2026-03-12"]`) (`tests/test_relatorio.py:25-30`).

### 6. Sample data (`dados/pedidos.json`)

- The file contains a JSON array of 3 objects, each with `criado_em` (Unix seconds) and `valor_centavos` (`dados/pedidos.json:1-5`).
- Records present:
  - `{"criado_em": 1772377200, "valor_centavos": 12990}` (`dados/pedidos.json:2`) — corresponds to `2026-03-01 15:00:00+00:00` (UTC).
  - `{"criado_em": 1772407800, "valor_centavos": 4990}` (`dados/pedidos.json:3`) — corresponds to `2026-03-01 23:30:00+00:00` (UTC).
  - `{"criado_em": 1772460000, "valor_centavos": 25900}` (`dados/pedidos.json:4`) — corresponds to `2026-03-02 14:00:00+00:00` (UTC).

(UTC conversions shown above are derived from the stored epoch values.)

## Cross-component connections and data flow

1. **CLI report flow (runtime path):** `python -m loja` executes `loja/__main__.py` (`loja/__main__.py:22-23`) -> `main()` resolves input path (CLI arg or default `dados/pedidos.json`) (`loja/__main__.py:12-16`) -> reads/parses JSON orders (`loja/__main__.py:17`) -> calls `loja.relatorio.vendas_por_dia(pedidos)` (`loja/__main__.py:10,18`) -> prints formatted per-day totals (`loja/__main__.py:18-19`).

2. **Report aggregation flow (library path):** `vendas_por_dia()` iterates orders and delegates date extraction to `data_do_pedido()` for each `criado_em` timestamp, accumulates `valor_centavos` into a `defaultdict(int)`, then returns a date-sorted dict (`loja/relatorio.py:16-21`).

3. **Discount flow (library-only in current code):** `apply_discount()` is implemented in `loja/descontos.py` and covered by tests (`loja/descontos.py:4-8`, `tests/test_descontos.py:6-17`). No import/use of `apply_discount` appears in `loja/__main__.py` or `loja/relatorio.py` (based on current source files).

4. **Test-to-code mapping:** `tests/test_relatorio.py` imports and exercises `vendas_por_dia` directly (not via CLI) (`tests/test_relatorio.py:3,16,22,30`). `tests/test_descontos.py` imports and exercises `apply_discount` directly (`tests/test_descontos.py:3,7,11,17`).

## Repository-state observations relevant to documented assignment materials

- `README.md` states the store operates on Campina Grande local time and that finance closes the daily cash register by that calendar (`README.md:3-4`).
- `ENUNCIADO.md` describes an assignment to create `.github/workflows/ci.yml` (with jobs named exactly `lint`, `test`, `build`) and a root `Dockerfile` that runs `python -m loja`, without changing `loja/` or `tests/` (`ENUNCIADO.md:15-33`). As of the current working tree, no `.github/workflows/ci.yml` and no `Dockerfile` are present.
- `DIAGNOSTICO.md` is a template with required section headings: `## Agente e modelo`, `## Trecho do log entregue ao agente`, `## Causa apontada pelo agente`, `## A causa estava certa?`, `## Correção aplicada` (`DIAGNOSTICO.md:6-24`).
- `.gitignore` excludes `__pycache__/`, `.pytest_cache/`, `.ruff_cache/`, `.venv/`, `.env` (`.gitignore:1-5`).
- Git history (local): single commit `a544738 (HEAD -> main, origin/main, origin/HEAD) Initial commit`.
