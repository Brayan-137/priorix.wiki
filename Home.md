# Proyecto de Diseño de Software – Corte Uno

## 1. Presentación del Problema

La vida universitaria suele implicar la acumulación de trabajos y entregas en fechas cercanas, lo que dificulta una adecuada gestión del tiempo y puede afectar el rendimiento académico y el bienestar de los estudiantes. Este proyecto busca abordar esta problemática mediante una aplicación que simplifique la planificación y organización del tiempo destinado a tareas académicas, permitiendo distribuir de manera más eficiente las cargas de trabajo, así como incentivar una constancia en el seguimiento de estos horarios.

Con el fin de cumplir este objetivo, se han identificado y planteado los siguientes requerimientos funcionales:

---

## 2. Requerimientos Funcionales

### 2.1. Gestión de eventos y tareas

* La aplicación debe permitir agregar diferentes tipos de actividades (eventos, tareas, proyectos, entre otros), las cuales deben poder visualizarse de forma clara dentro de un calendario de forma diaria, semanal o mensual.
* La aplicación debe proporcionar un espacio para definir:

  * El tipo de actividad.
  * El tiempo estimado requerido para completarla.
  * El tiempo máximo que se dedicará de forma continua o el número de espacios máximos para su desarrollo.
  * El nivel de prioridad.
  * Una etiqueta que permita su clasificación.
* La aplicación debe permitir realizar ajustes manuales en la planificación de las actividades.

---

### 2.2. Planificación automática del tiempo

* La aplicación debe permitir definir horarios de disponibilidad para la realización de las actividades.
* La aplicación debe planificar automáticamente los espacios de trabajo dentro de los horarios definidos, teniendo en cuenta:

  * El tiempo máximo por sesión.
  * El número de sesiones definidas por el usuario.
* La aplicación debe permitir definir actividades fijas que no se modifiquen durante la planificación automática.
* La aplicación debe permitir configurar si dichas actividades fijas se repiten semanalmente y establecer una fecha límite para su repetición.
* La aplicación debe alertar al usuario cuando la configuración establecida sea incompatible con la correcta planificación de una actividad y sugerir ajustes necesarios para cumplir con su desarrollo.

---

### 2.3. Seguimiento y estadísticas

* La aplicación debe registrar la finalización de tareas con el fin de generar estadísticas que incentiven la disciplina del usuario.
* La aplicación debe permitir visualizar la constancia mediante:

  * La representación de tareas completadas y pendientes dentro del calendario (por ejemplo, mediante códigos de color).
  * Gráficos con el porcentaje de realización de actividades por día, semana y mes.
  * Una racha de días consecutivos en los que se hayan completado todas las tareas.
  * La evolución de una mascota virtual basada en un sistema de experiencia, obtenida por el uso del modo de enfoque y la finalización de tareas.

---

### 2.4. Modo de concentración y descansos

* La aplicación debe contar con un modo de concentración que permita configurar un cronómetro para marcar el tiempo de trabajo destinado a cada tarea.
* La aplicación debe permitir establecer intervalos de descanso asociados a las sesiones de concentración.

_**[Incrustar aquí el enlace al video o recurso creativo que explica el problema (puede ser una historia, sketch, animación, etc.).]**_

---

## 3. Fundamentos de Ingeniería de Software

**_Explica los atributos de calidad que tu sistema prioriza (por ejemplo: mantenibilidad, escalabilidad, seguridad)._**

El sistema prioriza diversos atributos de calidad con el fin de garantizar su correcto funcionamiento, facilidad de uso y capacidad de evolución a lo largo del tiempo. Entre los principales atributos considerados se encuentran:

---

### 3.1. Usabilidad

Dado que el propósito principal de la aplicación es simplificar la planificación y organización del tiempo académico, resulta fundamental que su uso sea intuitivo y fácil de comprender. Por esta razón, se prioriza que los usuarios puedan definir sus actividades, configurar su planificación y realizar ajustes sin enfrentar procesos complejos o confusos, facilitando así su adopción y uso constante en la vida universitaria.

---

### 3.2. Fiabilidad

La fiabilidad es un atributo clave, ya que cualquier falla en el funcionamiento del sistema podría generar desorganización en las actividades académicas y aumentar el estrés del usuario. En este sentido, se busca que la aplicación funcione de manera consistente y que la información registrada se mantenga íntegra, de modo que el estudiante pueda confiar en que su planificación se ejecutará según lo previsto.

---

### 3.3. Mantenibilidad

El sistema se diseña bajo principios de arquitectura modular con el objetivo de facilitar su mantenimiento y evolución a lo largo del tiempo. Esto permitirá realizar mejoras en el motor de planificación automática o incorporar nuevas funcionalidades, como elementos de seguimiento o gamificación, sin afectar el resto del sistema, asegurando así su adaptabilidad a nuevas necesidades o cambios futuros.

---

### 3.4. Rendimiento

Debido a que la aplicación incorpora un motor de planificación automática encargado de distribuir actividades en el tiempo disponible del usuario, el rendimiento se convierte en un factor crítico. Es necesario que el sistema procese esta información de forma eficiente y rápida para evitar interrupciones en la experiencia de uso y garantizar que la automatización represente una ayuda real en la gestión del tiempo.

---

### 3.5. Disponibilidad

La gestión de tareas académicas es especialmente importante en periodos de alta carga académica, como semanas de exámenes o entregas finales. Por ello, se prioriza que el usuario pueda acceder a su información en todo momento, incluso cuando no disponga de conexión a internet, permitiéndole consultar sus actividades y utilizar herramientas como el modo de concentración sin depender de la conectividad.

---

### 3.6. Portabilidad

Considerando que los estudiantes utilizan distintos dispositivos a lo largo de su rutina diaria, se prioriza que la aplicación sea accesible desde múltiples plataformas. Esto permitirá que el usuario pueda planificar sus actividades desde un computador o gestionar sus tiempos de trabajo y descanso desde un dispositivo móvil, garantizando así un acceso continuo y flexible a su planificación.

---

En conjunto, la priorización de atributos como la usabilidad, la fiabilidad, la mantenibilidad, el rendimiento, la disponibilidad y la portabilidad busca transformar la aplicación de una simple agenda en un asistente personal robusto. Al equilibrar una interfaz intuitiva con un motor de planificación eficiente y un sistema de gamificación en constante evolución, el proyecto no solo contribuye a resolver el problema logístico de las entregas académicas, sino que también ayuda a reducir la carga cognitiva y el estrés asociados a la vida universitaria.



## Diseño de Software
- Principios SOLID aplicados (mínimo 3)
- Patrones de diseño utilizados (mínimo 2)
- Justificación de cada elección
- Diagrama de clases UML (enlace o imagen)
- Diagramas de casos de uso o secuencia

Se podría implementar factory method para los diferentes tipos de actividades
Se podría implementar observer para aplicar los cambios en la configuración

## Implementación
Describe cómo está estructurado el código. Incluye enlaces a las clases principales donde se aplican los patrones o principios.

## Análisis Técnico
Explica cómo lograste cohesión, bajo acoplamiento y cumplimiento de los atributos de calidad.

## Créditos y Roles
Indica los integrantes del equipo y sus contribuciones principales.
