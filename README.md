# Taller: SSD + METODOLOGÍAS PARTE 1

## 1. Mapa: SDD – Spec-Driven Development

![Mapa SDD](sdd_map/SDD.drawio.svg)

El Spec-Driven Development es un desarrollo guiado por especificaciones: se usa la IA para programar, pero antes se definen el comportamiento y las restricciones del sistema. Se contrasta con el vibe coding, donde se escriben prompts poco específicos, se ajustan hasta que algo funcione y el modelo toma las decisiones de implementación. El flujo del SDD es: Prompt/Spec → Requirements → Design → Implement. Antes de avanzar de una etapa a la siguiente hay un punto de revisión ("Happy?"): si el resultado no convence, se edita y se vuelve a revisar. El mapa ubica el SDD frente al desarrollo tradicional (código primero, documentación después) y al TDD (pruebas antes que el código). También muestra que el SDD conserva las etapas del SDLC: planear y diseñar, implementar, probar, desplegar y mantener.

## 2. Mapa: La muerte de Scrum

![Mapa Scrum Death](scrum_death_map/SCRUM%20DEATH.drawio.svg)

Según este planteamiento, la IA rompe tres pilares de Scrum. La velocidad, porque los incrementos pasan de dos semanas a días. El tamaño de los equipos, que son más pequeños porque cada persona produce más. Y la interacción, porque la coordinación ya no es solo entre personas: ahora incluye a la IA. Los roles cambian: el PO pasa a ser un AI PO que elabora specs con IA, el Scrum Master casi desaparece porque hay menos ceremonias, y las historias de usuario conviven con specs generadas con IA. En su lugar aparece el modelo de doble carril. El vibe coding sirve para prototipos rápidos que no van a producción, y el vibe engineering se encarga de la calidad, las especificaciones y la revisión de lo que sí va a producción. Para evolucionar se proponen nuevos roles (AI PO, AI Product Builder), artefactos que mutan de historias de usuario a specs y mucho énfasis en el testing. También se advierte que el SDD puede caer en la documentación pesada del pasado.

## 3. Entorno asistido por IA: Claude Code

Elegí **Claude Code**, el agente de programación de Anthropic. Lo he usado como extensión de **VS Code**, que agrega un panel de chat dentro del IDE, y me ha acompañado en varios desarrollos.

**Análisis y documentación.** Le he dado contexto con documentos oficiales y con consignas propias para establecer requerimientos, analizar el alcance y generar documentación. Esta es la etapa en la que más aporta: convierte información dispersa en requerimientos claros, que es el primer paso del SDD.

**Generación de código.** Desde el IDE le pido que cree y modifique archivos del proyecto. Propone los cambios como diffs y yo los reviso antes de aceptarlos, así que el control sigue siendo mío.

**Exploración de ideas.** Le he dado ideas deliberadamente ambiguas, sobre todo para la parte visual, para ver qué propuestas genera. Sirve como el carril rápido de prototipado (vibe coding), pero sus resultados hay que revisarlos y refinarlos antes de usarlos.

**Etapas que facilita:** requerimientos y documentación, diseño (puede planear antes de editar), implementación y prototipado visual. Lo que más he usado son el chat y la generación de código.

**En contra:** requiere pagar una licencia, porque no está disponible en el plan gratuito. Además, si el pedido es ambiguo, la calidad del resultado baja, así que hay que especificar bien y revisar siempre lo que entrega.