> 🇬🇧 **English first · 🇪🇸 Español más abajo**

# Design decisions

A deadline library has an unusual failure mode: **when it is wrong, it still
looks right**. It returns a well-formed date. Nothing crashes. You find out in
July, from a surcharge.

Every decision below is shaped by that.

---

## 1. It refuses to extrapolate

Ask for a tax year whose rules have not been checked against the official
calendar and you get `AnioNoVerificado`.

The alternative is obvious and tempting: the rules barely change, so carry last
year's forward and return a date. It would be right most of the time.

**Why not.** "Right most of the time" is exactly the failure mode described
above. A caller who receives a date has no way to tell a verified one from an
extrapolated one, and will not think to ask. An exception is annoying in a way
that gets fixed; a plausible wrong date is comfortable in a way that does not.

**The cost.** You have to add each year explicitly. That is the point.

---

## 2. Local holidays are your input, not our guess

Autonomous community and municipal holidays are not built in. You pass them with
`--festivo`, repeatable, or as a parameter.

**Why.** There are seventeen autonomous communities and thousands of
municipalities, each publishing its own calendar annually, and a municipal
holiday is enough to move a deadline. A library that shipped a partial list
would be wrong for most users while looking authoritative to all of them. As the
source comment puts it: the library cannot know it, and prefers you to say so
rather than hand you a wrong date with an air of certainty.

**The cost.** The out-of-the-box answer accounts for national holidays only. That
is stated plainly everywhere it matters, rather than buried.

---

## 3. Holidays are computed, not tabulated

The national holidays are derived per year — Easter via Meeus/Jones/Butcher,
Good Friday from Easter — instead of being a hard-coded list of dates.

**Why.** A table of dates silently expires. The year after the last row, it
either raises a `KeyError` in the wrong place or, worse, falls through to a
default. Computing them means the answer for 2035 is as trustworthy as the one
for 2026, and the four holidays reserved by art. 37.2 of the Estatuto de los
Trabajadores are marked as such because they are the only ones that cannot be
moved.

---

## 4. The direct-debit cut-off is a separate field

It would be simpler to return one date. The cut-off is `DIAS_DOMICILIACION` days
before the deadline, so callers could subtract it themselves.

**Why not.** Because "the deadline" means two different things depending on how
you are paying, and a single field forces every caller to remember which one
they are holding. Forms that do not allow direct debit report **no cut-off at
all**, rather than a computed date that would be meaningless.

---

## 5. The CLI prints one line, not a traceback

`ModeloDesconocido`, `PeriodoNoAplicable` and `AnioNoVerificado` are caught in
`main()` and reported as a single line on stderr with **exit code 2**.

**Why.** A traceback is a message addressed to whoever wrote the library. The
person running `calendario-fiscal plazo 303 1T 2026` is not that person. Exit
code 2 (rather than 1) distinguishes "you asked for something that does not
exist" from a genuine crash, which matters when the tool is inside a script.

---

## 6. All three exceptions inherit from `ValueError`

So that `except ValueError` in existing code keeps working, and callers who want
to distinguish them still can.

---

## 7. `autocomprobar` recomputes a known case at runtime

The CLI has a subcommand that recalculates a hand-written known case — 303, 1T
2026: opens 2026-04-01, closes 2026-04-20, direct debit 2026-04-15 — and fails
if it does not match.

**Why.** Tests prove the code was right on the machine that ran CI. They prove
nothing about the copy that was installed on yours, from a wheel, possibly
partially. `autocomprobar` is the one check that runs where the problem would
actually be, and CI uses it too: a job installs the built wheel and runs it
**from another directory, without the source alongside**, which is the only way
to catch a missing `py.typed` or a broken console-script entry point.

---

## 8. Zero dependencies

`datetime` is enough. Nothing else is imported, so the library imposes no
version constraints on the system it lands in — which for a component meant to
sit inside somebody else's accounting software is the whole point.

---
---

# 🇪🇸 Español

# Decisiones de diseño

Una biblioteca de plazos tiene un modo de fallo poco común: **cuando se
equivoca, sigue pareciendo correcta**. Devuelve una fecha bien formada. No falla
nada. Te enteras en julio, por un recargo.

Todas las decisiones de abajo salen de ahí.

---

## 1. Se niega a extrapolar

Si pides un ejercicio cuyas reglas no se han contrastado con el calendario
oficial, obtienes `AnioNoVerificado`.

La alternativa es evidente y tentadora: las reglas casi no cambian, así que
arrastra las del año pasado y devuelve una fecha. Acertaría casi siempre.

**Por qué no.** «Acertar casi siempre» es exactamente el modo de fallo de
arriba. Quien recibe una fecha no tiene forma de distinguir una verificada de una
extrapolada, y no se le va a ocurrir preguntarlo. Una excepción molesta de una
manera que se acaba arreglando; una fecha equivocada verosímil es cómoda de una
manera que no.

**El coste.** Hay que añadir cada ejercicio explícitamente. Esa es la idea.

---

## 2. Los festivos locales los pones tú, no los adivinamos nosotros

Los autonómicos y municipales no están incorporados. Se pasan con `--festivo`,
repetible, o como parámetro.

**Por qué.** Hay diecisiete comunidades autónomas y miles de municipios, cada uno
publicando su calendario cada año, y un festivo municipal basta para mover un
plazo. Una biblioteca que trajera una lista parcial estaría equivocada para la
mayoría de la gente mientras aparenta autoridad ante toda ella. Como dice el
comentario del código: la biblioteca no puede saberlo y prefiere que lo digas tú
antes que devolverte una fecha equivocada con aire de certeza.

**El coste.** La respuesta de fábrica solo tiene en cuenta los festivos
nacionales. Eso se dice claramente en todos los sitios donde importa, en vez de
quedar escondido.

---

## 3. Los festivos se calculan, no se tabulan

Los nacionales se derivan por año —la Pascua con Meeus/Jones/Butcher y de ahí el
Viernes Santo— en vez de estar escritos como lista fija de fechas.

**Por qué.** Una tabla de fechas caduca en silencio. El año siguiente a la última
fila, o lanza un `KeyError` en el sitio equivocado o, peor, cae en un valor por
defecto. Calcularlos hace que la respuesta para 2035 sea tan fiable como la de
2026, y los cuatro festivos que reserva el art. 37.2 del Estatuto de los
Trabajadores se marcan como tales porque son los únicos que no se pueden mover.

---

## 4. El corte de domiciliación es un campo aparte

Sería más simple devolver una sola fecha. El corte está `DIAS_DOMICILIACION`
días antes del plazo, así que quien llame podría restarlo.

**Por qué no.** Porque «el plazo» significa dos cosas distintas según cómo vayas
a pagar, y un solo campo obliga a todo el mundo a recordar cuál de las dos tiene
en la mano. Los modelos que no admiten domiciliación no informan de **ningún
corte**, en lugar de una fecha calculada que no significaría nada.

---

## 5. La CLI imprime una línea, no una traza

`ModeloDesconocido`, `PeriodoNoAplicable` y `AnioNoVerificado` se capturan en
`main()` y se informan como una sola línea por stderr con **código de salida 2**.

**Por qué.** Una traza es un mensaje dirigido a quien escribió la biblioteca.
Quien ejecuta `calendario-fiscal plazo 303 1T 2026` no es esa persona. El código
2 (en lugar del 1) distingue «has pedido algo que no existe» de un fallo real,
cosa que importa cuando la herramienta va dentro de un script.

---

## 6. Las tres excepciones heredan de `ValueError`

Para que un `except ValueError` que ya existiera siga funcionando, y para que
quien quiera distinguirlas pueda hacerlo.

---

## 7. `autocomprobar` recalcula un caso conocido en tiempo de ejecución

La CLI tiene un subcomando que recalcula un caso escrito a mano —303, 1T de
2026: se abre el 2026-04-01, se cierra el 2026-04-20, domiciliación el
2026-04-15— y falla si no coincide.

**Por qué.** Las pruebas demuestran que el código estaba bien en la máquina que
ejecutó la CI. No demuestran nada sobre la copia que se instaló en la tuya,
desde una rueda, quizá a medias. `autocomprobar` es la única comprobación que se
ejecuta donde estaría el problema de verdad, y la CI también lo usa: hay un
trabajo que instala la rueda construida y la ejecuta **desde otro directorio,
sin el código fuente al lado**, que es la única forma de detectar un `py.typed`
que falta o un punto de entrada roto.

---

## 8. Cero dependencias

Con `datetime` basta. No se importa nada más, así que la biblioteca no impone
restricciones de versión al sistema donde aterrice — que para un componente
pensado para vivir dentro del software contable de otra persona es justo la
gracia.
