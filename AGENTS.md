# Instrucciones para agentes (Claude Code y Codex)

Repositorio privado de finanzas y pendientes personales del dueño.
Hablar siempre en español, claro y corto.

## Qué hay aquí

- `finanzas/gastos.csv`: cada gasto o ingreso, una fila (fecha, tipo, monto, categoría, cuenta, nota).
- `finanzas/presupuesto.md`: cuánto planea gastar el dueño por categoría cada mes.
- `finanzas/inversiones.md`: qué tiene invertido, dónde y cuánto aportó.
- `pendientes.md`: pendientes personales, lo más urgente arriba.

## Reglas

- Nunca guardar contraseñas, NIP, números completos de tarjeta o cuenta, ni
  tokens. De una tarjeta, solo los últimos 4 dígitos.
- Los estados de cuenta (PDF o Excel del banco) no se suben: van en
  `finanzas/estados-de-cuenta/`, que Git ignora. Solo se suben los
  movimientos ya pasados a `gastos.csv`.
- Si el repositorio es público, avisar al dueño y no anotar datos reales.
- No inventar cifras: si falta un dato, preguntarle al dueño.
- Montos en pesos mexicanos salvo que se indique otra moneda.
- Nada de esto es asesoría financiera profesional; al hablar de una
  inversión, decir siempre el riesgo.
- Al terminar un cambio: commit y push.
