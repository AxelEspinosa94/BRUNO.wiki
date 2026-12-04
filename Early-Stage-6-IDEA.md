Quiero agregarle a BRUNO una interfaz de línea de comandos instalable, para usar los métodos numéricos desde la terminal (como `pytest` o `ruff`), además de la UI de Dash.

## Contexto
- La arquitectura es por capas: NumericalMethod → Constructor → Validator → Executor → Renderer → UIContract → Dash UI.
- Los métodos se registran en catálogos JSON (integración ya refactorizado; ODE dividido en IVP y BVP).
- Uso CI con pytest y el marcador `@pytest.mark.pending`, y trabajo con ramas dev → qa → main.

## Objetivo
Una CLI que sea **otra interfaz** sobre el mismo Executor, al mismo nivel que Dash. No debe duplicar lógica de validación ni de cálculo.

## Requisitos
1. **Entry point:** en `pyproject.toml`, `[project.scripts] bruno = "bruno.cli:app"`, con Typer.
2. **Generada desde el catálogo:** los comandos y parámetros salen de los catálogos JSON, para que un método nuevo aparezca en la CLI sin tocar `cli.py`.
3. **Comandos mínimos:**
   - `bruno list [modulo]`: módulos y métodos disponibles.
   - `bruno info <modulo> <metodo>`: parámetros, tipos, rangos válidos y una descripción.
   - `bruno run <modulo> <metodo> --param valor ...` o `--params archivo.yaml`.
   - `bruno serve [--port]`: levanta la UI de Dash.
4. **Salida:** `--format table|json|csv`. JSON y CSV deben poder encadenarse con otras herramientas (por ejemplo `| jq`) y no mezclar logs con resultados: los logs van a stderr.
5. **Errores:** reutilizar el Validator. Un parámetro inválido da un mensaje claro y código de salida 2; un fallo numérico (no converge, división entre cero) da código 1.
6. **Dependencias:** Dash como extra opcional (`pip install bruno[ui]`), para que instalar solo la CLI sea ligero. `bruno serve` debe avisar si falta el extra.
7. **Tests** con `typer.testing.CliRunner`: `list`, `info`, `run` con un método de cada módulo, parámetros inválidos y formatos de salida.
8. **Caso de demostración:** dejar un ejemplo de Lane-Emden resuelto desde la CLI en el README, por ejemplo `bruno run ivp <metodo> --params examples/lane_emden.yaml --format csv > lane_emden.csv`.

## Cómo quiero trabajarlo
- Primero revisa el estado actual del repo, en especial si el refactor a catálogos ya está en `dev` y qué módulos faltan por migrar. Si algún módulo no está en el catálogo, la CLI no debe depender de él todavía.
- Antes de escribir código, propónme el diseño: cómo se mapea el catálogo a comandos y opciones, y cómo se reutilizan Validator y Executor sin pasar por el UIContract.
- Luego divídelo en issues pequeños que pueda meter en el backlog.
