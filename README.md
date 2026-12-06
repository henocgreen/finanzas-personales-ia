# finanzas-personales-ia

Plantilla en español para llevar tus finanzas personales (gastos, presupuesto, inversiones y pendientes) en archivos de texto, con ayuda de un agente de IA como Claude Code o Codex.

> **English summary:** A Spanish-language template repo for personal finance tracking with AI coding agents (Claude Code, Codex). Plain-text files (CSV + Markdown) for expenses, monthly budget, investments and to-dos, plus an `AGENTS.md` with privacy rules: never store passwords, PINs or full card/account numbers, keep bank statements out of git, never invent figures.

## Cómo se usa

1. Pulsa **Use this template** (o clónalo) y crea tu copia **privada**. Tus finanzas no deben estar en un repositorio público.
2. Ábrelo con Claude Code o Codex.
3. Dicta tus movimientos en lenguaje normal, por ejemplo:

   > *"Gasté 250 en gasolina con la débito."*

   El agente lo anota en `finanzas/gastos.csv`, lo suma y te dice cómo vas contra tu presupuesto.

## Archivos

| Archivo | Para qué |
|---------|----------|
| `finanzas/gastos.csv` | Cada gasto o ingreso, una fila: fecha, tipo, monto, categoría, cuenta, nota |
| `finanzas/presupuesto.md` | Tope mensual por categoría |
| `finanzas/inversiones.md` | Qué tienes invertido, dónde y cuánto aportaste |
| `finanzas/estados-de-cuenta/` | PDFs o Excel del banco. Git los ignora: nunca se suben |
| `pendientes.md` | Pendientes personales, lo más urgente arriba |
| `AGENTS.md` | Reglas para el agente (privacidad, no inventar cifras) |

## Aviso

Nada de esto es asesoría financiera profesional.

## Licencia

[MIT](LICENSE)
