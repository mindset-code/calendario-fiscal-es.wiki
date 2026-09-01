> 🇬🇧 **English first · 🇪🇸 Español más abajo**

# calendario-fiscal-es

A zero-dependency Python library that computes **Spanish tax filing deadlines**:
when a form's filing window opens, when it closes, and what the last day
actually is once weekends and public holidays have moved it.

The hard part of this problem is not arithmetic. It is knowing what the library
*cannot* know — your local holidays, next year's rules — and refusing to invent
it. That refusal is the design, and it is why there is an `AnioNoVerificado`
exception.

---

## Pages in this wiki

| Page | What you will find |
|---|---|
| [[How a deadline is computed]] | Business days, the Easter calculation, the direct-debit cut-off, and worked examples with real dates |
| [[Design decisions]] | Why the library refuses to extrapolate, why local holidays are your input, and why the CLI prints one line instead of a traceback |

Task-oriented documentation — installing, the CLI, integrating — lives in the
[`docs/`](https://github.com/mindset-code/calendario-fiscal-es/tree/main/docs)
folder. This wiki covers the *why*; `docs/` covers the *how*.

---

## What it computes

```mermaid
flowchart LR
    A["form + period + year<br/>(303, 1T, 2026)"] --> B[rule lookup]
    B --> C["nominal window<br/>01-04 → 20-04"]
    C --> D{"is the last day<br/>a business day?"}
    D -->|no| E["shift forward<br/>Ley 39/2015 art. 30.5"]
    D -->|yes| F[final deadline]
    E --> F
    F --> G["direct-debit cut-off<br/>= final − 5 days"]
```

---

## The honest summary

**What it does**

- Resolves the filing window for a form and period, e.g. **303, 1T of 2026 →
  opens 2026-04-01, closes 2026-04-20**, with a direct-debit cut-off of
  **2026-04-15**.
- Applies the business-day shift of art. 30.5 of Ley 39/2015: a deadline falling
  on a Saturday, Sunday or public holiday moves to the **next** business day.
  Worked example: form **347 for 2026** nominally ends on **2027-02-28**, which
  is a Sunday, so the real deadline is **2027-03-01**.
- Computes Easter (Meeus/Jones/Butcher) and therefore Good Friday, which moves
  every year — **Easter 2026 is 2026-04-05, Good Friday 2026-04-03**.
- Knows the **10 national holidays** of the year, including the four that art.
  37.2 of the Estatuto de los Trabajadores reserves so that they cannot be
  substituted.
- Lists every deadline of a tax year, and the ones coming up next.
- Ships a CLI (`plazo`, `ejercicio`, `proximos`, `modelos`, `autocomprobar`)
  with `--json` for piping into something else.

**What it does not do**

- **It does not know your local holidays.** Autonomous community and municipal
  holidays are not built in — you pass them with `--festivo`, repeatable. The
  library cannot know them and prefers you to say so rather than hand you a
  wrong date with an air of certainty.
- **It does not extrapolate to unverified years.** Ask for a year whose rules
  have not been checked against the official calendar and you get
  `AnioNoVerificado`, not a plausible guess.
- It does not file anything, does not connect to the AEAT, and is not tax advice.
  A deadline it returns is a computation, not a professional opinion.

**Verified.** 62 tests, 95 % statement coverage, `ruff` clean, and a CLI
self-check (`autocomprobar`) that recomputes a known case at runtime so a broken
install fails loudly instead of quietly returning wrong dates.

---
---

# 🇪🇸 Español

# calendario-fiscal-es

Biblioteca de Python **sin dependencias** que calcula **plazos tributarios
españoles**: cuándo se abre el plazo de un modelo, cuándo se cierra y cuál es de
verdad el último día una vez que fines de semana y festivos lo han desplazado.

Lo difícil de este problema no es la aritmética. Es saber qué *no* puede saber la
biblioteca —tus festivos locales, las reglas del año que viene— y negarse a
inventarlo. Esa negativa es el diseño, y es la razón de que exista la excepción
`AnioNoVerificado`.

---

## Páginas de esta wiki

| Página | Qué encontrarás |
|---|---|
| [[How a deadline is computed]] | Días hábiles, el cálculo de la Pascua, el corte de domiciliación y ejemplos con fechas reales |
| [[Design decisions]] | Por qué la biblioteca se niega a extrapolar, por qué los festivos locales los pones tú y por qué la CLI imprime una línea en vez de una traza |

La documentación de uso —instalación, CLI, integración— está en la carpeta
[`docs/`](https://github.com/mindset-code/calendario-fiscal-es/tree/main/docs).
Esta wiki cuenta el *porqué*; `docs/` cuenta el *cómo*.

---

## Qué calcula

```mermaid
flowchart LR
    A["modelo + periodo + ejercicio<br/>(303, 1T, 2026)"] --> B[búsqueda de la regla]
    B --> C["ventana nominal<br/>01-04 → 20-04"]
    C --> D{"¿el último día<br/>es hábil?"}
    D -->|no| E["desplazar adelante<br/>Ley 39/2015 art. 30.5"]
    D -->|sí| F[plazo definitivo]
    E --> F
    F --> G["corte de domiciliación<br/>= definitivo − 5 días"]
```

---

## El resumen honesto

**Lo que hace**

- Resuelve la ventana de presentación de un modelo y un periodo: por ejemplo
  **303, 1T de 2026 → se abre el 2026-04-01 y se cierra el 2026-04-20**, con
  corte de domiciliación el **2026-04-15**.
- Aplica el desplazamiento a día hábil del art. 30.5 de la Ley 39/2015: un plazo
  que cae en sábado, domingo o festivo pasa al **siguiente** día hábil. Ejemplo
  real: el modelo **347 de 2026** termina nominalmente el **2027-02-28**, que es
  domingo, así que el plazo real es el **2027-03-01**.
- Calcula la Pascua (Meeus/Jones/Butcher) y con ella el Viernes Santo, que se
  mueve cada año: **la Pascua de 2026 es el 2026-04-05 y el Viernes Santo el
  2026-04-03**.
- Conoce los **10 festivos nacionales** del año, incluidos los cuatro que el art.
  37.2 del Estatuto de los Trabajadores reserva como no sustituibles.
- Lista todos los plazos de un ejercicio y los que vienen a continuación.
- Trae una CLI (`plazo`, `ejercicio`, `proximos`, `modelos`, `autocomprobar`)
  con `--json` para encadenarla con otra cosa.

**Lo que no hace**

- **No conoce tus festivos locales.** Los autonómicos y municipales no están
  incorporados: se los pasas tú con `--festivo`, repetible. La biblioteca no
  puede saberlos y prefiere que se lo digas antes que devolverte una fecha
  equivocada con aire de certeza.
- **No extrapola a ejercicios no verificados.** Si pides un año cuyas reglas no
  se han contrastado con el calendario oficial, obtienes `AnioNoVerificado` y no
  una conjetura verosímil.
- No presenta nada, no se conecta con la AEAT y no es asesoramiento fiscal. Un
  plazo que devuelve es un cálculo, no una opinión profesional.

**Verificado.** 62 pruebas, 95 % de cobertura de sentencias, `ruff` limpio y una
autocomprobación en la CLI (`autocomprobar`) que recalcula un caso conocido en
tiempo de ejecución, para que una instalación rota falle de forma ruidosa en
lugar de devolver fechas equivocadas en silencio.
