# rtexd: guion directo de reel al estilo de Nei

[![Mapa de los videos de INEMA](guia/assets/banner-es.jpg)](https://inematds.github.io/rtexd/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

rtexd es una skill de **guion**, no un motor de video. Recibe un tema o una opinión de Nei y escribe el texto hablado de un reel que una persona sin conocimientos técnicos entiende a la primera, siguiendo una lógica en tres tiempos:

1. **La novedad**: qué se lanzó y qué permite hacer (quien nunca oyó hablar del tema lo entiende antes de la crítica).
2. **El problema concreto**: por qué parece atractivo, el giro y la consecuencia en la vida de quien mira (causa → efecto).
3. **La salida práctica**: qué puede hacer la persona y un próximo paso, cerrando con la postura o la pregunta.

Nació el 29/11/2026, de una crítica de Nei: un guion sobre las apps de Claude terminó siendo una lista técnica. La crítica, el texto original y el texto aprobado están en [references/estilo-nei.md (en portugués)](references/estilo-nei.md). Las reglas están en [SKILL.md (en portugués)](SKILL.md).

Este repositorio también guarda el **mapa de los sistemas de video de INEMA**: qué hace cada uno, sus etapas y dónde entran las revisiones (abajo).

## 📖 Guía de uso

Guía completa (el mapa de los 8 sistemas, con el flujo animado de cada uno y las comprobaciones): **https://inematds.github.io/rtexd/guia/es/**

🎬 Video: se agrega a la guía cuando se publique el explicativo.

## Cómo empezar

Abre Claude Code o Codex en una carpeta tuya y pega:

> Lee el repositorio https://github.com/inematds/rtexd (el README.es.md, el SKILL.md y la carpeta references). Después pregúntame qué video quiero hacer, qué tengo a mano (idea, opinión, enlace, proyecto, video de referencia) y si quiero un video a la vez o todos los días. Dime, en lenguaje simple, cuál de los ocho sistemas del mapa sirve, qué etapas tiene y por qué comprobaciones va a pasar el video. Si solo quiero el texto hablado, escríbelo ahora siguiendo el SKILL.md de rtexd: la novedad, el problema concreto en mi vida y la salida práctica, separando opinión de hecho. No instales ni cambies nada en mi computadora antes de que yo diga que sí.

Dónde descargar: no hay instalador. El repositorio es https://github.com/inematds/rtexd.

## Cuánto cuesta

La guía, el mapa y rtexd son gratuitos. Para escribir el guion hablado, necesitas la suscripción de Claude o de ChatGPT, y el uso gasta el límite del plan. El video es opcional: seis de los ocho sistemas usan HeyGen, que se paga aparte. Revisa los precios en los sitios oficiales.

- **🧠 IA:** Lee el mapa, indica el sistema, escribe el guion hablado, verifica los hechos y revisa la claridad. Todo eso gasta el límite de tu plan.
- **⚙️ Programa, sin IA:** rtexd no trae programa: son solo textos con reglas. Descargar la carpeta y leer la guía no gasta IA.
- **🔌 Servicio externo:** rtexd no llama a ninguna. Si quieres video con avatar, HeyGen es un servicio externo y gasta crédito.

## Qué incluye el kit

Este kit te ayuda a elegir cuál de los ocho sistemas de video de INEMA va con tu idea y a escribir el guion hablado de un video corto que cualquier persona entiende a la primera. Para eso, recibes lo siguiente:

**Lo que tu IA usa para indicar el sistema y escribir**

- **[Mapa de los ocho sistemas de video](README.es.md)**: muestra qué entra y qué sale de cada sistema, las etapas y los controles; tu IA lo lee e indica cuál le sirve a tu video.
- **[Receta del guion hablado (en portugués)](SKILL.md)**: orienta a la IA para contar qué hay de nuevo, cuál es el problema en la vida de la persona y qué hacer, en tono de conversación.
- **[Reglas de revisión (en portugués)](SKILL.md)**: piden separar la opinión de los hechos, buscar la fuente oficial y revisar la claridad; lo que falta confirmar queda como pendiente.

**Lo que viene incluido**

- **[Ejemplo real de estilo (en portugués)](references/estilo-nei.md)**: muestra un texto criticado, el guion hablado original y la versión aceptada, con el aviso de qué corregir antes de publicar.
- **[Orientación para convertirlo en video (en portugués)](SKILL.md)**: explica cómo llevar el guion hablado a otro sistema de video, sin cambiar el texto a la fuerza; el kit no arma el video.

---

## Instalación técnica

- Requisito previo: Claude Code o Codex. rtexd es solo texto (`SKILL.md` + `references/`), sin dependencias.
- Instalar como skill en Claude Code: `git clone https://github.com/inematds/rtexd ~/projetos/rtexd && ln -s ~/projetos/rtexd ~/.claude/skills/rtexd`.
- Usar: `/rtexd <tema>`.
- Pruebas: no hay suite; la comprobación es la revisión de claridad y la verificación de hechos descritas en el `SKILL.md`.

## Dónde está y cómo se carga

- Proyecto: `~/projetos/rtexd` (repo `inematds/rtexd`). La carpeta entera es la skill (`SKILL.md` en la raíz).
- Claude Code: `~/.claude/skills/rtexd` → enlace a esta carpeta.
- Bot v3: `~/projetos/openpcbotv3/skills/rtexd` → enlace a esta carpeta. El catálogo acepta enlaces desde el v3 3.44.25. Un cambio aquí solo aparece en el bot después de que el servicio se reinicie.

## El proceso, de principio a fin

🧠 = sesión con Nei · ⚙️ = script · 🤖 = `claude -p`

| # | Paso | Comando / qué pasa | Quién |
|---|---|---|---|
| 1 | Pedido | `/rtexd <tema>` en Claude Code, o `use a skill rtexd: <tema>` en el v3 | 🧠 |
| 2 | Lectura | El agente lee `SKILL.md` y `references/estilo-nei.md` | 🧠 |
| 3 | Texto hablado | Lo escribe: novedad → problema concreto → salida práctica → postura o pregunta | 🧠 |
| 4 | Verificación de hechos | Separa opinión de hecho. El precio, el plan y el funcionamiento sin conexión se comprueban en una fuente oficial, y lo que falte queda como pendiente | 🧠 |
| 5 | Revisión de claridad | La persona tiene que poder responder: qué se lanzó, cuál es el problema para mí, qué hago | 🧠 |
| 6 | Entrega | Guion en `~/projetos/output/rtexd-<tema>/roteiro.txt`. rtexd se detiene aquí si el pedido es solo texto | 🧠 |
| 7 | Video (opcional) | El texto entra en un motor que ya existe: explicavideos v2 (predeterminado), o r7ex/rtex cuando ese sea el formato pedido | 🧠 ⚙️ |

---

# Mapa de los sistemas de video de INEMA

## Los ocho, lado a lado

| Sistema | Qué es | Entrada | Salida | Avatar | Quién lo activa |
|---|---|---|---|---|---|
| **rtexd** | Solo el guion: novedad → problema → salida | Tema u opinión | Texto hablado | Ninguno (el video sale de otro motor) | Nei |
| **r7ex** | Reel viral en 7 etapas de gatillo, con acabado de noticiero | Tesis fuerte | 9:16, 40–50 s | Nei real (HeyGen) | Nei (sesión o `/r7ex` en inemaccbot) |
| **rtex** | Reel de "N piezas": gancho, prueba, problema, los pasos del método, salvedad, máxima, pregunta de opinión | Tema con método | 9:16, 60–90 s | Nei real (HeyGen) | Nei (sesión o `/rtex`) |
| **rtexjp** | El esqueleto de rtex, ilustrado en azul marino, local y gratis | Tema → `roteiro.json` | 9:16 | Nei ilustrado + voz local | Nei (sesión o `/rtexjp`) |
| **refazvideo** | Rehace un video de un tercero como un explicativo propio, sin citar la fuente | Asunto + URL de la referencia | Explicativo con las pantallas de la referencia | Nei real (HeyGen) | Nei (sesión) |
| **explicavideos** | Video explicativo de un proyecto, guía o noticia, con material real y capítulos | Fuente, proyecto o enlace | 16:9 y/o 9:16, incluso largo | Nei real (HeyGen) | Nei (sesión o `/explicavideo`) y el radar-oportunidades |
| **radar-viral** | 5 radares de nicho (finanzas, salud, derecho, contabilidad, fútbol): qué dijeron los canales más grandes, con fuente | Videos de los canales del nicho | 1 video 9:16 por día por nicho; 16:9 largo el fin de semana | Nei real (HeyGen); si falla, foto + voz local | Timer, solo |
| **eventosextremos** | Alerta climática en "sala de crisis": mapa 3D con datos reales y la fuente en pantalla | INMET, satélite, Open-Meteo, videos del día | 9:16 corto (lives10 + Instagram/TikTok) | Nei real (HeyGen); si falla, versión solo mapa | Timer, 6 rondas por día |

Repositorios: [r7ex](https://github.com/inematds/r7ex) · [rtex](https://github.com/inematds/rtex) · [rtexjp](https://github.com/inematds/rtexjp) · [refazvideo](https://github.com/inematds/refazvideo) · [explicavideos](https://github.com/inematds/explicavideos) · radar-viral = [finviral](https://github.com/inematds/finviral), [saudeviral](https://github.com/inematds/saudeviral), [advviral](https://github.com/inematds/advviral), [contaviral](https://github.com/inematds/contaviral), [futviral](https://github.com/inematds/futviral) (el orquestador `radar-viral` es local) · [eventosextremospub](https://github.com/inematds/eventosextremospub).

## El flujo común: 8 fases

Todos siguen las mismas 8 fases. Cambian la entrada, el formato y las revisiones que tiene cada uno. El lazo punteado es el nuevo intento; todo intento tiene un límite.

```mermaid
flowchart TD
  E["1. La entrada<br/>tema, link, video o el reloj"] --> F["2. El texto hablado<br/>investigación y guion"]
  F --> C["3. Revisión antes del gasto<br/>validador y crítico"]
  C -- "reprobó: corrige (hasta 3)" --> F
  C --> A["4. El avatar<br/>estudio HeyGen o voz local"]
  A --> V["5. La espera y el vigía<br/>timer cada 5 min; continua"]
  V --> M["6. El montaje<br/>imágenes, subtítulos, sonido, render"]
  M --> Q{"7. ¿Pasó la<br/>revisión final?"}
  Q -- "No" --> R["Registra la falla<br/>corrige y monta de nuevo"]
  R -.-> M
  R -- "superó el límite" --> L["Se detiene y avisa en v3<br/>(--retomar)"]
  Q -- "Sí" --> P["8. Fila del canal y redes<br/>YouTube, INEMA.FREE, Instagram/TikTok"]
  P --> H["Historial y notas<br/>revisor-nota, FALHAS, lecciones"]
```

### Dónde están los intentos

| Fase | Quién reintenta | Cuántas veces | Al superar el límite |
|---|---|---|---|
| 3 | Validador de la ficha (`checar`) | hasta 3 correcciones | el pedido se detiene en el bot |
| 3 | Crítico (`producao/rodadas_critico.py`, `TETO_RODADAS = 3`) | hasta 3 rondas | sigue la mejor versión sin bloqueo (`saida: sugestao`) o se detiene |
| 5 | Descarga del avatar (explicavideos, `bot/avatar.sh`) | 4, con 5 min entre sí | falla de la fase `avatar` |
| 5 | Espera del avatar (r7ex, `TETO_AVATAR_H = 6`) | revisa cada 5 min | 6 h → `parado` + aviso en v3 |
| 5 | Vigía `continua` (`~/projetos/wifi/continua`) | 2 por paso; espera hasta 8 h | 🟥 FALHOU en v3 |
| 6 | Montaje (r7ex `producao.py`, `TENTATIVAS, ESPERA_S = 2, 600`) | 2, a los 10 y 20 min | `parado` + aviso |
| 6 | Build estricto (explicavideos) | hasta 5 | falla de la fase `visual` |
| 7 | Revisor que dio error (r7ex) | hasta 3 | `parado`; un rechazo lo detiene al instante |
| 7 | QA viral (explicavideos, `bot/entrega.sh`) | desde la 3ª, nota ≥ 6 publica | publica y envía 🔵 al v3 |
| 8 | Fila del canal (`fila/fila.py`, `MAX_TENTATIVAS = 2`) | 2 | ítem en `erro` |

En inemaccbot cada fase tiene `max_tentativas: 1`: el bot no repite fases enteras, los intentos quedan dentro de las etapas de arriba. De `parado` solo se sale con `producao.py --retomar <pasta>`.

## Los dos bots

**inemaccbot** (`~/projetos/inemaccbot`): recibe `/r7ex`, `/rtex`, `/rtexjp`, `/explicavideo` y ejecuta las fases del `flow.json` de cada repo.

```mermaid
flowchart TD
  T["Pedido en Telegram<br/>/r7ex, /rtex, /rtexjp, /explicavideo"] --> AU["Solo chat autorizado<br/>(ALLOWED_CHAT_IDS)"]
  AU --> FL["Se vuelve flujo<br/>fases de flow.json, estado en SQLite"]
  FL --> FI["Fase ficha: claude -p<br/>guion, validador, crítico"]
  FI --> PR["Fase producción: timer<br/>avatar, espera, montaje, revisor"]
  PR --> Q{"¿Pasó las<br/>revisiones?"}
  Q -- "No" --> R["Reintenta<br/>dentro de la etapa"]
  R -.-> FI
  R -- "límite" --> L["❌ falló en la fase X<br/>el flujo se detiene"]
  Q -- "Sí" --> EN["Video en v3<br/>y fila del canal"]
  EN --> TE["Terminé en el chat"]
  TE --> H["Historial: revisor-nota,<br/>producao.log, base de datos"]
```

**openpcbotv3** (`~/projetos/openpcbotv3`, 3.44.25): conversa, recibe los videos listos y los avisos de todos los sistemas.

```mermaid
flowchart TD
  M["Mensaje en Telegram<br/>(panel, HTTP o cron)"] --> FQ["Fila de la conversación<br/>cancela, une o separa"]
  FQ --> RO["Enrutador (modelo local)<br/>directo o agente"]
  RO --> MO["Motor y esfuerzo<br/>config/agentes-ia.yaml"]
  MO --> AG["Agente: claude -p o codex<br/>con skills"]
  AG --> Q{"¿Declaró<br/>RESULT?"}
  Q -- "No" --> R["Repite 1 vez<br/>solo si un hook bloqueó"]
  R -.-> AG
  R -- "límite" --> L["❌ Job falló<br/>en el chat"]
  Q -- "Sí" --> EN["Respuesta en el chat<br/>de origen"]
  EN --> H["Historial y aprendizaje<br/>memoria y vault"]
```

v3 no tiene crítico ni revisor propio: las revisiones están en los sistemas de video.

## Las etapas de cada uno

**rtexd** (7 pasos): pedido → lee la skill → escribe el texto hablado → verificación de hechos → revisión de claridad → entrega el texto → (si se pide video) pasa el texto a un motor.

**r7ex** (12 pasos): pedido → investigación de hechos y de ganchos que funcionan en el tema → ficha (gancho, 7 partes, paneles) → validador de la ficha → crítico viral → OK del avatar y entrada en producción → envío al estudio HeyGen → espera del avatar → montaje (portada de Codex, imágenes, capturas, ritmo, render, QA) → revisor → entrega en el v3 y en la cola → el timer publica en el canal.

**rtex** (15 pasos): pedido → investigación y fuentes con fecha → guion (`roteiro.json`) → validador → crítico → OK del avatar → estudio → capturas reales → portada impactante → vista previa sin avatar (opcional) → avatar y ritmo → escena y render → QA → revisor independiente → entrega (v3 + cola); los comentarios no exigen respuesta.

**rtexjp** (14 pasos): pauta → guion → validador → aprobación del guion → poses del avatar ilustrado (una sola vez) → dibujos que falten → captura real de la fuente → voz local + tiempos por palabra → escena → vista previa → render → mezcla de audio → QA + control de belleza → revisor → publicar (v3 + cola).

**refazvideo** (12 pasos): descarga y transcribe la referencia → ve el video en hojas de cuadros → toma las capturas → guion → storyboard para Nei ("pode fazer", es decir, "adelante") → configura explicavideos → avatar en el estudio → render v1 (sincroniza el habla) → visual v2 → render v2 estricto → revisa la hoja de cuadros → entrega (v3 y/o YouTube).

**explicavideos** (por el bot, 4 fases): B1 entiende el pedido, reúne el material, escribe la llamada y el plan → B2 controles del plan y de la llamada → B3 visual que ejecuta el plan + control del visual → B4 render por formato, sonido, QA viral y publicación. Por sesión: fuente → guion → avatar con OK → render v1 → visual v2 → render final → idiomas.

**radar-viral** (6 pasos por nicho): recolección y transcripción local de los videos del nicho → `claude -p` escribe la base con fragmentos literales, el guion y la descripción → validador (`checar.py`) → avatar en el estudio (o foto + voz local) → render del escenario con la fuente en cada escena → entrega en la cola del x3, que publica en el horario del canal. El fin de semana sale también el video largo 16:9.

**eventosextremos** (10 pasos): el timer lanza la ronda → recolección de la fuente (INMET, satélite, pronóstico o videos del día) → `claude -p` escribe el guion, la escena y la versión solo mapa → controles de tono → avatar (o queda la versión mapa) → YouTube lives10 → v3 → Instagram + TikTok (solo con avatar) → git → limpieza de los videos con más de 10 días.

## Revisiones, validaciones y críticos (la etapa aparte)

Son cuatro tipos de comprobación, en momentos distintos. La regla que vale para todos: **quien escribió no revisa**, y lo que bloquea es distinto de lo que solo sugiere.

| Tipo | Cuándo | Quién lo hace | Qué revisa | ¿Bloquea? |
|---|---|---|---|---|
| **Validador** | Justo después del guion, antes de gastar avatar | Script (cero tokens) | Reglas fijas del formato: tamaño, gancho, fuente, palabras prohibidas, CTA | Sí. Si lo rechaza, vuelve al guion |
| **Crítico** | Después del validador, todavía antes del avatar | IA (`claude -p`) con nota por bloque | Si el guion atrapa: fuerza del gancho, de la tesis, de cada parte | Sí, por nota mínima, hasta 3 rondas; después sale marcado como sugerencia |
| **QA técnico** | Después del render | Script + hoja de cuadros | Pantalla vacía, video detenido, texto cortado, sonido, duración | Sí |
| **Revisor independiente** | Al final, antes de entregar | Una IA nueva (nunca la que escribió) o Nei | El video terminado como espectador: ¿dejaría de deslizar? ¿lo entiende? | Aprueba, aprueba con sugerencia o detiene con el motivo |

Dónde tiene cada sistema cada una:

| Sistema | Validador | Crítico | OK de Nei | QA técnico | Revisor |
|---|---|---|---|---|---|
| **rtexd** | — | — | Opcional | — | Revisión de claridad + verificación de hechos, separadas |
| **r7ex** | `checar`: 7 partes, 620–900 caracteres, gancho válido, titular ≤ 6 palabras | Nota por parte: gancho ≥ 8, promedio ≥ 7,5 | `APROVADO_HEYGEN` (el `/r7ex` ya cuenta) | Hoja de cuadros en el montaje | Revisor visual: aprueba, aprueba con sugerencia o detiene |
| **rtex** | `checar`: gancho, prueba ≤ 20 s, "no es tu culpa", un solo tema | Tesis ≥ 8, promedio ≥ 7,2, ningún bloque < 6 | `APROVADO_HEYGEN` (el `/rtex` ya cuenta) | `qa` + hoja de 16 cuadros | Revisor independiente con la hoja + `qa.json` |
| **rtexjp** | `checar` | — | Aprobación del guion (en la sesión) | `qa` + control de belleza + contact sheet | `claude -p` con nota de 0 a 10 de "¿dejaría de deslizar?" |
| **refazvideo** | Render v2 estricto | — | Storyboard: "pode fazer" | Hoja de 11 cuadros (rostro ajeno, texto cortado) | — |
| **explicavideos** | Controles del plan, de la llamada y del visual | Crítico de la llamada (bloquea desde el 28/11); el del gancho todavía en modo sombra | El `/explicavideo` cuenta como OK | `qa_tecnico` (pantalla vacía, detenida, temblorosa) | `qa_viral`: 3 lecturas del atractivo en los primeros 3 segundos, puede rechazar |
| **radar-viral** | `checar.py`: cada fragmento existe en la transcripción, números escritos en palabras, CTA, "no es una recomendación"; si rechaza dos veces → no sale | — | — (automático) | — | — |
| **eventosextremos** | Controles de tono: "tú", sin "sigue el canal", sin la palabra muerte, < 3 min | — | — (automático) | — | — |

Lo que muestra la tabla: los motores que funcionan a pedido de Nei (r7ex, rtex, rtexjp, explicavideos) tienen las cuatro capas. Los automáticos (radar-viral, eventosextremos) dependen del validador y de la fuente en pantalla. Todo rechazo de un revisor, y toda crítica de Nei, queda registrado en `~/projetos/wifi/revisor-falhas.md` mediante `revisor-nota.py`.
