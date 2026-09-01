> 🇬🇧 **English first · 🇪🇸 Español más abajo**

# How a deadline is computed

Four steps, in this order. Each one can change the answer, and skipping any of
them is how off-by-one-day errors get into production.

---

## Step 1 — The nominal window

Each form and period has a rule: a start date and an end date expressed as
day-and-month. `303` for `1T` opens on 1 April and closes on 20 April. This is
the part everyone already knows, and it is the only part that is pure lookup.

The rules live in `REGLAS`, keyed by form. `ModeloDesconocido` is raised for a
form that is not there; `PeriodoNoAplicable` for a period that does not apply to
that form (asking for `1T` of an annual form, for instance).

---

## Step 2 — Is the last day a business day?

A day is not a business day if it is a Saturday, a Sunday, a national holiday,
or a holiday **you supplied**.

The national holidays are computed per year, not hard-coded as a list of dates,
because two of them move: **Good Friday** depends on Easter, which is computed
with the Meeus/Jones/Butcher algorithm. For 2026:

| | |
|---|---|
| Easter Sunday 2026 | **2026-04-05** |
| Good Friday 2026 | **2026-04-03** |
| National holidays in 2026 | **10** |

Four of those ten are reserved by art. 37.2 of the Estatuto de los Trabajadores
and cannot be substituted by a regional government. The rest can be moved, which
is one more reason the library does not pretend to know your local calendar.

---

## Step 3 — Shift forward, never backward

Art. 30.5 of [Ley 39/2015](https://www.boe.es/buscar/act.php?id=BOE-A-2015-10565)
is explicit: when the last day of a period falls on a non-business day, the
period is understood to be extended to **the next business day**. Forward. Never
back.

The library applies this by repeatedly calling `siguiente_habil()` until it
lands on a business day, so a deadline falling on a Friday holiday followed by a
weekend lands on the Monday, not on the Saturday.

**Worked example — form 347, financial year 2026.** The nominal deadline is
**28 February 2027**. That is a **Sunday**. The real deadline is therefore
**1 March 2027**. A naive implementation that only checked Saturdays, or that
only shifted by one day without re-checking, would get this wrong.

---

## Step 4 — The direct-debit cut-off

If you want the payment taken by direct debit, the filing has to be in earlier
than the final deadline — `DIAS_DOMICILIACION` days earlier. The library exposes
this as a separate date rather than folding it into the deadline, because they
are genuinely different dates and confusing them costs a late payment.

| Case | Filing deadline | Direct-debit cut-off |
|---|---|---|
| 303, 1T 2026 | 2026-04-20 | **2026-04-15** |
| Renta, FY 2025 | 2026-06-30 | **2026-06-25** |

Forms without direct debit report no cut-off at all, rather than a date you
should not rely on. Which forms allow it is in `CON_DOMICILIACION`.

---

## Worked examples you can check

These are all asserted in the test suite, so they are not illustrations — they
are the actual output.

| Form | Period | Nominal | Real deadline | Why it moved |
|---|---|---|---|---|
| 303 | 1T 2026 | 2026-04-20 | 2026-04-20 | Monday, no shift |
| 111 | 4T 2026 | — | **2027-01-20** | falls on a business day |
| 303 | 4T 2026 | — | **2027-01-30** | falls on a business day |
| 347 | 2026 | 2027-02-28 | **2027-03-01** | 28 Feb 2027 is a Sunday |

The Renta campaign for financial year 2025 runs **2026-04-08 → 2026-06-30**,
with the direct-debit cut-off on **2026-06-25**.

---

## The three exceptions

| Exception | Raised when | What you should do |
|---|---|---|
| `ModeloDesconocido` | The form is not in the rule table | Check `modelos` for the list; do not assume it is supported |
| `PeriodoNoAplicable` | The period does not apply to that form | e.g. a quarter asked of an annual form |
| `AnioNoVerificado` | The year's rules have not been verified against the official calendar | Verify them and add them; do not guess |

All three are `ValueError` subclasses. The CLI catches them and prints **one
line to stderr with exit code 2** — not a traceback, because a traceback from a
command-line tool is a bug report aimed at the wrong person.

---
---

# 🇪🇸 Español

# Cómo se calcula un plazo

Cuatro pasos, en este orden. Cada uno puede cambiar la respuesta, y saltarse
cualquiera de ellos es la forma habitual de colar un error de un día en
producción.

---

## Paso 1 — La ventana nominal

Cada modelo y periodo tiene una regla: una fecha de inicio y otra de fin
expresadas como día y mes. El `303` del `1T` se abre el 1 de abril y se cierra
el 20 de abril. Esta es la parte que todo el mundo ya sabe, y la única que es
consulta pura.

Las reglas viven en `REGLAS`, indexadas por modelo. `ModeloDesconocido` se lanza
para un modelo que no está; `PeriodoNoAplicable`, para un periodo que no le
corresponde a ese modelo (pedir el `1T` de un modelo anual, por ejemplo).

---

## Paso 2 — ¿El último día es hábil?

Un día no es hábil si es sábado, domingo, festivo nacional o festivo **que hayas
aportado tú**.

Los festivos nacionales se calculan por año, no están escritos como una lista de
fechas fijas, porque dos de ellos se mueven: el **Viernes Santo** depende de la
Pascua, que se calcula con el algoritmo de Meeus/Jones/Butcher. Para 2026:

| | |
|---|---|
| Domingo de Pascua 2026 | **2026-04-05** |
| Viernes Santo 2026 | **2026-04-03** |
| Festivos nacionales en 2026 | **10** |

Cuatro de esos diez están reservados por el art. 37.2 del Estatuto de los
Trabajadores y no puede sustituirlos una comunidad autónoma. El resto sí se
pueden mover, que es una razón más para que la biblioteca no finja conocer tu
calendario local.

---

## Paso 3 — Se desplaza hacia adelante, nunca hacia atrás

El art. 30.5 de la [Ley 39/2015](https://www.boe.es/buscar/act.php?id=BOE-A-2015-10565)
es explícito: cuando el último día del plazo sea inhábil, se entenderá prorrogado
al **primer día hábil siguiente**. Hacia adelante. Nunca hacia atrás.

La biblioteca lo aplica llamando a `siguiente_habil()` repetidamente hasta caer
en un día hábil, de modo que un plazo que cae en un viernes festivo seguido de
fin de semana termina en el lunes, no en el sábado.

**Ejemplo real — modelo 347, ejercicio 2026.** El plazo nominal termina el **28
de febrero de 2027**, que es **domingo**. El plazo real es, por tanto, el **1 de
marzo de 2027**. Una implementación ingenua que solo mirase los sábados, o que
desplazase un día sin volver a comprobar, fallaría aquí.

---

## Paso 4 — El corte de domiciliación

Si quieres que el pago se cargue por domiciliación, la presentación tiene que
entrar antes del plazo definitivo: `DIAS_DOMICILIACION` días antes. La
biblioteca lo expone como fecha aparte en lugar de mezclarlo con el plazo,
porque son fechas realmente distintas y confundirlas cuesta un recargo.

| Caso | Fin de plazo | Corte de domiciliación |
|---|---|---|
| 303, 1T 2026 | 2026-04-20 | **2026-04-15** |
| Renta, ejercicio 2025 | 2026-06-30 | **2026-06-25** |

Los modelos sin domiciliación no informan de ningún corte, en vez de dar una
fecha en la que no deberías confiar. Qué modelos la admiten está en
`CON_DOMICILIACION`.

---

## Ejemplos que puedes comprobar

Todos están fijados en la batería de pruebas, así que no son ilustraciones: son
la salida real.

| Modelo | Periodo | Nominal | Plazo real | Por qué se movió |
|---|---|---|---|---|
| 303 | 1T 2026 | 2026-04-20 | 2026-04-20 | lunes, no se desplaza |
| 111 | 4T 2026 | — | **2027-01-20** | cae en día hábil |
| 303 | 4T 2026 | — | **2027-01-30** | cae en día hábil |
| 347 | 2026 | 2027-02-28 | **2027-03-01** | el 28-02-2027 es domingo |

La campaña de Renta del ejercicio 2025 va del **2026-04-08 al 2026-06-30**, con
corte de domiciliación el **2026-06-25**.

---

## Las tres excepciones

| Excepción | Cuándo se lanza | Qué deberías hacer |
|---|---|---|
| `ModeloDesconocido` | El modelo no está en la tabla de reglas | Mira `modelos` para ver la lista; no des por hecho que está soportado |
| `PeriodoNoAplicable` | El periodo no le corresponde a ese modelo | p. ej. pedir un trimestre de un modelo anual |
| `AnioNoVerificado` | Las reglas de ese ejercicio no se han contrastado con el calendario oficial | Verifícalas y añádelas; no lo adivines |

Las tres heredan de `ValueError`. La CLI las captura e imprime **una sola línea
por stderr con código de salida 2** —no una traza—, porque una traza en una
herramienta de línea de comandos es un informe de error dirigido a la persona
equivocada.
