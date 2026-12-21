# **El ciclo de vida de un Pull Request (PR) abarca desde que subes tus cambios a una rama hasta que se integran en el código principal mediante un merge.**

## **1. Creación y preparación (Open / Draft)**

* Rama de trabajo: Creas una rama nueva a partir de la rama base (por ejemplo, main o develop) y subes tus commits (git push).

* Apertura del PR: En plataformas como GitHub, GitLab o Azure DevOps, abres el PR indicando la rama origen y la rama destino.

* Estado Draft (Borrador): Si aún estás trabajando pero quieres mostrar avances o correr pruebas automáticas, puedes abrirlo como Draft para evitar que se fusione por accidente.

* Validaciones automáticas (CI): Al abrirse, suelen ejecutarse pipelines que compilan el código, corren pruebas unitarias y revisan reglas de estilo.

## **2. Revisión de código (Code Review)**

* Asignación: Se asignan revisores (reviewers), ya sea de forma manual o automática mediante archivos como CODEOWNERS.

* Inspección: Los revisores analizan el diff (diferencias de código) buscando errores lógicos, problemas de rendimiento, seguridad o incumplimiento de estándares del equipo.

## **3. Comentarios e iteración**

Durante la revisión, los revisores pueden dejar tres tipos de veredictos:
* Comment (Comentario general): Observaciones o preguntas que no bloquean el PR.

* Request Changes (Solicitar cambios): Indica que hay problemas que deben corregirse antes de aprobar.

* Correcciones: Como autor, haces los ajustes en tu máquina local, creas nuevos commits y haces git push a la misma rama; el PR se actualiza automáticamente.

* Resolución de hilos: Respondes a los comentarios y marcas las conversaciones como resueltas (Resolve conversation).

## **4. Aprobación (Approved)**

* Una vez que las dudas están aclaradas, los cambios aplicados y las pruebas automáticas en verde, los revisores marcan el PR como Approved.

* Muchos repositorios exigen un número mínimo de aprobaciones antes de habilitar el botón de fusión.

## **5. Fusión (Merge) y cierre**

Cuando se cumplen todas las reglas, el PR se integra a la rama destino usando una de estas estrategias:

|Estrategia	|Qué hace en el historial de Git|	Cuándo usarla|
|--------------|--------------|--------------|
|Merge Commit	|Conserva todos los commits de la rama y crea un commit extra de unión.	| Cuando quieres mantener el historial exacto de cómo se desarrolló la rama.|
|Squash and Merge	|Agrupa todos los commits del PR en un solo commit limpio en la rama destino.	|Ideal cuando hiciste muchos commits pequeños ("fix typo", "wip") y quieres un historial ordenado.|
|Rebase and Merge	|Toma tus commits y los coloca uno por uno al final de la rama destino sin crear un commit de unión.	| Cuando buscas un historial completamente lineal y limpio.|

* Limpieza: Tras el merge, el PR pasa a estado Merged y se suele eliminar la rama temporal para mantener limpio el repositorio. (Si un PR se descarta sin integrar cambios, pasa a estado Closed).
