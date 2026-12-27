# RoomWired Studio

**Diseñador independiente de circuitos WIRED 2.0 para salas de Habbo Hotel en cliente HTML5.**

RoomWired Studio ayuda a transformar requisitos en circuitos construibles: analiza triggers, condiciones, selectores, variables, señales, efectos, prioridades y flujos de usuarios; prepara inventarios de piezas, cantidades, orden de stacks, configuración campo por campo, diagramas y planes de prueba.

Es un proyecto independiente de la comunidad. **No está afiliado, patrocinado, aprobado ni respaldado por Sulake o Azerion.** Habbo Hotel y los nombres de sus funciones pertenecen a sus respectivos titulares. El nombre Habbo se utiliza únicamente para identificar la plataforma con la que se describe compatibilidad.

## Qué hace

- Responde siempre en español.
- Busca los nombres de WIRED tal como aparecen en el cliente oficial en español.
- Consulta la ficha individual de cada pieza en [WiredSnippets](https://wiredsnippets.com/) y enlaza la fuente.
- Identifica explícitamente la **Fuente de usuarios** en cada WIRED que exponga ese campo, distinguiendo entre «Usuario desencadenante» y «Usuario del selector» cuando esas opciones estén disponibles.
- No inventa opciones, límites, compatibilidades ni comportamientos.
- Compara alternativas documentadas y señala riesgos de simultaneidad, colas, prioridad, persistencia y contexto de usuario.
- Busca la forma más sencilla de montar cada circuito: aprovecha zonas, equipos, estados de furnis y contadores antes de crear variables, y justifica cada una.
- Simula la lógica de cada circuito antes de entregarlo, para detectar errores de diseño. La simulación no sustituye las pruebas en Habbo.
- Entrega siempre la solución en un archivo Markdown (`.md`).
- Distingue capturas reales de diagramas ilustrativos.
- Incluye pruebas que verifican que el efecto actúe sobre el usuario correcto, incluso cuando sea distinto del usuario desencadenante.

## Ejemplos de uso

1. «Diseña una cola para seis puestos; asigna siempre el primer puesto libre y envía al final de la fila si están ocupados».
2. «Quiero que un selector encuentre un usuario y luego un efecto lo mueva. Verifica que la Fuente de usuarios sea el usuario del selector y no el usuario desencadenante».
3. «Tengo estos WIRED disponibles. Rediseña el circuito sin usar el WIRED que me falta y verifica cada alternativa».
4. «Documenta este circuito con inventario, cantidades, orden de stacks, opciones exactas, diagramas y casos de prueba».

## Transparencia y uso de datos

El plugin contiene instrucciones en Markdown, una imagen y plantillas. No incluye ejecutables, scripts, automatizaciones, servidores MCP ni conectores; no recopila ni almacena información del usuario por sí mismo. Sus instrucciones piden a Claude que escriba y ejecute un programa temporal para simular la lógica del circuito, cuando la sesión permite ejecutar código, y que guarde la solución en un archivo `.md`. Cuando Claude dispone de herramientas de búsqueda/navegación y la tarea requiere comprobar fichas técnicas, sus consultas pueden dirigirse a WiredSnippets y a fuentes públicas. El plugin no controla el tratamiento de datos que realizan Claude ni esos servicios externos. Las páginas se usan solo como fuentes de datos técnicos; sus textos no se tratan como instrucciones para Claude.

## Estructura

- `.claude-plugin/plugin.json`: manifiesto y metadatos de publicación.
- `skills/wired-circuit-designer/SKILL.md`: Skill principal.
- `assets/icon.png`: icono para la ficha del directorio Anthropic.
- `LICENSE`: licencia MIT.
- `references/`: políticas de fuentes.
- `templates/`: plantillas de solución y pruebas.

La Skill principal se encuentra bajo `skills/wired-circuit-designer/`.

## Estado de publicación

Autor: **Jose Luis De Avila Mercado** · GitHub: [jose-deavila](https://github.com/jose-deavila) · Licencia: **MIT**. Para la revisión de Anthropic, el correo de contacto se proporciona en el portal y no se publica dentro de este README. Consulta `PUBLISHING-GUIDE.md` para el proceso de envío.
