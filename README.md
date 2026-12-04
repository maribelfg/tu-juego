# Tu juego

Un juego de parejas (memory) con las cartas que quieras, hecho por tu asistente en un par de minutos. Eliges un tema
(tu trabajo, algo que estés aprendiendo, la Navidad) y tu asistente escribe las cartas: dos iguales o dos que van
juntas, como una palabra y su definición. Te da un solo archivo que se juega en el móvil y en el ordenador.

Es el **día 8 del calendario de adviento de [Cardan School](https://www.cardanschool.com/adviento?utm_source=tu-juego&utm_medium=readme&utm_campaign=adviento-2026)**.

## Cómo se usa

Pega esto en tu asistente (Claude, ChatGPT, Claude Code, Codex…):

> Haz mi juego de parejas siguiendo github.com/CardanSchool/tu-juego

Te hace dos preguntas, el tema y cómo son las parejas, y te da tu juego. Si tu asistente enseña páginas en el chat,
juegas ahí mismo; si trabaja en tu ordenador, te lo deja en una carpeta `mi-juego`.

Para ver cómo es sin preguntas, abre [`juego.html`](juego.html) en tu navegador: trae un juego de ejemplo, «Palabras
de la IA».

## Qué hay

| Archivo | Qué es |
|---|---|
| `AGENTS.md` | Las instrucciones que sigue tu asistente |
| `juego.html` | El juego, con unas cartas de ejemplo. Tu asistente solo cambia el bloque `JUEGO` |
| `test/` | Los tests: `npm test`, sin dependencias (Node 18 o superior) |

## Tu privacidad

El juego no carga nada de internet ni envía nada. Tu récord se guarda solo en tu navegador.

## Mejóralo tú

Es de código abierto. Pega en tu asistente «Quiero proponer una mejora a Tu juego» y te ayuda a preparar el *pull
request* paso a paso, sin enviar nada sin tu OK. Ideas: modo de dos jugadores, niveles, sonidos. Lo que se acepta,
en [`CONTRIBUTING.md`](CONTRIBUTING.md).

Licencia MIT.
