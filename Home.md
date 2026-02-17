# Proyecto de Diseño de Software – Corte Uno

## Presentación del Problema

La vida universitaria suele implicar la acumulación de trabajos y entregas en fechas cercanas, lo que dificulta una adecuada gestión del tiempo y puede afectar el rendimiento académico y el bienestar de los estudiantes. Este proyecto busca abordar esta problemática mediante una aplicación que simplifique la planificación y organización del tiempo destinado a tareas académicas, permitiendo distribuir de manera más eficiente las cargas de trabajo, así como incentivar una constancia en el seguimiento de estos horarios.

Con el fin de cumplir este objetivo, se han identificado y planteado los siguientes requerimientos funcionales:

---

## Requerimientos Funcionales

### 1. Gestión de eventos y tareas

* La aplicación debe permitir agregar diferentes tipos de actividades (eventos, tareas, proyectos, entre otros), las cuales deben poder visualizarse de forma clara dentro de un calendario de forma diaria, semanal o mensual.
* La aplicación debe proporcionar un espacio para definir:

  * El tipo de actividad.
  * El tiempo estimado requerido para completarla.
  * El tiempo máximo que se dedicará de forma continua o el número de espacios máximos para su desarrollo.
  * El nivel de prioridad.
  * Una etiqueta que permita su clasificación.
* La aplicación debe permitir realizar ajustes manuales en la planificación de las actividades.

---

### 2. Planificación automática del tiempo

* La aplicación debe permitir definir horarios de disponibilidad para la realización de las actividades.
* La aplicación debe planificar automáticamente los espacios de trabajo dentro de los horarios definidos, teniendo en cuenta:

  * El tiempo máximo por sesión.
  * El número de sesiones definidas por el usuario.
* La aplicación debe permitir definir actividades fijas que no se modifiquen durante la planificación automática.
* La aplicación debe permitir configurar si dichas actividades fijas se repiten semanalmente y establecer una fecha límite para su repetición.
* La aplicación debe alertar al usuario cuando la configuración establecida sea incompatible con la correcta planificación de una actividad y sugerir ajustes necesarios para cumplir con su desarrollo.

---

### 3. Seguimiento y estadísticas

* La aplicación debe registrar la finalización de tareas con el fin de generar estadísticas que incentiven la disciplina del usuario.
* La aplicación debe permitir visualizar la constancia mediante:

  * La representación de tareas completadas y pendientes dentro del calendario (por ejemplo, mediante códigos de color).
  * Gráficos con el porcentaje de realización de actividades por día, semana y mes.
  * Una racha de días consecutivos en los que se hayan completado todas las tareas.
  * La evolución de una mascota virtual basada en un sistema de experiencia, obtenida por el uso del modo de enfoque y la finalización de tareas.

---

### 4. Modo de concentración y descansos

* La aplicación debe contar con un modo de concentración que permita configurar un cronómetro para marcar el tiempo de trabajo destinado a cada tarea.
* La aplicación debe permitir establecer intervalos de descanso asociados a las sesiones de concentración.

_**[Incrustar aquí el enlace al video o recurso creativo que explica el problema (puede ser una historia, sketch, animación, etc.).]**_


## Fundamentos de Ingeniería de Software
Explica los atributos de calidad que tu sistema prioriza (por ejemplo: mantenibilidad, escalabilidad, seguridad).

## Diseño de Software
- Principios SOLID aplicados (mínimo 3)
- Patrones de diseño utilizados (mínimo 2)
- Justificación de cada elección
- Diagrama de clases UML (enlace o imagen)
- Diagramas de casos de uso o secuencia

## Implementación
Describe cómo está estructurado el código. Incluye enlaces a las clases principales donde se aplican los patrones o principios.

## Análisis Técnico
Explica cómo lograste cohesión, bajo acoplamiento y cumplimiento de los atributos de calidad.

## Créditos y Roles
Indica los integrantes del equipo y sus contribuciones principales.
