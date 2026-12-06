---
name: senangwebs
description: Entry-point skill for the SenangWebs family of 26 vanilla JavaScript UI libraries (senangwebs-animations through senangwebs-zero, globals SWA–SWZ, data-swa-* through data-swz-* attributes). Use it whenever you build with, debug, or change any senangwebs-* package. It tells you which library fits a task and links to that library's own SKILLS.md.
---

# SenangWebs Skills

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta traducción se ha realizado con ayuda de traducción automática. El [README en inglés](README.md) es la fuente de referencia. Los ejemplos de código y los identificadores de la API se conservan sin cambios.

Esta es la habilidad principal para todas las bibliotecas SenangWebs. No repite los detalles de la API. Te ayuda a elegir la biblioteca correcta, luego te envía a la propia `SKILLS.md` de esa biblioteca, que es la referencia autorizada.

<a id="how-to-use-this-skill"></a>
## Cómo usar esta habilidad

1. **Encuentra la biblioteca.** Utilice el nombre del paquete (`senangwebs-*`), el`SWM`, `SWN`, ...), el prefijo del atributo (`data-swm-*`), o el prefijo CSS (`swm-`). Si usted está comenzando con una tarea, ver [Elige por tarea](#choose-by-task).
2. **Abre su `SKILLS.md`** de la [catálogo](#library-catalog). Solo cargue las habilidades que necesita.
3. **Sigue esa habilidad.** Cuando difiere de la [convenciones compartidas](#shared-conventions) abajo, la biblioteca `SKILLS.md` gana.

<a id="naming-scheme"></a>
## Sistema de denominación

Hay una biblioteca para cada letra del alfabeto, y cada prefijo es `sw` más la primera letra del nombre de la biblioteca:

| Las piezas | El patrón | Ejemplo (modelos) |
|---|---|---|
| Paquete / repo | `senangwebs-<name>` | `senangwebs-modals` |
| Nombre corto / global | `SW` + primera letra | `SWM` |
| Los atributos de HTML | `data-sw<letter>-*` | `data-swm-btn` |
| Clasificaciones de CSS | `sw<letter>-*` | `.swm-overlay` |
| Eventos del DOM | `sw<letter>:<event>` | `swn:open`, `swe:tick`, `swf:change` |
| Archivos Dist | `dist/sw<letter>.js`, `.min.js`, `.css` | `dist/swm.js` |

Las excepciones se enumeran en la sección [Cúnidas peculiaridades](#known-quirks).

<a id="library-catalog"></a>
## Catálogo de bibliotecas

Cada célula **Skill** enlaza a la `SKILLS.md` de esa biblioteca en GitHub.

| La llave | La biblioteca | Entrada / global | Usalo para | Habilidad |
|---|---|---|---|---|
| A | Animaciones | `SWA.init()` | Animación de los elementos mientras se desplazan hacia la vista, utilizando atributos de datos | [SKILLS.md](https://github.com/a-hakim/senangwebs-animations/blob/main/SKILLS.md) |
| B | Comprar | `SWB.refresh()` | Una tienda de WhatsApp: catálogos de productos, carros, filtración, varias tiendas, caja | [SKILLS.md](https://github.com/a-hakim/senangwebs-buy/blob/main/SKILLS.md) |
| C | Un chatbot | `new SWC.SenangWebsChatbot()` | Un chatbot web que responde por palabra clave, a través de una IA compatible con OpenRouter, o ambos | [SKILLS.md](https://github.com/a-hakim/senangwebs-chatbot/blob/main/SKILLS.md) |
| D | Deck | `new SWD()` | Presentaciones de diapositivas de HTML, Markdown o JSON, con temas, transiciones y exportación | [SKILLS.md](https://github.com/a-hakim/senangwebs-deck/blob/master/SKILLS.md) |
| E | La época | `new SWE()` | Cuenta regresiva a una fecha, temporizadores de duración y relojes en vivo | [SKILLS.md](https://github.com/a-hakim/senangwebs-epoch/blob/main/SKILLS.md) |
| F | Cuadro | `new SWF()` | Una amigable con el tacto carousel/slider con autoplay y puntos de ruptura | [SKILLS.md](https://github.com/a-hakim/senangwebs-frame/blob/main/SKILLS.md) |
| G | Galería | `new SWG()` | Una caja luminosa de imágenes accesible con títulos y keyboard/swipe navegación | [SKILLS.md](https://github.com/a-hakim/senangwebs-gallery/blob/main/SKILLS.md) |
| H | El rebaño | `new SWH()` | Un administrador de pestañas que carga páginas en iframes a pedido y recuerda pestañas abiertas | [SKILLS.md](https://github.com/a-hakim/senangwebs-herd/blob/master/SKILLS.md) |
| I | Indicador | `new SWI()` | Listas HTML búsquedables y paginadas construidas a partir de JSON | [SKILLS.md](https://github.com/a-hakim/senangwebs-index/blob/master/SKILLS.md) |
| J | Yot | `SWJ.init()` | Botones de hacer clic en copiar con copied/failed retroalimentación | [SKILLS.md](https://github.com/a-hakim/senangwebs-jot/blob/main/SKILLS.md) |
| K | El horno | `new SWK()` | Un editor de modelado 3D construido en Three.js (formas, transformaciones, exportación a GLTF/GLB/STL) | [SKILLS.md](https://github.com/a-hakim/senangwebs-kiln/blob/master/SKILLS.md) |
| L | Carga | sólo auto-inicio | Una pantalla de carga de página completa (spinner, pulso o imagen) | [SKILLS.md](https://github.com/a-hakim/senangwebs_loading/blob/main/SKILLS.md) |
| M | Los módulos | `SWM.createModal()` | Diálogos modales con su propio contenido, definidos en marcado o JS | [SKILLS.md](https://github.com/a-hakim/senangwebs-modals/blob/main/SKILLS.md) |
| N | Notificaciones | `new SWN()` | Alerta, confirmación e instrucciones de diálogo, brindes y colas basadas en promesas | [SKILLS.md](https://github.com/a-hakim/senangwebs-notices/blob/main/SKILLS.md) |
| O | Uno de ellos. | `new SWO()` | Un live incrustable HTML/CSS/JS editor con una vista previa en caja de arena y una consola | [SKILLS.md](https://github.com/a-hakim/senangwebs-one/blob/master/SKILLS.md) |
| P | Fotobooth | `new SWP()` | Un editor de imágenes del navegador con capas, modos de mezcla, herramientas y filtros | [SKILLS.md](https://github.com/a-hakim/senangwebs-photobooth/blob/master/SKILLS.md) |
| Q | Quiz | `SWQ.init()` | Quizes con 5 tipos de preguntas, 3 modos de retroalimentación y temporizadores | [SKILLS.md](https://github.com/a-hakim/senangwebs-quiz/blob/main/SKILLS.md) |
| R | Rollo | `new SWR()` | Una alimentación de medios vertical y deslizante al estilo de carretes o pantalones cortos | [SKILLS.md](https://github.com/a-hakim/senangwebs-roll/blob/master/SKILLS.md) |
| S | La historia | `new SWS()` | Novelas visuales: escenas, personajes y diálogo de máquina de escribir | [SKILLS.md](https://github.com/a-hakim/senangwebs-story/blob/master/SKILLS.md) |
| T | Recorrido | `new SWT.Tour()` | Visitas virtuales de 360° (A-Frame), más un editor visual sin código | [SKILLS.md](https://github.com/a-hakim/senangwebs-tour/blob/master/SKILLS.md) |
| U | Despliegue | `new SWU()` | Un visor y editor de diagramas de flujo JSON que se mantiene sincronizado con el texto en bruto | [SKILLS.md](https://github.com/a-hakim/senangwebs-unfold/blob/master/SKILLS.md) |
| V | Versículo | `data-swv-player` (Componente del marco A) | Los controles de jugadores en tercera persona A-Frame/WebXR Escenas | [SKILLS.md](https://github.com/a-hakim/senangwebs-verse/blob/main/SKILLS.md) |
| W | Tablero blanco | `SWW.init()` | Tabla blanca digital para dibujo vectorial, con capas y exportación | [SKILLS.md](https://github.com/a-hakim/senangwebs-whiteboard/blob/master/SKILLS.md) |
| X | Experiencia | `new SWX()` | Juegos basados en redes, tutoriales y rompecabezas de estilo Sokoban | [SKILLS.md](https://github.com/a-hakim/senangwebs-xperience/blob/master/SKILLS.md) |
| Y | Producción | `SWY.initBarChart()` … | Gráficos de barras, pasteles y líneas sin dependencias | [SKILLS.md](https://github.com/a-hakim/senangwebs-yield/blob/main/SKILLS.md) |
| Z | Cero | `new SWZ()` | Accesorios que destacan partes de la página paso a paso | [SKILLS.md](https://github.com/a-hakim/senangwebs-zero/blob/master/SKILLS.md) |

<a id="extra-skill-files"></a>
### Archivos de habilidades adicionales

Senangwebs-tour también tiene guías más detalladas para agentes:

- [Presentación general de la arquitectura](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/architecture.md): cómo el espectador (`SWT.Tour`) y el editor se ajustan
- [Creación y configuración del tour](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/tour_creation.md): el formato JSON para los tours
- [Desarrollo del editor](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/editor_development.md): cómo cambiar o ampliar el editor visual

<a id="choose-by-task"></a>
## Elige por tarea

| Necesitas... | Utilización |
|---|---|
| Un diálogo que muestra su propio marcador o contenido | **Los módulos** (M) |
| `alert` / `confirm` / `prompt` sustituciones, brindes o resultados esperados | **Notificaciones** (N) |
| Un cargador de página completa que permanece hasta que la página se haya cargado | **Carga** (L) |
| Elementos que se animan mientras se desplaza | **Animaciones** (A) |
| Un botón de copia a clipboard | **Yot** (J) |
| Un paso a paso de tu propia interfaz de usuario | **Cero** (Z). Esto es *no* Tour. |
| Un recorrido panorámico a 360° de un lugar | **Recorrido** (T). Esto no es cero. |
| Un carrusel horizontal de diapositivas | **Cuadro** (F) |
| Una caja de luz para hacer clic en la imagen | **Galería** (G) |
| Una alimentación de deslizamiento vertical de pantalla completa | **Rollo** (R) |
| Una presentación de diapositivas | **Deck** (D) |
| Una historia interactiva con diálogo ramificado | **La historia** (S) |
| Una lista búsquedable y paginada de JSON | **Indicador** (I) |
| Gráficos | **Producción** (Y) |
| Una forma de ver o editar una estructura JSON como un gráfico | **Despliegue** (U) |
| Cuenta regresiva, temporizadores o relojes | **La época** (E) |
| Una tienda que verifica por WhatsApp | **Comprar** (B) |
| Un widget de chat, con guión o respaldado por IA | **Un chatbot** (C) |
| Un cuestionario o evaluación | **Quiz** (Q) |
| Varias páginas en pestañas dentro de una cáscara | **El rebaño** (H) |
| Un campo de juego en vivo | **Uno de ellos.** (O) |
| Edición de imágenes | **Fotobooth** (P) |
| Dibujo, diagrama o tabla blanca a mano libre | **Tablero blanco** (W) |
| Modelado en 3D | **El horno** (K) |
| Un paseo 3D/WebXR Avatar | **Versículo** (V) |
| A 2D tile/grid juego o rompecabezas | **Experiencia** (X) |

<a id="shared-conventions"></a>
## Convenciones compartidas

Estas reglas se aplican a todas las bibliotecas a menos que su propio `SKILLS.md` diga lo contrario.

<a id="workflow"></a>
### Flujo de trabajo

- Cada biblioteca tiene su propio repositorio Git (`github.com/a-hakim/senangwebs-<name>`). Trabaja, ejecuta comandos y compromete dentro de ese repositorio, un repositorio a la vez.
- Antes de editar, lea `README.md`, `package.json` y los archivos fuente que tocará. Corresponde con el estilo existente. Las bibliotecas no utilizan ningún marco. La mayoría están escritas en vanilla JS; Cero y Uno están escritos en TypeScript.
- Las ramas predeterminadas difieren: algunos repositorios utilizan `main` y otros usan `master`. El GitHub enlaza en el punto del catálogo a la derecha.

<a id="compatibility"></a>
### Compatibilidad

- Mantenga la API documentada compatible hacia atrás: atributos HTML, firmas de método, nombres de exportación, nombres de eventos, clases CSS y nombres de archivos dist.
- Cuando la API pública o el comportamiento cambie, actualice `README.md` y la `SKILLS.md` de esa biblioteca también, y mantenga los ejemplos copiable-pesteable.

<a id="build-and-release"></a>
### Construir y liberar

- `dist/` es el artefacto publicado. Ejecutar `npm run build` después de cualquier cambio de fuente o CSS.
- Algunas bibliotecas también tienen controles de paquetes como `check:package`, `verify:package`, `test:package` o `npm pack --dry-run`. Ejecutarlos cuando toque puntos de entrada o `package.json`.
- Nunca publiques en npm automáticamente.

<a id="testing"></a>
### Pruebas

- **Pregunte antes de ejecutar pruebas de unidad** en cualquier biblioteca, a menos que el usuario ya lo haya permitido en esta sesión. Esto incluye scripts que llaman a las pruebas, como `prepublishOnly`, `check` o `release`. Cada uno `SKILLS.md` termina con esta regla.
- ejecuta los comandos en la sección **Validation** de la biblioteca `SKILLS.md`.
- Compruebe las bibliotecas de renderización por ojo en un navegador, porque una construcción que pasa no demuestra que dibujen nada:
  - Horno (canvas WebGL)
  - Fotobooth y Tabla Blanca (2D lienzo)
  - Tour y versos (Escenas de A-Frame)
  - Una (previsión de iframe y consola)
  - Roll (reproducción de vídeo y toque)

<a id="security"></a>
### Seguridad

- Construye DOM dinámico con `createElement` / `textContent`, y use oyentes delegados en lugar de manipuladores en línea.
- Opciones que aceptan HTML (`html: true`, `data-swm-content-mode="html"`, `data-swz-tour`, Jot estados de atributos, y así sucesivamente) sólo tomar contenido de confianza. El texto simple es el seguro por defecto.
- Deck y Chatbot desinfectan HTML con DOMPurify. Mantenga eso en su lugar.
- Solo permita las URL de `http`/`https` donde los datos del usuario se conviertan en un enlace (ver `isSafeUrl()` de Buy).
- Mantenga las claves de API reales en el servidor (Chatbot).

<a id="lifecycle"></a>
### Ciclo de vida

- La mayoría de las bibliotecas se inicia automáticamente desde su `data-sw*` Container en DOM listo. Para el contenido añadido posteriormente, utilizar `refresh()` / `init()` / `autoInit()` para revisar la página.
- `destroy()` debe eliminar todos los oyentes, temporizadores, observadores, marcos de animación y recursos WebGL que se crearon. Cuando la biblioteca lo documenta, `destroy()` es idempotente y el elemento puede ser iniciado de nuevo después.

<a id="shared-dependency"></a>
### Dependencia compartida

- Los iconos provienen de `@bookklik/senangstart-icons`. Buy and Gallery copian los pocos iconos que usan en su propia fuente, y Kiln, One, Photobooth, Tour y Whiteboard dependen del paquete o agruparlo. Mantenga la atribución cuando agregue iconos.

<a id="known-quirks"></a>
## Las peculiaridades conocidas

No quites esto. Son un comportamiento documentado, y algunos sólo existen para que el código más antiguo siga funcionando.

- **Experiencia** lee sus rastros y atributos de posicionamiento como `data-swx-cols`, `data-swx-rows`, `data-swx-unit`, `data-swx-position` y `data-swx-size` desde 1.0.4. Los mayores `data-swc-*` Las ortografías (prefijo de Chatbot) todavía se leen para la compatibilidad hacia atrás. Escriba `data-swx-*` en nuevo marcado, y leer el contexto antes de asumir un viejo `data-swc-*` El atributo pertenece a Chatbot.
- **Tablero blanco** comienza con `SWW.init()`. La letra pequeña global `sww` es un alias de `SWW` se guardó para el código anterior.
- **Cero** define el global `SWZ` (el constructor) desde 0.9.4, y las exportaciones `SWZ` como un alias de `SenangWebsZero`. El antiguo espacio de nombres global `swz` (`new swz.SenangWebsZero()`) todavía funciona. Su archivo final es `swz.umd.js`.
- **Comprar** crea una instancia compartida automáticamente. A partir de 1.4.1, los Estados miembros deben aplicar sus métodos a través de la `SWB` en todo el mundo (`SWB.refresh()`, `SWB.addToCart()`, ...), y obtener la instancia misma con `SWB.getInstance()`. El caso también se expone como `window.swb`, tan mayor `window.swb.refresh()` El código sigue funcionando.
- **Verse** registra el componente de A-Frame `data-swv-player`, que se configura con la sintaxis de la propiedad de A-frame, no atributos de datos separados.
- **Recorrido** y **Un chatbot** utilizar constructores con espacios de nombres: `SWT.Tour` y `SWC.SenangWebsChatbot`.

<a id="skillsmd-format"></a>
## Formatos SKILLS.md

El `SKILLS.md` de cada biblioteca sigue el mismo diseño, para que los agentes puedan encontrar la misma información en el mismo lugar.

1. **Material de primera línea** con exactamente `name` (`senangwebs-<name>`), `description` (una frase), `version` (debe ser igual a `package.json`) y `package`.
2. **Title**: `# SenangWebs <Name> (SW<Letter>)`.
3. **`## Quick Reference`**Las balas . `Purpose`, `Entry` (fuente → archivos publicados), `Global`, `Types` (sólo cuando se envíen las declaraciones), `Dependencies` (tiempo de ejecución) y `Scripts` (cada guión en `package.json`, en orden). Una opción `Node.js (development)` La bala es la última.
4. **`## Workflow`**: comienza con "Trabajar desde la raíz del repositorio". Nombre el prefijo CSS y, en negrita, cualquier verificación visual que la biblioteca necesite. Nunca contiene rutas de archivos locales.
5. **`## HTML Data Attributes`**: sólo cuando la biblioteca lee `data-sw<letter>-*` los atributos.
6. **`## JavaScript API`**, con `###` las subsecciones como Métodos, Eventos, Opciones o Ciclo de Vida.
7. Secciones opcionales específicas de la biblioteca, como controles o un modelo de datos, colocados aquí.
8. **`## Focus Areas`**, entonces **`## Implementation Guidance`**.
9. **`## Validation`** último: un bloque de comandos `bash`, notas en las que se ejecutan los scripts de las pruebas unitarias y esta línea de cierre:
   > Pregunte al usuario antes de ejecutar cualquier prueba de unidad, incluidos los scripts que las ejecutan, a menos que ya lo hayan permitido en esta sesión.

<a id="maintaining-this-index"></a>
## Mantener este índice

Cuando añade, renomea o retire una biblioteca:

1. Añadir o actualizar su fila en el [catálogo](#library-catalog), con la rama correcta de GitHub, y en [Elige por tarea](#choose-by-task).
2. Asegúrese de que la biblioteca tenga un `SKILLS.md` en su raíz que siga el formato [SKILLS.md](#skillsmd-format).
3. Mantenga los números de versiones en la `SKILLS.md` de cada biblioteca, no aquí, para que este índice no se desvie.
