# Plan de pruebas WIRED

Estas pruebas se hacen en Habbo, después de que el circuito pase la simulación de la lógica.

| ID | Escenario | Preparación | Acción | Resultado esperado | Resultado real | Estado |
|---|---|---|---|---|---|---|
| T01 | Camino normal | | | | | Pendiente |
| T02 | Selector vacío | | | | | Pendiente |
| T03 | Varias coincidencias | | | | | Pendiente |
| T04 | Usuario desencadenante distinto del usuario seleccionado | Configurar dos usuarios diferentes | Activar el stack y hacer que el selector devuelva al segundo usuario | El efecto debe actuar sobre el usuario del selector si ese es el destinatario requerido | | Pendiente |
| T05 | Fuente de usuarios incorrecta | | Probar «Usuario desencadenante» frente a «Usuario del selector» cuando ambas opciones existan | El caso debe demostrar qué usuario recibe el efecto | | Pendiente |
| T06 | Repetición rápida | | | | | Pendiente |
| T07 | Dos activaciones simultáneas | | | | | Pendiente |
| T08 | Reinicio/limpieza de estado | | | | | Pendiente |

## Criterios de aceptación
- Cada variable propia está justificada: al quitarla, falla al menos un invariante de la simulación.
- La simulación de la lógica cumple todos los invariantes, o los fallos pendientes están declarados.
- La simulación falla cuando se quita una protección o se pone mal una Fuente de usuarios.
- La fuente de usuarios está declarada para cada WIRED que ofrezca esa opción.
- Ninguna configuración deja implícito el usuario destinatario de un efecto.
- El usuario del selector no se confunde con el usuario desencadenante.
- Las opciones y el comportamiento están documentados o marcados para verificación.
